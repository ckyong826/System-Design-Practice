
> GoCode Context Engineering Research | Chapter 5 of 8

## 1. Introduction

In previous chapters, we studied how LLMs consume context, how harnesses construct model requests, how to manage token budgets, and how agents retrieve relevant information. However, as an agent continues working, its context will inevitably grow.

A coding agent may repeatedly read source files, execute commands, investigate different hypotheses, modify files, and run tests. Each operation produces new information that potentially enters the context window.

The problem is that not all accumulated information remains useful throughout the task. Some information becomes outdated, some is duplicated, and some is only relevant during a particular investigation.

The objective of context reduction is to reduce unnecessary context while preserving the information required to complete the task successfully.

**The fundamental question is: how can an agent forget information without forgetting how to complete its task?**

A good context engine should balance:

- Context size and token consumption.
- Information quality and relevance.
- Prompt caching efficiency.
- Information recoverability.
- Task completion and reasoning continuity.

Context reduction should not be evaluated solely by how many tokens it removes. A highly compressed context that causes the agent to forget user requirements or repeat its investigation is a failed optimization.

## 2. Context Reduction Taxonomy

Context reduction is a broad category containing several different techniques. Compaction is only one of them.

| Technique | Description | Requires LLM | Potential information loss |
|---|---|---|---|
| Deduplication | Avoid storing repeated information | No | Low |
| Offloading | Move large information into external storage | No | Low if recoverable |
| Truncation | Limit the amount of information returned | No | High if not recoverable |
| Pruning | Remove unnecessary information from active context | No | Depends on selection |
| Semantic deduplication | Merge information with similar meanings | Sometimes | Possible |
| Summarization | Compress information into a shorter textual representation | Usually | Possible |
| Native compaction | Use provider-specific context compression | Provider-specific | Not always observable |

These techniques solve different problems and should not be treated as interchangeable.

For example, deduplication prevents context from growing unnecessarily, while pruning removes information that has already entered the context. Offloading moves information elsewhere, while summarization changes how that information is represented.

```mermaid
flowchart TD
    A[Context Reduction] --> B[Prevent Context Growth]
    A --> C[Reduce Existing Context]
    B --> D[Incoming Deduplication]
    B --> E[Output Offloading]
    C --> F[Historical Pruning]
    C --> G[Compaction]
    G --> H[Structured Summarization]
    G --> I[Provider Native Compaction]
```

The general principle is to prefer reversible and deterministic operations before introducing lossy compression.

## 3. Context Deduplication

### 3.1 What is deduplication?

Deduplication means avoiding unnecessary copies of the same information within the active context.

Imagine an agent reads `agent.go`, which contains 5,000 tokens. During a long coding task, the agent reads the same unchanged file five times.

Without deduplication, the file occupies approximately 25,000 tokens. With deduplication, the harness can return the full content once and provide references for subsequent reads.

```text
Without deduplication:

Read #1 → agent.go content (5K)
Read #2 → agent.go content (5K)
Read #3 → agent.go content (5K)
Read #4 → agent.go content (5K)
Read #5 → agent.go content (5K)

Total: 25K tokens

With deduplication:

Read #1 → agent.go content (5K)
Read #2 → Reference to read #1
Read #3 → Reference to read #1
Read #4 → Reference to read #1
Read #5 → Reference to read #1

Total: Approximately 5K tokens + reference overhead
```

This reduces context growth without modifying existing history, which helps preserve the reusable prompt prefix.

### 3.2 Exact Deduplication

Exact deduplication determines whether two pieces of information are identical. For file reads, this can be implemented using content hashes, file identities and read ranges.

A conceptual read record might look like this:

```go
type ReadRecord struct {
    Path        string
    ContentHash string
    StartLine   int
    EndLine     int
    ResultID    string
}
```

When the agent requests the same file again, the harness checks whether the file content and requested range match a previous result.

However, checking the content hash alone is insufficient. The harness also needs to determine whether the previous result remains accessible to the model.

```mermaid
flowchart TD
    A[Agent Reads File] --> B{Previously Read?}
    B -->|No| F[Return Full Content]
    B -->|Yes| C{Content and Range Match?}
    C -->|No| F
    C -->|Yes| D{Previous Result Accessible?}
    D -->|No| F
    D -->|Yes| E{Force Reread Requested?}
    E -->|Yes| F
    E -->|No| G[Return Reference]
```

### 3.3 The Context Visibility Problem

Suppose an agent previously read a file in tool result #12. Later, context compaction removes that result from the active context.

The original result may still exist in session storage, but the model cannot automatically access it.

```text
Before compaction:

Active Context
├── User request
├── Tool result #12: Full file content
└── Recent conversation

After compaction:

Active Context
├── Compaction summary
└── Recent conversation

Session Storage
└── Tool result #12: Full file content
```

Returning only "Refer to tool result #12" would be insufficient unless the model has a mechanism to retrieve that result.

This introduces two independent validity checks:

| Validity | Question |
|---|---|
| Content validity | Is the previous information still accurate? |
| Context validity | Can the model still access that information? |

Both conditions matter when implementing deduplication.

Even if an old result remains visible, information buried deep inside a large context window may be difficult for the model to utilize effectively. Therefore, the agent should be allowed to request the original content again.

For example:

```json
{
    "path": "agent.go",
    "force": true
}
```

The harness optimizes context by default, but the agent retains control over information retrieval.

### 3.4 Partial Deduplication

Partial deduplication attempts to eliminate overlapping information.

For example:

```text
Read #1: Lines 1–100
Read #2: Lines 51–150

Overlapping: Lines 51–100
New content: Lines 101–150
```

The harness could return only lines 101–150 and reference the previous result for the overlapping lines.

However, this might make the source code harder for the model to understand. A complete function could span the overlapping range, and splitting its representation across multiple tool results introduces unnecessary cognitive overhead.

For GoCode, whole-result deduplication is a simpler starting point. Partial deduplication should only be introduced if evaluations demonstrate meaningful improvements.

### 3.5 Semantic Deduplication

Unlike exact deduplication, semantic deduplication attempts to identify information with equivalent meanings.

For example:

```text
Observation A:
Permission checking occurs before tool execution.

Observation B:
The executor validates permissions before invoking the tool.
```

These observations communicate similar information and could potentially be merged.

However, consider the following:

```text
A: Permission checking occurs before tool execution.

B: Permission checking occurs before every tool execution.
```

The word "every" introduces an additional guarantee. A similarity-based algorithm may incorrectly treat these statements as equivalent.

| Method | Advantages | Disadvantages |
|---|---|---|
| Content hashing | Fast and deterministic | Only detects identical content |
| Normalized matching | Detects superficial differences | May remove meaningful formatting |
| Embedding similarity | Detects related meanings | Similarity does not guarantee equivalence |
| LLM-based merging | Can understand nuanced differences | Expensive and potentially lossy |

GoCode should initially avoid introducing an independent semantic deduplication engine. Structured summarization can handle semantic merging during compaction when necessary.

## 4. Context Freshness and Invalidation

Deduplication becomes more complicated when information changes over time.

Consider the following execution:

```mermaid
flowchart LR
    A[Read File Version A] --> B[Agent Edits File]
    B --> C[Read File Version B]
    C --> D[User Edits File Externally]
    D --> E[Actual File Version C]
```

The model may believe Version B is the latest version, even though the filesystem now contains Version C.

Retaining the latest tool result does not guarantee that the result remains accurate.

For coding agents, the source code itself remains the single source of truth. Tool results, indexes, repository maps and stored observations are representations of that source at a particular point in time.

| Event | Required behavior |
|---|---|
| Agent modifies a file | Invalidate previous read identity |
| User modifies a file externally | Detect changes before relying on old content |
| Compaction removes a result | Invalidate direct references to that active-context result |
| File is deleted or renamed | Update or invalidate associated references |

### 4.1 Should we immediately remove outdated information?

Suppose the agent reads Version A, modifies the file and subsequently reads Version B.

Immediately removing Version A from the historical context could invalidate a previously cached prefix. It may also remove useful historical information about what changed.

A better approach is to append Version B with explicit version metadata.

```text
Tool result #12:
permission.go — Version A

Tool result #13:
File successfully modified.

Tool result #14:
permission.go — Version B
Supersedes tool result #12 for the same file range.
```

During normal execution, the existing prefix remains stable. When the context engine performs batch pruning or compaction, outdated versions become candidates for removal.

**Historical state and current state serve different purposes. The current filesystem is authoritative, while historical state provides evidence of previous actions.**

For GoCode V1, checking file contents during reads and validating expected content before modifications may be sufficient. A filesystem watcher is not necessarily required initially.

## 5. Tool Result Offloading

### 5.1 What is offloading?

Offloading means storing information outside the active model context and providing a smaller representation with a retrieval mechanism.

Imagine the agent runs:

```bash
go test ./... -v
```

The command produces 40,000 tokens of output. Most of that output consists of successful tests, while only a small portion describes the actual failure.

Sending the entire output to the model would unnecessarily increase context consumption.

```mermaid
flowchart TD
    A[Bash Command] --> B[40K Tokens of Output]
    B --> C[Artifact Storage]
    B --> D[Generate Bounded Preview]
    C --> E[Full Original Output]
    D --> F[1K Token Preview and Reference]
    F --> G[Active Model Context]
    G -->|Retrieve when needed| E
```

The harness could return:

```text
Command: go test ./... -v
Exit code: 1
Duration: 12.5 seconds

Output preview:
--- FAIL: TestSessionCancellation
Expected process termination.
Received timeout after 5 seconds.

Output truncated.
Full output: artifact://session-42/bash-17
```

Instead of adding 40K tokens to the conversation, the harness adds only a small preview.

The original output remains recoverable.

### 5.2 Offloading vs. Truncation

These concepts are related but fundamentally different.

| Technique | Original information preserved? | Retrievable? |
|---|---|---|
| Truncation without storage | No | No |
| Offloading with artifact storage | Yes | Yes |

Truncating the beginning or end of a command output may accidentally remove important details. The relevant error might appear somewhere in the middle.

Offloading provides the agent with the ability to recover those details without executing the command again.

This is particularly important for tools with side effects. A deployment command, migration script or file modification should not be repeated simply because its output was removed from context.

### 5.3 How existing harnesses use offloading

Manus describes using the filesystem as an external information store, allowing its agent to retain references instead of keeping all information inside the context window.

Cursor similarly describes dynamically moving large tool responses into files that the agent can retrieve when necessary.

The underlying philosophy is that the model does not need to remember every piece of information continuously. It needs to know where to find that information when required.

For GoCode, there are two possible designs.

| Approach | Advantage | Disadvantage |
|---|---|---|
| Reuse existing file read tools | Minimal additional implementation | Requires careful artifact access control |
| Introduce `read_artifact` | Explicit retrieval contract | Additional tool definition and implementation |

Reusing existing tools is a reasonable starting point, provided artifact access is properly scoped and cannot bypass runtime permissions.

## 6. Historical Context Pruning

Pruning removes unnecessary information from the existing active context.

Unlike incoming deduplication and offloading, historical pruning modifies information that has already entered the model request. Therefore, it may invalidate part of the reusable prompt prefix.

Consider the following context:

| Information | Tokens | Relevance |
|---|---:|---|
| Initial repository exploration | 15K | Low |
| Old successful test logs | 10K | Low |
| Superseded source files | 20K | Low |
| Current source code | 10K | High |
| Current test failures | 5K | High |
| User requirements and decisions | 5K | Critical |

The harness could prune the first three categories while preserving the information needed for the current task.

### 6.1 Recoverable does not mean safe to prune

A common mistake is assuming that any recoverable information can safely be removed.

For example, the latest source file can be retrieved again from the filesystem. However, if the agent is actively modifying that file, removing its content may cause an immediate reread.

This creates unnecessary tool calls and may contribute to context thrashing.

Pruning decisions should consider three dimensions:

- **Recoverability:** Can the original information be retrieved again?
- **Relevance:** Is the information still useful for the current task?
- **Importance:** What happens if the information is removed?

| Information | Recommended treatment |
|---|---|
| Old successful build logs | Eligible for pruning |
| Unrelated repository exploration | Eligible for pruning |
| Superseded file versions | Eligible if no longer needed |
| Current source code | Prefer retention |
| Latest unresolved test failure | Prefer retention |
| User requirements | Protect |
| Applicable AGENTS.md instructions | Protect or reconstruct |
| Pending tool interactions | Protect |

Age alone should not determine whether information is removed.

### 6.2 Batch Pruning

Pruning old context after every agent iteration can repeatedly invalidate prompt caching.

Instead, the harness can accumulate eligible pruning candidates and remove them in a single operation when context pressure becomes significant.

```text
Continuous pruning:

Append → Prune → Append → Prune → Append → Prune

Potentially frequent cache invalidation.

Batch pruning:

Append → Append → Append → Threshold → Batch Prune

Longer periods of stable prefix reuse.
```

Anthropic's context editing API supports configuring a minimum number of tokens to clear during a tool-result clearing operation. This helps balance context reduction against the cost of cache invalidation.

This is consistent with our earlier resource-management principle: optimize overall task performance rather than individual cache-hit percentages.

## 7. Context Compaction

Compaction is the process of replacing a large amount of accumulated context with a smaller representation.

Unlike deterministic pruning, compaction generally attempts to preserve the meaning and important information of the original history.

For example, a conversation containing 100K tokens could be reduced to 40K tokens by summarizing older interactions while retaining recent messages and reconstructing applicable instructions.

```mermaid
flowchart TD
    A[Original Context: 100K] --> B[Protected Instructions]
    A --> C[Older History]
    A --> D[Recent Working Context]
    C --> E[Generate Structured Summary]
    B --> F[Compacted Context: 40K]
    E --> F
    D --> F
```

Compaction does not necessarily delete original history from storage. It changes the active representation that is sent to the model.

The original conversation should remain available for recovery, debugging and session reconstruction.

### 7.1 Threshold-Based vs. Semantic-Based Compaction

There are two distinct questions when designing a compaction mechanism:

1. When should compaction happen?
2. Which information should compaction preserve?

Threshold-based triggering initiates compaction when token consumption reaches a configured fill line.

Semantic-based triggering initiates compaction at meaningful task boundaries, such as when investigation finishes and implementation begins.

```text
Threshold-based triggering:

Explore → Investigate → Implement → Threshold → Compact

Semantic-based triggering:

Explore → Investigate → Investigation Complete
                               ↓
                            Compact
                               ↓
                           Implement
```

| Approach | Advantages | Disadvantages |
|---|---|---|
| Threshold-based | Predictable and relatively simple | May retain unnecessary context |
| Semantic-based | Can remove information at natural task transitions | Difficult to determine safe boundaries |
| Continuous compaction | Maintains smaller context | Frequent information loss and cache invalidation |

GoCode should initially use threshold-based triggering with structured, meaning-aware compression.

Investigation information can remain useful during implementation. Therefore, compacting merely because an investigation has finished may prematurely discard valuable details.

Semantic triggering can be evaluated as a future optimization.

## 8. Safe Compaction Boundaries

Compaction must preserve both semantic integrity and protocol integrity.

Imagine the model produces the following sequence:

```text
User request
    ↓
Assistant reasoning
    ↓
Tool call: call_001
    ↓
Tool result: call_001
    ↓
Assistant response
```

Removing the tool call while retaining its associated result could create an invalid model request.

Different providers impose different requirements on how tool calls, results and reasoning items must be retained.

Therefore, compaction cannot simply remove arbitrary messages until the token budget fits.

### 8.1 How Pi selects compaction boundaries

Pi's documented approach walks backwards through conversation history, accumulating estimated tokens until its recent-history retention target is reached. It then identifies an appropriate cut point and summarizes the older portion.

A simplified conceptual algorithm is:

```go
func FindCutPoint(
    history []ContextItem,
    keepRecentTokens int,
) int {
    total := 0

    for i := len(history) - 1; i >= 0; i-- {
        total += EstimateTokens(history[i])

        if total >= keepRecentTokens {
            return FindSafeBoundary(history, i)
        }
    }

    return 0
}
```

This is illustrative pseudocode rather than Pi's actual implementation.

The difficult part is determining whether the selected boundary is safe.

A safe boundary should:

- Preserve tool-call and tool-result relationships.
- Preserve required provider-specific reasoning state.
- Protect unfinished interactions.
- Retain important user requirements and task decisions.
- Produce a valid provider-compatible request.

### 8.2 Compaction During Parallel Tool Execution

Suppose the model generates three parallel tool calls. Two have completed, but the third is still executing.

```mermaid
flowchart TD
    A[Assistant Response] --> B[Tool Call A]
    A --> C[Tool Call B]
    A --> D[Tool Call C]
    B --> E[Completed]
    C --> F[Completed]
    D --> G[Still Running]
    E --> H[Wait for Execution Boundary]
    F --> H
    G --> H
    H --> I[Compact Eligible Older History]
```

For GoCode V1, the simplest approach is to wait until the complete tool-call batch reaches a coherent execution boundary before performing compaction.

If emergency compaction is necessary, the harness may compact an independent, completed portion of older history while protecting the ongoing tool-call batch, provided the provider protocol allows it.

Anchored summarization alone does not guarantee protocol integrity. The harness and provider adapter must validate the resulting context.

## 9. Structured Summarization

### 9.1 Naive Summarization

A naive compaction prompt might say:

```text
Summarize the conversation and preserve important information.
```

The resulting summary could be:

```text
The user requested permission system improvements.
Several files were modified, and some tests remain failing.
```

Although this summary is short, it is insufficient for a coding agent to continue working.

It does not explain which files were modified, what architectural decisions were made, which tests failed or what should happen next.

### 9.2 Structured Summarization

A better approach is to generate a structured task checkpoint.

```markdown
# Task Summary

## Objective
Centralize permission enforcement.

## User Requirements
- Do not introduce external dependencies.
- Preserve existing behavior.
- Maintain cancellation semantics.

## Architectural Decisions
- Use a single canonical permission gate.
- Keep permission policy independent of individual tools.

## Completed Work
- Investigated existing execution paths.
- Consolidated permission checking.
- Updated regression tests.

## Relevant Files
- internal/permission/gate.go
- internal/agent/executor.go

## Current Problems
- TestSessionCancellation still fails.

## Rejected Approaches
- Moving permission enforcement into individual tools.

## Next Steps
- Investigate the cancellation failure.
- Run the complete regression suite.
- Review the final diff.

## Uncertainty
- A race condition is suspected but has not been confirmed.
```

This summary is not designed to describe the conversation to a human. It is designed to provide sufficient task state for the next model invocation.

### 9.3 Preserving Epistemic State

Compaction must preserve the difference between confirmed facts, hypotheses, rejected ideas and unresolved questions.

Consider this original observation:

```text
The cancellation bug might be caused by a race condition.
```

An incorrect summary might state:

```text
The cancellation bug is caused by a race condition.
```

The compactor has transformed an unverified hypothesis into a confirmed fact.

This can mislead subsequent investigation and cause the agent to implement the wrong solution.

A good summary should explicitly preserve uncertainty, evidence, failed approaches and verification status.

## 10. Anchored Iterative Summarization

Factory describes a structured approach called anchored iterative summarization.

The objective is to improve information retention across repeated compaction cycles.

### 10.1 Traditional Recursive Summarization

Traditional summarization repeatedly generates a new summary from the previous summary and newly accumulated history.

```mermaid
flowchart TD
    A[History A] --> B[Summary 1]
    B --> C[Combine with History B]
    C --> D[Summary 2]
    D --> E[Combine with History C]
    E --> F[Summary 3]
    F --> G[Continue Repeating]
```

Each summarization can introduce information loss. If an important decision disappears from Summary 2, later summaries may never recover it.

### 10.2 Anchored Iterative Summarization

Instead of repeatedly creating an unrestricted summary, anchored summarization maintains a stable structure and updates it with newly accumulated information.

```mermaid
flowchart LR
    A[Previous Structured Summary] --> C[Merge and Reconcile]
    B[New Conversation History] --> C
    C --> D[Updated Structured Summary]
    D --> E[Next Compaction Cycle]
```

The summarizer is instructed to preserve existing valid information, add newly discovered facts, update changed decisions and remove or mark superseded information.

For example:

```text
Previous summary:
Decision: Use Redis for caching.

New user instruction:
Do not introduce Redis. Use in-memory caching instead.

Updated summary:
Active decision: Use in-memory caching.
Superseded decision: Use Redis.
Reason: Latest explicit user instruction.
```

The old decision remains useful as historical information, but it must no longer influence the current implementation as an active instruction.

The latest explicit user instruction should be followed unless it conflicts with higher-authority policy. The agent should only request clarification when the instructions are genuinely ambiguous.

### 10.3 Comparison

| Property | Recursive Summarization | Anchored Summarization |
|---|---|---|
| Output structure | May change every time | Stable sections |
| Updating existing information | Implicit | Explicit |
| Conflicting decisions | May be incorrectly merged | Reconciliation is encouraged |
| Information retention | Model-dependent | More explicitly targeted |
| Implementation complexity | Lower | Moderate |
| Guaranteed correctness | No | No |

Anchored summarization does not eliminate information loss. It provides a better structure for managing accumulated task knowledge.

Factory reports benefits from this approach in its own compression evaluations, but GoCode should independently evaluate its effectiveness.

## 11. Native vs. Harness-Managed Compaction

There are two major architectural approaches to implementing compaction.

### 11.1 Harness-Managed Compaction

The harness selects the context to compress, constructs a summarization request, calls an LLM and validates the resulting summary.

```mermaid
flowchart TD
    A[Context Engine] --> B[Select Eligible History]
    B --> C[Construct Summarization Request]
    C --> D[LLM]
    D --> E[Structured Text Summary]
    E --> F[Validate and Persist]
    F --> G[New Active Context]
```

The harness owns the compaction algorithm and can use an ordinary model-generation API.

This approach is portable across providers and relatively easy to inspect and debug.

### 11.2 Provider-Native Compaction

Some providers expose dedicated compaction capabilities optimized for their models and APIs.

```mermaid
flowchart TD
    A[Context Engine] --> B[Provider Compaction API]
    B --> C[Provider Specific Compressed State]
    C --> D[Validate Compatibility and Budget]
    D --> E[New Active Context]
```

The resulting state may be a readable summary or an opaque provider-specific representation.

The advantage is that the provider may have additional knowledge about its own model's continuation requirements. However, the result may not be portable to another provider.

### 11.3 How Existing Harnesses Approach Compaction

| Harness | Approach |
|---|---|
| Codex | Supports local and provider-native compaction paths |
| Claude Code | Automatic compaction; Anthropic also offers API-level context editing and compaction |
| Pi | Harness-managed summarization with recent-history retention |
| Factory | Anchored iterative summarization |
| OpenCode | Structured summaries and context pruning |
| Gemini CLI | Chat compression and context-management services |
| OpenHands | Context condensation over execution history |

Codex's local compaction implementation is particularly interesting because it reconstructs applicable initial context after summarization rather than relying entirely on the summary to preserve instructions.

This reinforces the principle that authoritative information should come from its original source whenever possible.

Claude Code's complete implementation is not publicly documented. Its observable behavior and Anthropic's API capabilities should not be treated as proof of an identical internal implementation.

### 11.4 Trade-offs

| Consideration | Native Compaction | Harness-Managed Compaction |
|---|---|---|
| Provider optimization | Potentially better | Generic |
| Portability | Limited | High |
| Human readability | Provider-dependent | Usually readable |
| Debugging | Potentially difficult | Easier |
| Vendor coupling | Higher | Lower |
| Implementation control | Lower | Higher |
| Information retention | Requires evaluation | Requires evaluation |

### 11.5 GoCode Design Decision

Our preliminary direction is to prefer provider-native compaction when it is supported, compatible with the current task, and demonstrated to be effective. Otherwise, fall back to a portable structured summarizer.

The context engine should expose a single canonical compaction lifecycle rather than implement separate context engines for each provider.

```mermaid
flowchart TD
    A[Context Engine] --> B{Compatible Native Compaction Available?}
    B -->|Yes| C[Native Compactor]
    B -->|No| D[Structured Compactor]
    C --> E{Successful and Valid?}
    E -->|Recoverable Failure| D
    E -->|Yes| F[Commit Compaction]
    D --> G{Successful and Valid?}
    G -->|Yes| F
    G -->|No| H[Preserve Previous State]
```

A conceptual interface could be:

```go
type Compactor interface {
    Compact(
        ctx context.Context,
        request CompactionRequest,
    ) (CompactionResult, error)
}
```

Provider-specific implementation details remain inside compatible adapters.

Native compaction should not be assumed superior simply because it is provided by the model vendor. Both strategies should be evaluated.

Portable fallback also requires access to portable session history. An encrypted provider-specific compaction item cannot simply be interpreted by another provider.

## 12. Protected Context

Not all context should be treated as equally compressible.

Some information represents temporary observations, while other information defines the task's objective, requirements and execution boundaries.

A context engine should distinguish between three broad categories.

| Category | Examples | Treatment |
|---|---|---|
| Protected context | User requirements, runtime policy, project rules | Preserve or reconstruct |
| Working context | Current plans, decisions, findings, recent code | Retain or summarize carefully |
| Transient context | Old logs, duplicate reads, unrelated exploration | Prune or offload |

```mermaid
flowchart TD
    A[Available Context] --> B[Protected Context]
    A --> C[Working Context]
    A --> D[Transient Context]
    B --> E[Preserve or Reconstruct]
    C --> F[Structured Compression]
    D --> G[Prune or Offload]
    E --> H[Prepared Model Context]
    F --> H
    G --> H
```

For example, if the user explicitly states that no external dependencies should be introduced, this requirement should not depend entirely on an LLM-generated summary.

The harness should preserve the authoritative instruction or maintain a validated task requirement that can be reconstructed after compaction.

However, protecting every user message indefinitely is not practical. Requirements can change, become irrelevant or be superseded.

The context engine must preserve current authoritative requirements rather than permanently retaining every historical instruction.

For enforceable security restrictions, the permission gate remains authoritative regardless of what the model remembers.

## 13. External Working Memory

### 13.1 Why compaction alone is insufficient

Imagine a coding agent performs six compactions throughout a long-running task.

During these compactions, an important architectural decision gradually disappears from the summary. The agent then implements an approach that was previously rejected.

Although every compaction successfully reduced token consumption, the overall compaction strategy has failed.

One solution is to maintain important task state independently from conversation summaries.

```text
Conversation History
├── Messages
├── Tool calls
├── Tool results
├── Investigation
└── Compaction records

Working Memory
├── Objective
├── Requirements
├── Architectural decisions
├── Completed work
├── Pending tasks
└── Verification status
```

A conceptual GoCode task file might look like:

```json
{
    "objective": "Centralize permission enforcement",
    "constraints": [
        "No external dependencies",
        "Preserve backward compatibility"
    ],
    "decisions": [
        {
            "id": "D001",
            "content": "Use a canonical permission gate",
            "status": "active"
        }
    ],
    "completed": [
        "Investigate existing execution paths"
    ],
    "pending": [
        "Implement permission gate",
        "Run regression tests"
    ]
}
```

This could be stored in a JSON, JSONL or Markdown file, depending on the eventual memory architecture.

### 13.2 Saving information does not guarantee recall

An external task file is only useful if the model can retrieve or receive its contents when necessary.

```mermaid
flowchart TD
    A[Conversation History] --> B[Context Compaction]
    C[External Task State] --> D[Context Reconstruction]
    B --> D
    E[Authoritative Instructions] --> D
    F[Recent Messages] --> D
    D --> G[Prepared Model Request]
```

The context engine should reconstruct relevant working memory after compaction rather than assume the model will remember that the external file exists.

A todo list can help track progress, but it cannot replace architectural decisions, requirements or verified execution evidence.

This becomes the foundation of Chapter 6: Context Lifecycle and Memory.

## 14. Transactional Compaction and Failure Recovery

Compaction should behave similarly to a transaction.

The original active context should remain recoverable until the replacement context has been successfully generated, validated and committed.

Consider potential failures:

- The user cancels the compaction.
- The network disconnects.
- The summarizer produces incomplete output.
- The generated summary exceeds its allocated budget.
- The replacement context violates the provider's protocol.
- GoCode crashes before committing the new context.

The harness should not destroy its previous working state merely because compaction has started.

```mermaid
flowchart TD
    A[Current Context V1] --> B[Generate Candidate V2]
    B --> C[Validate Candidate]
    C --> D{Valid?}
    D -->|Yes| E[Persist Compaction Record]
    E --> F[Activate Context V2]
    D -->|No| G[Retain Context V1]
    G --> H[Bounded Retry or Controlled Failure]
```

Validation should include:

| Validation | Deterministic? |
|---|---|
| Summary is present and structurally valid | Yes |
| Prepared request fits the token budget | Subject to counting accuracy |
| Tool-call relationships remain valid | Yes |
| Artifact references are accessible | Yes |
| Required original instructions remain available | Yes |
| Provider-specific continuation state is compatible | Provider-dependent |
| Every important semantic fact is preserved | Not completely |

A structurally valid summary can still contain incorrect information. Semantic quality must therefore be evaluated independently.

Also, retaining the previous context does not necessarily mean it can be sent to the model if it already exceeds the hard limit. The harness may need further deterministic reduction, bounded recovery or a controlled stop.

## 15. Repeated Compaction and Information Degradation

Repeated compression can gradually degrade information quality. This is sometimes called summary drift.

```text
Original information:
A + B + C + D + E

Compaction #1:
A + B + C + D

Compaction #2:
A + B + C

Compaction #3:
A + C

Compaction #4:
A
```

This example is illustrative rather than an empirical model of LLM compression.

Even relatively small information losses can accumulate when subsequent summaries depend entirely on previous summaries.

Possible consequences include:

- Forgetting original requirements.
- Repeating previously rejected approaches.
- Losing exact file paths or symbol names.
- Turning assumptions into facts.
- Repeating investigations.
- Introducing architectural inconsistencies.
- Losing awareness of incomplete work.

To reduce information degradation, GoCode should combine structured summaries, protected requirements, recoverable original history, current source code and external working memory.

The compactor should not become the sole source of truth for task knowledge.

## 16. Proposed GoCode Context Reduction Architecture

Combining the concepts from this chapter produces the following preliminary lifecycle.

```mermaid
flowchart TD
    A[Tool Execution] --> B[Persist Original Result]
    B --> C[Incoming Result Optimization]
    C --> D[Exact Deduplication]
    D --> E[Offload Large Results]
    E --> F[Append to Active Context]
    F --> G[Estimate Token Usage]
    G --> H{Fill Threshold Reached?}
    H -->|No| P[Prepare Model Request]
    H -->|Yes| I[Batch Prune Eligible History]
    I --> J{Enough Headroom?}
    J -->|Yes| P
    J -->|No| K[Preserve Working Memory]
    K --> L[Select Safe Compaction Boundary]
    L --> M[Native or Structured Compaction]
    M --> N[Reconstruct Protected Context]
    N --> O[Validate and Commit]
    O --> P
    P --> Q[Call Model]
```

The overall strategy is:

**Prevent → Preserve → Prune → Compact → Reconstruct**

Prevent unnecessary information from entering context through deduplication and bounded tool results. Preserve original evidence and important task state through session and artifact storage. Prune obsolete information when context pressure increases. Perform compaction only when deterministic reduction is insufficient. Finally, reconstruct the authoritative information required for the agent to continue.

### 16.1 Component Responsibilities

| Component | Responsibility |
|---|---|
| Agent Core | Coordinates the execution and compaction lifecycle |
| Tool Executor | Executes tools and captures actual results |
| Context Engine | Owns admission, pruning, compaction and context selection policy |
| Session Storage | Persists canonical conversation and execution history |
| Artifact Storage | Preserves large original tool outputs |
| Working Memory | Maintains important task state across compactions |
| Provider Adapter | Handles native compaction and protocol compatibility |
| TUI | Displays context usage and compaction lifecycle events |

The context engine should remain independent of the TUI and should not duplicate provider-specific implementations.

## 17. Preliminary GoCode Design Decisions

These decisions summarize our architectural discussions throughout Chapter 5.

| Topic | Proposed Decision | Reason |
|---|---|---|
| Exact deduplication | Include | Prevent unnecessary context growth |
| Force reread | Include | Allow agent-controlled information retrieval |
| Context visibility tracking | Include | Prevent invalid references |
| Partial deduplication | Defer | Additional complexity |
| Semantic deduplication | Defer | Potentially lossy and expensive |
| File freshness validation | Include | Avoid outdated source information |
| Tool-result offloading | Include | Preserve information without occupying active context |
| Historical pruning | Batch eligible results | Reduce repeated cache invalidation |
| Compaction triggering | Model-aware thresholds | Predictable and straightforward |
| Semantic triggering | Defer | Difficult to determine safe task boundaries |
| Parallel tool execution | Prefer completed execution boundaries | Preserve protocol integrity |
| Native compaction | Prefer when compatible and evaluated | Potential provider optimization |
| Portable compaction | Structured anchored summarization | Cross-provider compatibility |
| Protected context | Preserve or reconstruct authoritative requirements | Prevent instruction loss |
| Working memory | Persist important task state externally | Reduce summary dependence |
| Compaction persistence | Validate before committing | Support safe recovery |
| Background compaction | Defer | Additional concurrency complexity |
| Evaluation | Measure successful continuation | Token reduction alone is insufficient |

These are preliminary design directions, not finalized ADRs. The precise storage formats, provider capability contracts and thresholds should be determined after inspecting GoCode's existing implementation and conducting evaluations.

## 18. Evaluating Context Reduction

A context engine should not be evaluated solely by its compression ratio.

Imagine two implementations:

| Metric | Engine A | Engine B |
|---|---:|---:|
| Original context | 100K | 100K |
| Compacted context | 40K | 25K |
| Task success rate | 95% | 70% |
| Repeated investigation | Low | High |
| Requirement retention | High | Moderate |

Engine B compresses more aggressively, but Engine A is more effective at preserving the information needed to finish the task.

Useful evaluation metrics include:

| Metric | Purpose |
|---|---|
| Compression ratio | Measure token reduction |
| Task success rate | Measure end-to-end effectiveness |
| Requirement retention | Detect lost user constraints |
| Decision retention | Detect architectural inconsistency |
| Post-compaction rereads | Detect lost working information |
| Repeated tool calls | Detect unnecessary repeated work |
| Compactions per task | Detect excessive compression |
| Iterations between compactions | Detect context thrashing |
| Protocol validation failures | Detect invalid context transformations |
| Cost per successful task | Measure practical efficiency |

The most important metric is whether the agent can continue and complete the task correctly after context reduction.

## 19. Chapter Summary

Context reduction is not simply about making a conversation smaller. It is about controlling information growth while preserving the agent's ability to reason and execute tasks successfully.

Deduplication prevents repeated information from unnecessarily entering the context. Offloading preserves large information outside the context window. Pruning removes information that is no longer relevant. Compaction compresses accumulated knowledge into a smaller representation.

These operations introduce different trade-offs involving prompt caching, information retention, retrieval overhead and implementation complexity.

A reliable harness should prefer deterministic and reversible reduction before lossy compression. It should protect authoritative requirements, preserve provider protocol integrity and maintain recoverable session history.

For long-running tasks, important decisions and progress should also exist independently from compaction summaries through structured working memory.

**The best context engine is not the one that forgets the most information. It is the one that forgets unnecessary information while remembering everything needed to complete the task.**

## 20. References and Further Reading

### Foundational Engineering Articles

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [OpenAI — Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Manus — Context Engineering for AI Agents: Lessons from Building Manus](https://www.manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Anthropic — Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

### Context Compression and Offloading

- [Factory — Compressing Context](https://factory.com/news/compressing-context)
- [Factory — Evaluating Context Compression](https://factory.com/news/evaluating-compression)
- [Cursor — Dynamic Context Discovery](https://cursor.com/blog/dynamic-context-discovery)
- [Anthropic — Context Editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)
- [OpenAI — Compaction API](https://developers.openai.com/api/docs/guides/compaction)

### Open-Source Harness Implementations

- [OpenAI Codex](https://github.com/openai/codex)
- [Codex — Local Compaction Implementation](https://github.com/openai/codex/blob/main/codex-rs/core/src/compact.rs)
- [Pi — Coding Agent](https://github.com/badlogic/pi-mono)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [OpenHands SDK](https://github.com/OpenHands/software-agent-sdk)

### Research Limitations

This chapter synthesizes public engineering articles, API documentation, indexed open-source implementations and our architectural discussions. The GoCode designs and pseudocode are conceptual proposals, not existing implementations.

Source-code paths and product behavior may change over time. A commit-pinned source audit and controlled evaluations should be performed before finalizing the implementation.

---

Previous Chapter: Chapter 4 — Context Retrieval & Selection

Next Chapter: Chapter 6 — Context Lifecycle & Memory