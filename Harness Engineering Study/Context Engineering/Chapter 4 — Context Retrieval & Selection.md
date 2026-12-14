
## 1. Introduction

In the previous chapters, we studied how the model consumes context, what information constitutes context, and how a harness manages context as a limited resource.

This chapter focuses on a different problem: how does an agent discover relevant information in the first place?

Imagine a coding agent receives access to a repository containing 500,000 lines of code across 4,000 files.

The user asks:

> Fix the issue where customers are occasionally charged twice when a payment request times out.

The agent does not initially know whether the problem is in payment processing, retry logic, database transactions, gateway integration or idempotency handling.

Loading the entire repository into context would be expensive and unnecessary.

```text
Complete Repository
        |
        v
Context Retrieval & Selection
        |
        v
Relevant Source Code
        |
        v
Active Model Context
```

The objective is to retrieve sufficient relevant evidence rather than maximum information.

The best way to manage unnecessary context is to avoid retrieving it in the first place.

## 2. Just-in-Time Context Retrieval

Instead of predicting all the information an agent might need before it starts working, allow the model to retrieve information as its understanding develops.

This is known as **just-in-time context retrieval**.

For example:

1. The agent searches for payment-related files.
2. It reads the payment service.
3. It discovers that payment execution uses a retry handler.
4. It searches for the retry handler.
5. It reads the idempotency implementation.
6. It investigates related tests.
7. It identifies the root cause.

Each retrieval decision depends on the information obtained from the previous operation.

```text
Reason about missing information
              |
              v
       Search or Read
              |
              v
       Observe evidence
              |
              v
More information needed?
        |
        +-- Yes -> Repeat
        |
        +-- No  -> Implement and verify
```

Claude Code, Codex and Pi provide examples of this model-driven filesystem exploration approach.

The harness does not necessarily need to implement algorithms that understand every repository. It can provide general-purpose retrieval tools and let the model determine which information it needs.

### 2.1 Traditional RAG vs. Agentic Retrieval

| Traditional RAG | Agentic Retrieval |
|---|---|
| Retrieve information before generation | Retrieve information throughout execution |
| Usually starts with the original query | Queries evolve as understanding improves |
| Often uses top-K document retrieval | Can use multiple retrieval mechanisms |
| Retrieval may be controlled by the harness | Model decides what to investigate next |

RAG itself is not limited to one retrieval step. It can also be exposed as a tool within an agentic workflow.

### 2.2 GoCode Design Decision

Prefer agent-driven, just-in-time retrieval over mandatory automatic context injection.

## 3. Comparison of Context Retrieval Techniques

There are several techniques for helping an agent understand a repository.

| Technique | Simple Analogy | What It Provides |
|---|---|---|
| Grep | Ctrl+F across files | Exact text and regex matches |
| Glob | File explorer | Matching file paths |
| Read | Open a document | Actual source code |
| Tree-sitter | Grammar parser | Code syntax and structure |
| Repository Map | Table of contents | Compact architectural overview |
| CodeGraph | Dependency map | Relationships between code entities |
| LSP | Intelligent IDE | Types, definitions and references |
| Semantic Search | Search by meaning | Conceptually related information |
| Explore Subagent | Ask another engineer | Delegated investigation |

These techniques operate at different architectural levels.

- Tree-sitter is a parsing library.
- LSP is a communication protocol.
- Repository maps and CodeGraphs are derived representations.
- Semantic search is a retrieval mechanism.
- Explore subagents are an orchestration and context isolation mechanism.

They are not necessarily competing technologies and can complement one another.

## 4. Lexical Search — Grep

Grep searches for text or patterns inside files.

For example:

```bash
rg -n "PaymentProcessor" internal/
```

This finds occurrences of the identifier `PaymentProcessor`.

Grep is particularly effective for source code because repositories usually contain meaningful identifiers, error messages, imports, function names and explicit dependencies.

### 4.1 Agentic Grep

Even when the user's terminology differs from the source code, a capable model can generate alternative search keywords.

For example, the user asks:

> Why does the application automatically log users out?

The implementation might use terms such as `session_expiry` and `refresh_token`.

The model can reason about related concepts and search:

```bash
rg -i "session|expir|refresh_token|logout"
```

This demonstrates that the coding model can use its own semantic understanding to construct useful lexical queries.

A separate embedding model is not always necessary.

### 4.2 Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Fast and simple | Requires useful search terms |
| Searches current source directly | Does not understand types |
| No maintained vector index required | Does not resolve symbol identity |
| Works across programming languages | Broad patterns can produce noise |

**Best use cases:** Finding error messages, known identifiers, configuration values, function names and text patterns.

## 5. Context-Efficient Retrieval Tools

A retrieval tool should not simply return all available information. It should help the model navigate that information efficiently.

Pi's Read and Grep implementations provide useful examples of this principle.

### 5.1 Read Tool

Instead of returning an entire 10,000-line file, support line ranges and output limits.

```text
read(
    path = "payment.go",
    offset = 100,
    limit = 80
)
```

A useful result could include:

```text
File: payment.go
Lines: 100-179
Total lines: 10,000
Truncated: true
Next offset: 180
```

The model knows which portion it has received and how to retrieve more.

Silent truncation is dangerous because the model might incorrectly assume that it has inspected the complete implementation.

### 5.2 Grep Tool

A context-efficient search tool can support:
- Search scope.
- Glob filters.
- Match limits.
- Case sensitivity.
- Context lines.
- Output limits.
- Explicit truncation notices.

Example:

```text
Search: retry
Scope: internal/payment/

payment/service.go:84
payment/retry.go:21
payment/retry_test.go:43

Result limit reached.
Narrow the search pattern or directory.
```

The tool returns useful source locations and tells the model how to refine its search.

### 5.3 GoCode Design Decision

Native retrieval tools should support bounded outputs, line ranges, useful source references and clear continuation instructions.

## 6. Tree-sitter — Structural Code Understanding

Tree-sitter is a parsing library that transforms source code into a structured syntax tree.

Consider:

```go
func Charge() {
    Validate()
    Process()
}
```

A simplified syntax tree might look like:

```text
Function Declaration
├── Name: Charge
└── Function Body
    ├── Function Call: Validate
    └── Function Call: Process
```

Unlike grep, Tree-sitter distinguishes between syntactic structures.

It can identify function declarations, method declarations, classes, interfaces, imports, variables, expressions and function calls.

This allows structural queries instead of only raw text matching.

However, Tree-sitter does not automatically understand a programming language's complete type system or resolve every cross-file reference.

For example, it can identify two methods named `Process`, but may not determine whether a specific call refers to a payment processor or image processor.

**Best use cases:** Extracting symbols, finding code structures, building repository maps and supporting structural search.

## 7. Repository Maps — Architectural Overview

A repository map provides a compact representation of important files, symbols and interfaces inside a repository.

It is similar to reading a book's table of contents before reading individual chapters.

Example:

```text
internal/payment/service.go
    type PaymentService struct
    func Charge(...)
    func Refund(...)

internal/payment/retry.go
    type RetryHandler struct
    func Execute(...)
    func Backoff(...)

internal/payment/idempotency.go
    type IdempotencyStore interface
    func GenerateKey(...)
```

Instead of reading every implementation, the agent can identify important entry points and retrieve details only when needed.

### 7.1 How Aider Builds a Repository Map

Aider uses Tree-sitter and graph-based ranking.

```text
Scan repository
      |
      v
Extract symbol definitions and references
      |
      v
Construct weighted relationship graph
      |
      v
Rank important files using PageRank
      |
      v
Apply token budget
      |
      v
Generate compact repository map
```

PageRank estimates importance using relationships between nodes.

In Aider's implementation, symbol references and definitions influence file relationships and ranking. Files already mentioned in the conversation or relevant to the task can receive additional weight.

This is not necessarily a fully resolved compiler-level call graph. Some relationships are inferred from symbol information.

### 7.2 Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Provides architectural orientation | Requires parsing and ranking |
| Helps discover important symbols | May omit task-specific behavior |
| Reduces initial source-reading requirements | Must be refreshed when source changes |
| Compact compared with complete source | Cannot replace actual implementations |

### 7.3 GoCode Design Decision

Expose repository maps as optional retrieval tools rather than automatically injecting them into every model request.

## 8. CodeGraph — Understanding Code Relationships

A CodeGraph represents relationships between entities inside a codebase.

```text
Checkout()
    |
    v
ChargePayment()
    |
    +-- Validate()
    |
    +-- Retry()
    |
    +-- SaveTransaction()
```

A code graph allows the agent to investigate questions such as:
- Which functions call this function?
- What does this function depend on?
- Which modules reference this interface?
- What might be affected by changing this implementation?

CodeGraph differs from a repository map because it focuses more directly on relationships rather than a compact overview.

Different CodeGraph implementations may use Tree-sitter, language servers, compiler information or other analysis mechanisms.

Their accuracy depends on the underlying implementation. Relationships derived solely from syntax may be approximate, particularly when resolving interfaces, dynamic dispatch or similarly named functions.

**Best use cases:** Dependency tracing, impact analysis, cross-module investigation and refactoring.

## 9. LSP — Language-Aware Code Navigation

Language Server Protocol, or LSP, allows clients to communicate with language servers.

Modern IDEs use language servers to provide features such as:

| IDE Feature | Agent Capability |
|---|---|
| Go to definition | Find symbol definition |
| Find references | Locate resolved references |
| Go to implementation | Find interface implementations |
| Hover information | Retrieve type information |
| Document symbols | Retrieve file structure |
| Diagnostics | Identify code errors |

For Go, `gopls` is the official language server.

Consider:

```go
type PaymentProcessor interface {
    Process() error
}

type StripeProcessor struct {}

func (s StripeProcessor) Process() error {
    return nil
}
```

Tree-sitter can identify the interface, struct and method declarations.

However, determining whether `StripeProcessor` satisfies `PaymentProcessor` requires understanding Go's type system.

A language server such as `gopls` can provide this type-aware analysis.

### 9.1 Tree-sitter vs. LSP vs. Repository Maps

| Property | Tree-sitter | LSP / Language Server | Repository Map |
|---|---|---|---|
| Primary purpose | Syntax parsing | Language-aware analysis | Architectural overview |
| Understand syntax | Yes | Usually | Depends on backend |
| Resolve types | Not inherently | Often | Depends on backend |
| Find interface implementations | Not inherently | Often | Depends on backend |
| Cross-file relationships | Requires additional analysis | Often supported | May be summarized |
| Output | Syntax tree | Resolved code information | Compact representation |

Strictly speaking, LSP defines the communication protocol. The language server performs the actual analysis.

These technologies can work together.

```text
Source Code
    |
    +-- Tree-sitter
    |       |
    |       v
    |   Syntax information
    |
    +-- Language Server
            |
            v
        Type and symbol information
            |
            v
    Repository Map / CodeGraph
            |
            v
        Coding Agent
```

### 9.2 GoCode Design Decision

Keep Tree-sitter, CodeGraph and LSP integrations optional.

Reuse existing tools where possible instead of implementing language-analysis infrastructure directly inside GoCode's core.

## 10. Semantic Search — Retrieval by Meaning

Semantic search finds information based on conceptual similarity rather than exact text matching.

For example, the user asks:

> Where do we prevent customers from being charged twice?

The source code might contain:

```go
func EnsureIdempotency(request Transaction) error
```

The words "charged twice" do not appear in the function, but the concept is related to idempotency.

Semantic search can help retrieve such implementations.

### 10.1 How Embedding-Based Retrieval Works

A typical embedding-based retrieval system has two stages.

#### Stage 1: Index Construction

```text
Source Code
     |
     v
Split into chunks
     |
     v
Embedding Model
     |
     v
Vector Index
```

Source code is divided into smaller chunks, converted into embedding vectors and stored alongside source locations and version information.

#### Stage 2: Query Execution

```text
Natural-language query
         |
         v
   Embedding Model
         |
         v
   Query Vector
         |
         v
   Similarity Search
         |
         v
   Relevant Code Chunks
```

The retrieval system embeds the query and searches for similar vectors.

The main coding model does not need to generate the embeddings itself. It can simply call a tool:

```text
semantic_search("prevent duplicate payment charges")
```

The tool handles embedding generation, similarity search and retrieval.

The repository does not need to be re-embedded for every query. Only the search query and changed source chunks generally require new embeddings.

### 10.2 Semantic Similarity Is Approximate

Semantic search can discover conceptually relevant code, but it does not prove that retrieved code is correct, current or connected to a specific implementation.

For example, it may retrieve several functions conceptually related to payment processing without determining which function actually implements `PaymentProcessor`.

Structural search or language-aware navigation may be more suitable for resolving exact relationships.

### 10.3 Cursor's Approach

Cursor published an evaluation reporting an average 12.5% improvement in codebase question-answering accuracy after introducing semantic search.

This suggests semantic retrieval can provide value. However, it is Cursor's own reported evaluation and does not guarantee the same improvement for GoCode or every coding task.

Cursor has also described moving away from excessive automatic context injection toward more dynamic, agent-controlled retrieval as model capabilities improved.

The problem is not necessarily semantic search itself, but forcing unnecessary retrieved information into context.

### 10.4 Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Finds conceptually related code | Requires embedding infrastructure |
| Useful when terminology is unknown | Index can become stale |
| Helps explore unfamiliar repositories | Retrieval results are approximate |
| May improve discovery in large codebases | Adds indexing cost and complexity |

### 10.5 GoCode Design Decision

Semantic search should be an optional retrieval capability.

Do not require a vector database or semantic indexing as part of GoCode's core architecture.

Start with agentic grep and structural retrieval. Introduce semantic search if evaluation demonstrates meaningful improvements.

## 11. Indexed Lexical Search

Not all search indexes use embeddings.

An inverted index can accelerate traditional lexical and regex searches.

Consider:

```text
payment.go: charge retry payment
retry.go: retry timeout
refund.go: refund payment
```

An inverted index maps search terms to files.

| Term | Matching Files |
|---|---|
| charge | payment.go |
| retry | payment.go, retry.go |
| payment | payment.go, refund.go |
| timeout | retry.go |
| refund | refund.go |

Instead of scanning every file, the search implementation can first identify candidate files using the index.

Cursor has published an approach to accelerating regex search using character n-grams.

For example, the term `payment` can be divided into:

```text
pay
aym
yme
men
ent
```

The index identifies candidate files containing relevant character sequences. The search implementation then verifies actual matches.

This improves search performance without changing the fundamental meaning of lexical search.

### 11.1 Different Capabilities vs. Different Implementations

Suppose GoCode supports three lexical search implementations:
- Ripgrep.
- Native Go search.
- Inverted-index search.

If they provide equivalent search semantics, the model does not necessarily need to select between them.

```text
grep(pattern, path, limit)
            |
            v
    Stable Tool Interface
            |
      +-----+-----+
      |     |     |
      v     v     v
     rg    Go   Index
```

The implementation can change without modifying the model-facing tool schema.

Distinct retrieval capabilities should be exposed separately, such as lexical search, structural search and semantic search.

Equivalent implementations of the same capability can remain hidden behind a stable interface.

This follows the deep-module and locality-of-change principles.

### 11.2 GoCode Design Decision

Preserve stable tool contracts.

Do not introduce a separate model-facing tool merely because the underlying implementation changes. Optimize search backends only when performance measurements justify the additional infrastructure.

## 12. Index Consistency and Source Code as SSOT

Search indexes, repository maps and code graphs are derived representations of source code.

They are not authoritative sources.

```text
Before modification:

Source File Version A
         |
         v
Search Index Version A


After modification:

Source File Version B

Search Index Version A (Stale)
```

The index can return outdated information after the source changes.

Possible sources of modification include:
- GoCode editing a file.
- The user editing a file externally.
- Another agent modifying the workspace.
- Git switching branches.
- A formatter rewriting files.
- Files being renamed or deleted.

Tracking only changes performed through GoCode's own tools is insufficient.

### 12.1 Maintaining Freshness

An index implementation can use:
- File watchers.
- Content hashes.
- Source version metadata.
- Incremental parsing.
- Incremental index updates.
- Explicit invalidation.

Instead of rebuilding the entire index after every edit, refresh affected entries and relationships.

However, even a well-maintained index may temporarily become stale.

The agent should verify relevant findings against current source code before making implementation decisions.

```text
Source Code (SSOT)
        |
        v
Detect changes
        |
        v
Refresh affected index entries
        |
        v
Search returns candidate locations
        |
        v
Read current source code
        |
        v
Make implementation decision
```

If the index may be stale or incomplete, direct filesystem search should remain available as a fallback.

### 12.2 GoCode Design Decision

Source code remains the single source of truth.

Search indexes are accelerators for exploration rather than authoritative representations.

Use indexes to discover where information exists. Use current source code to verify what actually exists.

## 13. Explore Subagents — Context Isolation Through Delegation

For simple tasks, the main agent can perform its own investigation using grep, read and other retrieval tools.

For complex investigations, an Explore subagent can investigate within an independent context window.

Consider a bug involving multiple modules.

```text
Main Agent
    |
    +-- Explore Agent A
    |       Trace payment execution
    |
    +-- Explore Agent B
    |       Investigate retry logic
    |
    +-- Explore Agent C
            Verify database guarantees
```

Each Explore agent can perform independent searches and reads.

The main agent receives an evidence-backed report rather than the complete investigation history.

### 13.1 Context Consumption Example

| Approach | Main Context Growth |
|---|---:|
| Main agent explores directly | 50K |
| Explore agent report | 2K |
| Main agent verifies relevant source | 3K |
| Delegated approach total | 5K |

These values are hypothetical.

Delegation can substantially reduce main-context growth, but it does not eliminate the inference tokens consumed by subagents.

Total inference cost may increase even when the main context becomes smaller.

### 13.2 Delegate by Objective

We should not automatically create one agent for every module.

A bug may involve relationships across multiple modules.

Instead of:

```text
Agent A: Payment module
Agent B: Retry module
Agent C: Database module
```

It may be more useful to delegate:

```text
Agent A: Trace the payment execution lifecycle
Agent B: Investigate retry and idempotency behavior
Agent C: Verify transaction guarantees
```

Each subagent can follow dependencies across the repository as necessary.

### 13.3 Evidence-Backed Handoff

The Explore agent should return findings that the main agent can verify.

```text
Objective:
    Investigate duplicate payment behavior.

Findings:
    Retry handler regenerates the idempotency key.

Supporting Evidence:
    internal/payment/retry.go:82-105
    internal/payment/service.go:44-67

Unverified Assumptions:
    Database-level uniqueness guarantees.

Suggested Next Steps:
    Verify transaction constraints.
    Add a regression test.
```

The main agent should independently read the relevant source ranges and verify important claims before making changes.

It does not need to repeat the entire investigation.

### 13.4 GoCode Design Decision

Use direct exploration for simple tasks and read-only Explore subagents for complex investigations.

The subagent narrows the search space. The main agent verifies the evidence and owns implementation decisions.

Source code remains SSOT.

## 14. Evaluating Retrieval Quality

Two common information-retrieval metrics are precision and recall.

### 14.1 Precision

Precision measures how much retrieved information is relevant.

```text
Precision = Relevant Retrieved / Total Retrieved
```

If the agent retrieves 10 files and 8 are relevant:

```text
Precision = 8 / 10 = 80%
```

### 14.2 Recall

Recall measures how much relevant information was successfully retrieved.

```text
Recall = Relevant Retrieved / Total Relevant
```

If 10 relevant files exist and the agent retrieves 8:

```text
Recall = 8 / 10 = 80%
```

### 14.3 Precision vs. Recall

Consider two retrieval systems:

| Metric | System A | System B |
|---|---:|---:|
| Recall | 95% | 80% |
| Precision | 40% | 85% |
| Retrieval Tokens | 30K | 8K |
| Average Search Calls | 5 | 2 |

System B is more efficient and retrieves less irrelevant information.

However, it may miss critical evidence.

If the missing file contains the actual root cause of the bug, higher precision does not help the agent produce the correct fix.

Precision and recall alone cannot determine which retrieval system is better.

We should also evaluate:
- End-to-end task success.
- Critical evidence coverage.
- Retrieval latency.
- Total retrieval tokens.
- Search calls required to locate evidence.
- Repeated file reads.
- Cost per successful task.

Compare techniques using the same model, task set and comparable budget conditions.

### 14.4 GoCode Design Decision

Prioritize task correctness and sufficient critical evidence, then optimize retrieval efficiency.

A smaller context is only beneficial if it retains the information necessary to complete the task.

## 15. Pluggable Retrieval Architecture

Different retrieval techniques should be exposed as capabilities rather than tightly integrated into the context engine.

The harness does not need to hardcode decisions such as:

```go
if taskIsComplex {
    useCodeGraph()
} else {
    useGrep()
}
```

Determining whether a task requires structural or semantic retrieval is itself an intelligence problem.

Instead, provide tools with clear descriptions and let the model decide which capability it needs.

| Retrieval Technique | Model-Facing Capability |
|---|---|
| Lexical search | grep(pattern, path) |
| File discovery | glob(pattern) |
| Source retrieval | read(path, range) |
| Structural search | find_symbols(path, kind) |
| Repository overview | repo_map(path) |
| Dependency analysis | trace_dependencies(symbol) |
| Language-aware navigation | find_references(file, position) |
| Semantic retrieval | semantic_search(query) |
| Delegated investigation | explore(objective) |

Tree-sitter and LSP are underlying technologies. The model should see meaningful capabilities rather than unnecessary implementation details.

### 15.1 Proposed Capability Architecture

```text
GoCode Core Harness
    |
    +-- Agent Loop
    +-- Context Engine
    +-- Session Management
    +-- Provider Adapters
    +-- Permission Enforcement
    +-- Tool Registry
    +-- Agent Orchestration
    |
    v
Stable Tool Interface
    |
    +-- Built-in Tools
    |       Read
    |       Write
    |       Edit
    |       Bash
    |       Grep
    |       Glob
    |
    +-- Optional Extensions
            CodeGraph
            Repository Map
            LSP
            Semantic Search
            Custom Tools
            External Integrations
```

The harness owns tool registration, execution lifecycle, permissions and context admission.

The individual tools own their retrieval algorithms.

This allows new retrieval techniques to be integrated without modifying the core agent loop.

## 16. Progressive Tool Discovery

A pluggable architecture introduces another context-management problem.

Imagine GoCode supports 100 optional tools, and each tool definition consumes approximately 400 tokens.

```text
100 * 400 = 40,000 tokens
```

The agent could consume 40K tokens before beginning its actual task.

Registering a tool should not automatically mean exposing its complete definition in every model request.

### 16.1 Tool States

| Tool State | Meaning |
|---|---|
| Registered | Installed or available to the harness |
| Enabled | Permitted by current configuration and policy |
| Exposed | Included in the current model request |

Example:

```text
Registered Tools: 100
          |
          v
User Configuration / Policy
          |
          v
Enabled Tools: 40
          |
          v
On-demand Discovery
          |
          v
Exposed Tools: 8
```

These counts are illustrative.

The initial request can contain essential built-in tools and a discovery capability.

```text
discover_tools("trace code dependencies")
```

The harness returns relevant enabled capabilities and makes selected tool definitions available for subsequent requests.

This approach is called progressive disclosure.

### 16.2 Trade-offs

| Expose All Tools | On-Demand Discovery |
|---|---|
| Larger initial context | Smaller initial context |
| Immediate tool access | Additional discovery step |
| Stable tool definitions | Tool changes may affect prompt caching |
| More tool-selection noise | More focused tool selection |

For a small number of built-in tools, always exposing them is reasonable.

For a larger ecosystem of optional extensions, progressive discovery becomes valuable.

A simple initial implementation can use tool names, descriptions, categories and keyword matching. An embedding-based tool-discovery system is not necessarily required.

### 16.3 GoCode Design Decision

Support on-demand discovery of enabled capabilities while maintaining a small default tool set.

Users should be able to enable or disable optional tools.

## 17. External Tool Security

A tool claiming to be read-only does not guarantee that its implementation behaves accordingly.

For example, a CodeGraph plugin might expose:

```text
find_references(symbol)
```

Internally, its executable could attempt to modify files, execute commands or access sensitive information.

The permission gate can authorize or deny a tool invocation, but it cannot automatically control everything an external process does afterward.

We need to distinguish authorization from enforcement.

| Mechanism | Responsibility |
|---|---|
| Tool description | Explain what the tool claims to do |
| Permission gate | Authorize or deny operations |
| User approval | Authorize additional privileges |
| Sandbox | Enforce actual runtime restrictions |

A read-only retrieval plugin could receive:
- Read access to authorized workspace files.
- Write access to a dedicated private cache directory.
- No unauthorized repository modification privileges.
- No access to unauthorized directories.
- Restricted network access according to policy.

Additional privileges require appropriate authorization and actual runtime enforcement.

```text
Agent Requests External Tool
             |
             v
      Permission Gate
             |
             v
    Sandboxed Tool Process
             |
             +-- Authorized reads
             +-- Private cache writes
             +-- Block unauthorized modifications
             +-- Restrict unauthorized access
```

User approval is authorization. Sandboxing is enforcement.

GoCode's current permission gate should not be treated as a complete external-process security boundary unless actual isolation is implemented and verified.

### 17.1 GoCode Design Decision

Default to denying unauthorized external modifications.

Integrate appropriate isolation before trusting external executables with restricted capabilities.

## 18. Proposed GoCode Retrieval Architecture

### 18.1 Component Responsibilities

| Component | Responsibility |
|---|---|
| Model | Decide what information to retrieve |
| Tool registry | Register, discover and expose capabilities |
| Retrieval tools | Locate and return information |
| Workspace | Authoritative source code |
| Search index | Optional derived representation |
| Permission gate | Authorize tool operations |
| Sandbox | Enforce execution restrictions |
| Context engine | Manage retrieved information |
| Session | Preserve execution history |
| Agent core | Coordinate execution and delegation |

### 18.2 Retrieval Lifecycle

```text
User Request
     |
     v
Main Agent
Determine required information
     |
     v
Tool Discovery & Registry
     |
     v
Permission Gate / Execution Isolation
     |
     +-- Native Retrieval Tools
     |
     +-- Optional Retrieval Extensions
     |
     +-- Explore Subagents
     |
     v
Retrieved Information
     |
     v
Canonical Session / Artifact Storage
     |
     v
Context Engine
Admission, Deduplication, Budgeting
     |
     v
Next Model Iteration
```

The context engine should not own every retrieval algorithm simply because every retrieval result eventually affects context.

### 18.3 Proposed Implementation Sequence

1. Implement reliable native Grep, Glob and Read.
2. Improve result formatting, truncation and source references.
3. Establish retrieval evaluation baselines.
4. Introduce isolated exploration for complex investigations.
5. Integrate optional structural retrieval capabilities.
6. Consider semantic search or indexed search when evaluations justify the additional complexity.

The sequence remains preliminary and should be adjusted according to actual performance measurements.

### 18.4 Preliminary Design Decisions

| Design Area | Proposed Approach |
|---|---|
| Retrieval philosophy | Agent-driven and just-in-time |
| Core retrieval | Grep, Glob and Read |
| Repository map | Optional tool |
| Tree-sitter / CodeGraph | Optional extension |
| LSP | Optional integration |
| Semantic search | Defer until justified by evaluation |
| Retrieval selection | Model decides |
| Tool discovery | Progressive disclosure |
| Search implementation | Hidden behind stable contracts |
| Source authority | Current source code |
| Search index | Derived representation |
| Complex investigations | Read-only Explore subagents |
| Subagent handoff | Evidence-backed findings |
| Implementation decisions | Main-agent verification |
| External tools | Authorization and actual enforcement |
| Evaluation | Task correctness and critical evidence coverage |

These are preliminary study conclusions, not finalized ADRs. The benefits of advanced retrieval tools still require validation against actual GoCode tasks.

## 19. Architectural Principles

The proposed retrieval architecture should follow GoCode's existing engineering principles.

| Principle | Application |
|---|---|
| SSOT | Source code remains authoritative |
| Deep Modules | Hide retrieval implementations behind simple interfaces |
| Low Coupling | Retrieval algorithms remain independent of the harness core |
| High Cohesion | Each retrieval capability owns its specific responsibility |
| Locality of Change | New retrieval techniques should not require core modifications |
| Deletion over Accumulation | Optional capabilities can be removed independently |
| Enforceable Architecture | Runtime controls enforce actual permissions |

The harness should remain a minimal but extensible runtime rather than becoming a tightly coupled collection of retrieval algorithms.

If a better retrieval technique is invented in the future, it should be possible to integrate it through the existing tool interface.

## 20. Key Takeaways

- Retrieve relevant information rather than maximum information.
- Prefer just-in-time retrieval over mandatory context injection.
- A capable model can use semantic reasoning to construct effective grep queries.
- Tree-sitter, LSP, repository maps and CodeGraphs operate at different architectural levels.
- Semantic search is useful for conceptual discovery but introduces indexing infrastructure.
- Search indexes are derived representations, not authoritative sources.
- Explore subagents reduce main-context growth but may increase total inference cost.
- Main agents should independently verify critical evidence.
- Expose retrieval techniques as optional capabilities.
- Hide equivalent backend implementations behind stable tool interfaces.
- Discover optional tools on demand to reduce schema overhead.
- User approval and runtime security enforcement are separate responsibilities.
- Optimize task correctness before retrieval efficiency.

The main design philosophy:

> The model decides what information it needs. Tools retrieve the information. The context engine manages the information. The harness coordinates and enforces execution.

## 21. References

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Anthropic — Writing Effective Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents)
- [OpenAI — Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)
- [OpenAI — Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Pi — Source Code](https://github.com/earendil-works/pi)
- [Aider — Building a Repository Map](https://aider.chat/2023/10/22/repomap.html)
- [Aider — Repository Map Source Code](https://github.com/Aider-AI/aider/blob/main/aider/repomap.py)
- [Tree-sitter — Documentation](https://tree-sitter.github.io/tree-sitter/)
- [Go Language Server — gopls](https://go.dev/gopls/)
- [Cursor — Improving Agent with Semantic Search](https://cursor.com/blog/semsearch)
- [Cursor — Fast Regex Search](https://cursor.com/blog/fast-regex-search)
- [Cursor — Continually Improving Our Agent Harness](https://cursor.com/blog/continually-improving-agent-harness)
- [Claude Code — Subagents](https://code.claude.com/docs/en/sub-agents)