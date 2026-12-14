
# Chapter 1 — LLM Fundamentals & Context Engineering

> GoCode Context Engineering Study Series — Chapter 1/10

## 1. Introduction

Building a coding agent is not simply about connecting an LLM to a collection of tools. Two agents using exactly the same model can produce very different results depending on how their harnesses manage information.

Context Engineering is the process of selecting, organizing, preserving and delivering information to an LLM so that it can complete a task effectively.

The goal is not simply to reduce token consumption or maximize the context window. It is to provide the right information, in the right representation, at the right time, while minimizing unnecessary computation and information loss.

```mermaid
flowchart TD
    A[User Request] --> E[Agent Harness]
    B[Repository and Tools] --> E
    C[Session History] --> E
    D[Project Instructions] --> E
    E --> F[Context Engine]
    F --> G[Model Request]
    G --> H[LLM]
    H --> I[Response or Tool Call]
    I --> E
```

The harness manages information, the model reasons with that information, and the agent core coordinates the entire execution lifecycle.

## 2. What Is Context?

Context is the information available to an LLM during inference.

When a user asks GoCode to refactor a permission module, the model does not automatically know the repository structure, file contents, project architecture or previous implementation decisions. The harness must make relevant information available through instructions, conversation history and tool results.

A typical coding agent request contains:

| Component | Purpose |
|---|---|
| System instructions | Define agent behavior and rules |
| Project instructions | Provide repository-specific guidance, such as AGENTS.md |
| Tool definitions | Describe available tools and their parameters |
| Conversation history | Preserve previous interactions |
| Tool results | Provide information retrieved from the environment |
| User request | Describe the current objective |

The information available to the harness is not necessarily the information available to the model.

For example, GoCode may read a 100KB source file internally but return only 20 relevant lines. Only those returned lines and their associated request metadata consume model context.

```mermaid
flowchart LR
    A[100KB Source File] --> B[Read Tool]
    B --> C[20 Relevant Lines]
    C --> D[LLM Context]
```

This is called **just-in-time context retrieval**. Instead of loading an entire repository into the prompt, the agent retrieves information when needed.

The advantage is smaller, more relevant context. The trade-off is additional tool calls and the possibility that the model fails to discover important information.

The filesystem effectively acts as an external information store that the model can access through tools.

## 3. Tokenization and Context Windows

LLMs do not directly process words, characters or files. They process tokens, which are numerical representations of pieces of text.

For example, the sentence `Refactor the permission module.` might be split into:

```text
["Ref", "actor", " the", " permission", " module", "."]
```

These pieces are converted into token IDs, which are then represented as embedding vectors for the Transformer to process. Actual token boundaries depend on the model's tokenizer.

```mermaid
flowchart LR
    A[Text] --> B[Tokenizer]
    B --> C[Token IDs]
    C --> D[Embedding Vectors]
    D --> E[Transformer]
```

Bytes, characters and tokens are different measurements:

| Measurement | Meaning |
|---|---|
| Bytes | Storage size of encoded text |
| Characters | Human-readable textual symbols |
| Tokens | Units processed by the model |
| Context window | Supported token capacity |

In Go, `len(content)` measures bytes, not tokens. English, Chinese, source code and random identifiers can have very different byte-to-token ratios. Therefore, dividing bytes by four is only a rough estimation, not a universal rule.

Different models may also tokenize the same conversation differently. This is why GoCode needs model-aware token accounting instead of relying entirely on a generic byte limit.

### Context Budget

A model supporting a combined context window of 128K tokens does not necessarily accept 128K input tokens. We must reserve capacity for generated output, reasoning and applicable request overhead.

For example:

| Allocation | Tokens |
|---|---:|
| System and project instructions | 5K |
| Tool definitions | 4K |
| Conversation history | 30K |
| File reads | 50K |
| Tool results | 23K |
| Total input | 112K |
| Output reserve | 16K |
| Total context window | 128K |

The exact accounting rules depend on the selected model and provider.

We must also distinguish context capacity from context quality. A model that supports one million tokens does not necessarily reason effectively over all one million tokens.

## 4. Attention: How Models Understand Context

Attention allows a model to understand relationships between tokens.

Consider the following Go code:

```go
type PermissionManager struct {
    rules []Rule
}

func (p *PermissionManager) Approve() bool {
    // Implementation
}
```

To understand `Approve`, the model needs to relate it to `PermissionManager`, the receiver and surrounding code. Attention helps the model combine information from different token positions.

There are three important concepts:

| Component | Simple Meaning |
|---|---|
| Query (Q) | What information is this token looking for? |
| Key (K) | What information might another token provide? |
| Value (V) | What information does that token contribute? |

```mermaid
flowchart TD
    A[Current Token] --> B[Query]
    C[Context Tokens] --> D[Keys]
    C --> E[Values]
    B --> F[Compare Query and Keys]
    D --> F
    F --> G[Attention Weights]
    G --> H[Weighted Combination]
    E --> H
    H --> I[Context-aware Representation]
```

The model compares queries against keys to determine attention weights, then uses those weights to combine values. This happens across multiple attention heads and Transformer layers.

These descriptions are simplified analogies for numerical operations.

### Why Long Context Is Expensive

In conventional full self-attention, prompt-processing attention work grows approximately with the square of sequence length, or O(n²).

| Context Length | Relative Attention Work |
|---|---:|
| 1K | 1x |
| 2K | 4x |
| 4K | 16x |
| 8K | 64x |
| 16K | 256x |

These numbers illustrate theoretical attention computation, not actual inference latency. Modern models use optimized kernels, sparse attention and other techniques that change practical performance.

The important takeaway is that unnecessary context creates unnecessary computational work.

## 5. LLM Inference: Prefill and Decoding

LLM inference generally consists of two major stages: prefill and decoding.

**Prefill** is the initial processing of the input prompt. The model processes the input tokens, computes contextual representations, constructs the KV cache and produces the probability distribution used to generate the first output token.

**Decoding** is the process of generating subsequent tokens using the previously available context.

For example:

```text
Prompt: What is the capital of Malaysia?

Step 1: Prompt                  -> Kuala
Step 2: Prompt + Kuala          -> Lumpur
Step 3: Prompt + Kuala Lumpur   -> .
```

The token boundaries above are illustrative.

```mermaid
flowchart TD
    A[Input Prompt] --> B[Tokenization]
    B --> C[Prefill]
    C --> D[Build KV Cache]
    D --> E[Generate First Token]
    E --> F[Decoding]
    F --> G[Update KV Cache]
    G --> H{Generation Finished?}
    H -->|No| F
    H -->|Yes| I[Final Response]
```

| Characteristic | Prefill | Decoding |
|---|---|---|
| Purpose | Process input | Generate output |
| Parallelism | Generally higher | Conventionally sequential |
| Typical bottleneck | Computation | Memory bandwidth |
| Performance metric | Time to first token | Time per output token |

TTFT (Time to First Token) measures how long the user waits before generation begins. TPOT (Time Per Output Token) measures the average time required to generate subsequent tokens.

Both influence the perceived responsiveness of GoCode's streaming TUI.

## 6. KV Cache

Without caching, the model would repeatedly calculate keys and values for previously processed tokens during generation.

Consider a simplified sequence:

```text
Without KV Cache:

Step 1: Compute A B C
Step 2: Compute A B C D
Step 3: Compute A B C D E

With KV Cache:

Step 1: Compute A B C
Step 2: Reuse A B C, compute D
Step 3: Reuse A B C D, compute E
```

In a causal Transformer, earlier tokens cannot attend to future tokens. Therefore, their previously computed keys and values can be reused when new tokens are generated.

The inference engine stores these keys and values across attention layers. This is the KV cache.

```mermaid
flowchart TD
    A[Initial Prompt] --> B[Compute Keys and Values]
    B --> C[KV Cache]
    D[New Token] --> E[Compute New Q, K and V]
    E --> F[Attention]
    C --> F
    E --> G[Append New K and V]
    G --> C
    F --> H[Predict Next Token]
    H --> D
```

KV caching eliminates redundant key and value computation, but it does not eliminate all computation. New tokens still need to attend to cached information and pass through the model's layers.

The cache also consumes memory, and its size generally increases with context length.

For GoCode, the actual KV cache belongs to the inference engine or model provider. Our responsibility is to construct requests that make efficient use of the provider's caching capabilities.

## 7. Prompt Caching

Prompt caching extends the idea of reusing previously computed information across multiple model requests.

This is especially useful for coding agents because every agent iteration often includes most of the previous conversation.

```text
Request 1:
[System] [Tools] [User]

Request 2:
[System] [Tools] [User] [Read Call] [Read Result]

Request 3:
[System] [Tools] [User] [Read Call] [Read Result]
                       [Edit Call] [Edit Result]
```

Each request shares a large prefix with the previous request. If that prefix remains eligible for caching, the provider can potentially reuse its computation.

| Feature | KV Cache | Prompt Caching |
|---|---|---|
| Scope | During inference | Across requests |
| Purpose | Avoid repeated generation computation | Reuse processed prompt prefixes |
| Owner | Inference engine | Provider infrastructure |
| Harness responsibility | Usually indirect | Construct cache-friendly requests |

### Cached Tokens Still Consume Context

Suppose a model receives:

```text
Total input:      100K tokens
Cached input:      90K tokens
Uncached input:    10K tokens
```

The model still consumes 100K tokens of context, not 10K.

Caching reduces redundant computation and typically reduces input charges and prefill latency. It does not reduce context occupancy or inherently solve context rot.

**Caching optimizes computation. Compaction optimizes context size.**

### Prefix Matching

Many providers use exact matching prefixes to determine eligible cached computation.

```text
Original: A B C D E F G H
Modified: A B X D E F G H
          └─┘ └─────────┘
          Cache   Fresh
          reuse   processing
```

Although D through H remain identical, their preceding context has changed. Under ordinary prefix caching, computation after the modified position may no longer be reusable.

Actual cache hits depend on provider rules, cache lifetime and availability.

## 8. Cache-Friendly Request Construction

Small implementation details in the harness can significantly affect cache efficiency.

For example, injecting a timestamp at the beginning of every system prompt introduces unnecessary changes:

```text
Request 1:
Current time: 14:00:01
[System Instructions]
[Tools]
[50K History]

Request 2:
Current time: 14:00:02
[System Instructions]
[Tools]
[50K History]
```

Changing one early value may invalidate most of the reusable prefix.

A better approach is to keep stable information first and introduce dynamic information only when necessary.

```mermaid
flowchart TD
    A[Stable System Instructions]
    A --> B[Stable Tool Definitions]
    B --> C[Project Instructions]
    C --> D[Existing Conversation]
    D --> E[New Messages and Dynamic Information]
    E --> F[Model Request]
```

This ordering is conceptual and must respect the provider's message format and instruction hierarchy.

OpenAI's Codex engineering article describes how inconsistent MCP tool enumeration previously caused unnecessary cache misses. Even though the tools remained identical, their order affected the prompt prefix.

For GoCode, request construction should therefore be deterministic wherever possible:

- Keep instruction and tool ordering stable.
- Avoid unnecessary timestamps and identifiers.
- Append new information instead of continuously rewriting history.
- Modify historical context only when the benefit justifies the cost.

Given the same relevant session state and model configuration, GoCode should construct an equivalent ordered request.

## 9. Append-Only Context vs. Compaction

Append-only context preserves existing history and adds new information at the end. This is a simple and cache-friendly strategy, but context continuously grows.

Compaction replaces some existing information with a smaller representation, usually through summarization or another compression mechanism.

```mermaid
flowchart LR
    A[20K Context] --> B[50K Context]
    B --> C[80K Context]
    C --> D[100K Context]
    D --> E[Compaction]
    E --> F[50K Context]
    F --> B2[Continue Appending]
```

| Property | Append Only | Compaction |
|---|---|---|
| Context size | Continuously increases | Reduced |
| Prefix stability | High | May be disrupted |
| Information preservation | High | Depends on compression quality |
| Context noise | May increase | Can decrease |
| Immediate overhead | Low | Additional processing |
| Long-running tasks | Eventually limited | Better supported |

Compaction may invalidate part of the cached prefix and lose useful information. However, subsequent requests can build a new reusable prefix based on the compacted context.

The reduction in cache-hit ratio is therefore not necessarily permanent.

### Immediate Cost vs. Long-Term Cost

Consider two hypothetical requests:

| Metric | Strategy A | Strategy B |
|---|---:|---:|
| Context size | 100K | 40K |
| Cached tokens | 90K | 10K |
| Uncached tokens | 10K | 30K |
| Cache-hit ratio | 90% | 25% |

Assume an uncached input price of $2 per million tokens and a cached price of $0.20 per million tokens.

```text
Strategy A:
90K cached + 10K uncached = $0.038

Strategy B:
10K cached + 30K uncached = $0.062
```

Strategy A is cheaper immediately. However, assuming both strategies append 1K tokens per iteration:

| Iteration | Strategy A | Strategy B |
|---|---:|---:|
| Current | 100K | 40K |
| +5 | 105K | 45K |
| +10 | 110K | 50K |
| +20 | 120K | 60K |

With a 112K input budget, Strategy A eventually requires compaction. Strategy B has more headroom and can gradually build a new cached prefix.

Over a long-running task, Strategy B may become cheaper despite its initial cache invalidation.

A proper comparison must also include compaction cost, output charges, actual cache availability and task success.

The objective is not to maximize cache-hit ratio per request. It is to minimize the cost of successfully completing a task.

## 10. Hybrid Context Management

Instead of choosing between append-only context and compaction, GoCode should combine multiple techniques.

The basic strategy is:

```text
Prevent -> Preserve -> Prune -> Compact
```

Prevent unnecessary context growth, preserve the existing prefix during normal execution, remove obsolete information in batches, and compact when significant context pressure exists.

```mermaid
flowchart TD
    A[New Information] --> B[Deduplicate or Offload]
    B --> C[Append to Context]
    C --> D[Estimate Token Usage]
    D --> E{Context Pressure?}
    E -->|No| J[Validate Request]
    E -->|Yes| F[Batch Prune]
    F --> G{Enough Headroom?}
    G -->|Yes| J
    G -->|No| H[Compact History]
    H --> J
    J --> K[Call Model]
```

This approach prefers cheaper and less destructive operations before resorting to lossy compression.

### Context Reduction Techniques

| Technique | What It Does | Cache Impact |
|---|---|---|
| Deduplication | Avoid repeated information | Minimal when applied to new results |
| Offloading | Store large results externally | Minimal before appending |
| Pruning | Remove unnecessary existing information | May invalidate part of the prefix |
| Compaction | Compress existing history | May invalidate a substantial prefix |

Each technique solves a different problem.

## 11. Deduplication and Context Freshness

Deduplication avoids unnecessary copies of the same information.

Suppose the agent reads an unchanged source file five times and each read returns 5K tokens. Without deduplication, those results consume 25K tokens even though they contain identical information.

Instead, the first result can contain the full file and subsequent reads can return a compact reference.

```text
Tool result #12:
agent.go
[Full file content]

Tool result #18:
agent.go is unchanged.
Refer to tool result #12.
```

This reduces new context growth without rewriting the existing prefix.

### The Context Visibility Problem

A reference is only useful when the referenced information remains accessible.

If compaction removes tool result #12 from active context, the model cannot automatically recover its content from JSONL session storage.

```mermaid
flowchart TD
    A[Read File] --> B{Previously Read?}
    B -->|No| F[Return Full Content]
    B -->|Yes| C{Content Unchanged?}
    C -->|No| F
    C -->|Yes| D{Previous Content Accessible?}
    D -->|No| F
    D -->|Yes| E[Return Compact Reference]
```

Alternatively, the harness can provide an explicit retrieval tool:

```text
Artifact: session://tool-results/12
File: agent.go
Content hash: abc123
Lines: 1-250

Use read_artifact to retrieve the content.
```

A reliable deduplication mechanism must consider file identity, content hash, requested range and active context visibility. Comparing filenames alone is insufficient.

The model should also be able to request a full reread even when the previous result remains visible, because information buried in a long context may be difficult to retrieve.

### Incoming vs. Historical Deduplication

Incoming deduplication prevents duplicates before they enter active context. Historical deduplication removes duplicates that already exist.

The first preserves existing cache prefixes. The second reduces existing context size but may invalidate cached computation.

For GoCode, incoming deduplication should be the preferred initial approach. Historical deduplication can occur during batch pruning.

### Context Freshness

Freshness is different from deduplication. Deduplication asks whether information is identical. Freshness asks whether information still represents the current environment.

Consider:

```text
Result #12: permission.go — Version A
Result #13: File successfully modified
Result #14: permission.go — Version B
```

Version B is now authoritative, but immediately replacing version A could invalidate the cached prefix and remove useful historical information.

A hybrid solution is to append version B with explicit metadata:

```text
permission.go — Version B
Supersedes result #12 for the same file range.

[Latest content]
```

The harness can remove obsolete versions during later pruning or compaction if they are no longer needed.

```mermaid
flowchart LR
    A[Read Version A] --> B[Modify File]
    B --> C[Read Version B]
    C --> D[Identify A as Superseded]
    D --> E[Preserve Existing Prefix]
    E --> F[Prune Later]
```

Freshness metadata does not guarantee that the model will ignore old information. We must evaluate whether retaining obsolete versions causes incorrect decisions.

Latest state and historical state serve different purposes. The latest version describes the current environment, while historical versions explain how it changed.

## 12. Tool Result Offloading and Admission Control

Not every tool result needs to enter active context in full.

Imagine GoCode executes `go test ./... -v` and receives 40K tokens of output. Most of the output contains successful tests, while only two tests failed.

Instead of sending all 40K tokens, the harness can preserve the full result externally and return a smaller representation:

```text
Command: go test ./... -v
Exit code: 1

Failed tests:
- TestPermissionApproval
- TestSessionCancellation

[Relevant failure details]

Full output: artifacts/test-run-42.log
```

```mermaid
flowchart TD
    A[Tool Execution] --> B[Complete Tool Result]
    B --> C[Artifact Storage]
    B --> D[Relevant Preview]
    D --> E[Active Model Context]
    E --> F{More Details Needed?}
    F -->|Yes| G[Read Artifact]
    C --> G
    G --> E
    F -->|No| H[Continue Task]
```

Offloading reduces context growth while preserving original information. Its trade-offs are additional retrieval calls, artifact lifecycle management and the possibility that the preview omits important details.

### Context Admission Control

Admission control decides whether newly available information should enter active context and in what representation.

Suppose GoCode has the following budget:

```text
Model context window:  128K
Output reserve:         16K
Maximum input budget:  112K
Compaction fill line:  100K
Compaction drain line:  50K
Current context:        95K
New tool result:        40K
```

Appending the full result would produce 135K input tokens, exceeding the maximum input budget by 23K.

There are two possible solutions:

| | Compact History | Offload Tool Result |
|---|---:|---:|
| Existing context | 50K after compaction | 95K unchanged |
| Admitted result | 40K | 3K preview |
| Final context | 90K | 98K |
| Existing prefix | Partially invalidated | Preserved |
| Original output | Available in context | Retrievable externally |

Offloading is attractive because it avoids compaction and preserves the existing prefix. However, if the complete result is necessary for reasoning, compaction may be more appropriate.

Importantly, GoCode should never automatically re-execute a completed tool simply because its result exceeds the context budget. Commands involving deployments, migrations or file modifications may have side effects.

The tool should execute once, its result should be captured, and the context engine should decide how to represent that result.

```mermaid
flowchart TD
    A[Tool Executor] --> B[Capture and Persist Result]
    B --> C[Context Admission Control]
    C --> D[Deduplication and Offloading]
    D --> E[Context Engine]
    E --> F[Budget Validation]
    F --> G[Provider Request]
```

This keeps tool execution independent from context management.

## 13. Threshold-Based Compaction and Hysteresis

Compacting on every iteration creates unnecessary processing, latency, cache invalidation and possible information loss.

Waiting until the hard context limit is also dangerous because a single large tool result may cause the next request to exceed the available budget.

A better approach is to use two thresholds, inspired by Factory's context compression design:

| Threshold | Purpose |
|---|---|
| Fill line | Context size at which compaction should begin |
| Drain line | Target context size after compaction |

For an illustrative 128K model:

```text
Maximum input: 112K
Fill line:     100K
Drain line:     50K
```

Without sufficient distance between the thresholds:

```text
100K -> Compact to 95K -> 100K -> Compact to 95K
```

This causes frequent compaction and repeated cache invalidation.

With a larger gap:

```text
100K -> Compact to 50K -> 55K -> 60K -> ... -> 100K
```

The agent gains enough headroom for multiple append-only iterations.

```mermaid
flowchart LR
    A[50K Context] --> B[75K Context]
    B --> C[100K Fill Line]
    C --> D[Prune or Compact]
    D --> E[50K Drain Line]
    E --> B
```

This technique is similar to hysteresis in traditional systems engineering.

A higher drain target preserves more information but may require more frequent compaction. A lower drain target creates more headroom but requires more aggressive compression.

There is no universally optimal threshold. It depends on model capacity, typical tool output size, task complexity, cache pricing and compression quality.

For GoCode, 100K and 50K are illustrative starting points for a 128K model, not universal defaults. The actual thresholds should be configurable or derived from the selected model.

The engine must also handle situations where the desired drain target cannot safely be achieved.

## 14. Semantic-Based Compaction

Semantic compaction considers the meaning and progress of a task rather than only the number of tokens.

There are two separate concepts: semantic triggering and semantic compression.

**Semantic triggering** determines when to compact based on meaningful task boundaries, such as completing an investigation before beginning implementation.

**Semantic compression** determines which information to preserve based on its meaning and relevance.

```mermaid
flowchart LR
    A[Explore] --> B[Investigate]
    B --> C[Root Cause Found]
    C --> D[Possible Semantic Boundary]
    D --> E[Implement]
    E --> F[Verify]
```

For example, after accumulating 40K tokens of investigation, a compactor might produce:

```markdown
## Objective
Refactor permission approval without changing public behavior.

## Constraints
- Do not introduce external dependencies.
- Preserve cancellation behavior.
- Maintain a single permission policy.

## Findings
Permission checks are duplicated across two execution paths.

## Relevant Files
- internal/permission/gate.go
- internal/agent/loop.go

## Rejected Approaches
Moving permission checks into individual tools.

## Progress
Investigation completed. Implementation pending.

## Next Steps
Consolidate checks and update regression tests.
```

This preserves important findings, decisions and progress without retaining every intermediate search result.

The problem is that the harness cannot perfectly predict which investigation details will become important later. Premature compaction may force the model to repeat its investigation or make incorrect implementation decisions.

Threshold-based triggering and semantic compression are not opposites. They can be combined:

```text
Token-based triggering + Meaning-aware compression
```

Our preliminary GoCode decision is to avoid proactive compaction during normal investigation. Preserve useful history until meaningful context pressure exists, then use structured semantic compression.

Proactive semantic triggering can be evaluated later if it demonstrates measurable benefits.

## 15. Context Rot and Context Quality

A larger context window does not necessarily produce better reasoning.

Context rot describes the degradation in model performance that can occur when context becomes longer, noisier or more difficult to utilize.

Consider two agents using the same model:

| Metric | Agent A | Agent B |
|---|---:|---:|
| Total context | 100K | 25K |
| Relevant information | 20K | 20K |
| Irrelevant information | 80K | 5K |
| Illustrative signal density | 20% | 80% |

Both agents have the same amount of relevant information. Agent B may perform better because it has less irrelevant information competing for attention.

Signal density is a useful conceptual measurement, not a direct predictor of model accuracy.

Research such as Lost in the Middle has also demonstrated that some models struggle to retrieve relevant information positioned in the middle of long contexts.

Information being present does not guarantee that the model will use it effectively.

### Common Context Problems

| Problem | Example |
|---|---|
| Noise | Irrelevant search results |
| Redundancy | Repeated file reads |
| Staleness | Old source code after modification |
| Conflict | Contradictory instructions |
| Loss | Important requirements removed during compaction |

Compaction alone cannot solve all these problems. In fact, poorly designed compaction can create context loss.

A context engine must balance four dimensions:

```mermaid
flowchart TD
    A[Context Quality]
    A --> B[Relevance]
    A --> C[Freshness]
    A --> D[Integrity]
    A --> E[Efficiency]
    B --> F[Useful for Current Task]
    C --> G[Reflects Current State]
    D --> H[Preserves Facts and Constraints]
    E --> I[Avoids Unnecessary Tokens]
```

Efficiency should not come at the expense of correctness. A 5K context that has forgotten the user's requirements is worse than a 100K context that successfully completes the task.

## 16. Preserving Critical Requirements

Consider a user requirement:

> Do not introduce external dependencies.

After 80 agent iterations, compaction accidentally omits this requirement. The model then installs a new dependency.

This is primarily a context integrity failure. The model cannot reliably follow information that the harness has removed without a way to recover it.

GoCode should distinguish between different categories of information.

| Category | Examples | Management Strategy |
|---|---|---|
| Protected context | System rules, project instructions, active user constraints | Preserve authoritative information |
| Working context | Plans, decisions, findings and progress | Structured compression |
| Transient context | Old logs, duplicate results and obsolete exploration | Prune or offload |

```mermaid
flowchart TD
    A[Available Context]
    A --> B[Protected Context]
    A --> C[Working Context]
    A --> D[Transient Context]
    B --> E[Preserve]
    C --> F[Compress Carefully]
    D --> G[Prune or Offload]
```

Critical requirements should not depend entirely on lossy summaries. They should have explicit preservation mechanisms.

However, requirements can change. If the user later authorizes an external dependency, the context engine must recognize that the earlier restriction has been superseded.

For requirements that can be checked deterministically, the harness can also use runtime validation, permissions or future hooks. For example, a dependency restriction can be checked by inspecting changes to dependency manifests.

This provides stronger enforcement than relying exclusively on the model remembering instructions.

## 17. Canonical History vs. Active Context

One of the most important architectural decisions is separating the complete session record from the information currently supplied to the model.

If stored conversation history is directly treated as the model request, compaction may require modifying or deleting original information. This makes debugging, evaluation and recovery more difficult.

Instead, the harness should preserve canonical session history and derive an active context projection from it.

```mermaid
flowchart TD
    A[User Messages] --> D[Canonical Session History]
    B[Assistant Responses] --> D
    C[Tool Calls and Results] --> D
    D --> E[Context Engine]
    F[Model Configuration] --> E
    G[Context Budget] --> E
    H[Compaction Checkpoints] --> E
    E --> I[Active Context Projection]
    I --> J[Provider Adapter]
    J --> K[Model Request]
```

| Canonical History | Active Context |
|---|---|
| Records what happened | Represents what the model currently needs |
| Preserves original events | Contains selected information |
| Includes original tool results or artifacts | May contain summaries and references |
| Supports recovery and debugging | Optimized for inference |
| Should remain recoverable | Can be transformed |

The canonical history is the source of truth for session events. The current filesystem remains authoritative for current file contents. Active context is a derived representation rather than another independently maintained source of truth.

GoCode's existing JSONL session architecture provides a useful foundation for this approach.

Compaction should change the information presented to the model without irreversibly destroying original session history.

## 18. Context Engine Responsibility Boundaries

GoCode supports multiple providers, so we need to determine where context management belongs.

There are three possible architectures:

| Approach | Advantage | Problem |
|---|---|---|
| Everything inside agent core | Simple initial integration | Core becomes bloated and provider-dependent |
| Context management inside each provider | Provider-specific isolation | Duplicated policies and inconsistent behavior |
| Dedicated context engine with provider capabilities | Shared policy and isolated mechanisms | Requires clear abstraction boundaries |

The third approach is our preferred direction.

```mermaid
flowchart TD
    A[Agent Core] --> B[Context Engine]
    B --> C[Budget Policy]
    B --> D[Deduplication Policy]
    B --> E[Compaction Policy]
    B --> F[Token Accounting Interface]
    F --> G[OpenAI Capability]
    F --> H[DeepSeek Capability]
    F --> I[Other Provider Capability]
    B --> J[Prepared Context]
    J --> K[Provider Adapter]
```

The context engine owns shared management policies. Model-specific capabilities supply information such as token estimates and context limits.

A conceptual Go interface:

```go
type TokenCounter interface {
    Count(
        ctx context.Context,
        request ModelRequest,
    ) (TokenUsageEstimate, error)
}
```

This is an illustrative interface rather than a finalized contract. Some providers may support exact token counting, while others require estimation and safety margins.

| Responsibility | Proposed Owner |
|---|---|
| Agent execution lifecycle | Agent core |
| Context preparation timing | Agent core |
| Context budgeting and reduction | Context engine |
| Token accounting | Model-specific capability |
| Context capacity | Model configuration |
| Request serialization | Provider adapter |
| Tool execution | Tool executor |
| Canonical history | Session storage |
| Actual KV cache | Inference provider |

This separates policy from mechanism and improves locality of change. Adding a provider should not require rewriting shared context-management algorithms.

### SSOT Does Not Mean Singleton

Having one canonical context-management implementation does not require one globally shared mutable instance.

If GoCode eventually supports subagents, every agent must be able to maintain its own independent state and context budget.

```mermaid
flowchart TD
    A[Main Agent] --> D[Main Context State]
    B[Subagent A] --> E[Context State A]
    C[Subagent B] --> F[Context State B]
    D --> G[Shared Context Management Implementation]
    E --> G
    F --> G
```

We can share algorithms and validation logic while isolating mutable session state.

A global Singleton could introduce concurrency problems, cross-session leakage, incorrect budget sharing and hidden dependencies.

Prefer explicit ownership and dependency injection.

## 19. Complete Proposed GoCode Context Lifecycle

The following diagram combines the major concepts from this chapter into a proposed execution lifecycle.

```mermaid
flowchart TD
    A[User Request] --> B[Agent Core]
    B --> C[Load Canonical Session State]
    C --> D[Construct Active Context]
    D --> E[Estimate Token Usage]
    E --> F{Fill Threshold Reached?}
    F -->|No| K[Validate Request]
    F -->|Yes| G[Batch Prune]
    G --> H{Drain Target Achieved?}
    H -->|Yes| K
    H -->|No| I[Compact Eligible History]
    I --> J[Persist Compaction Checkpoint]
    J --> K
    K --> L{Valid Budget and Protocol?}
    L -->|No| M[Controlled Recovery or Failure]
    L -->|Yes| N[Call Model Provider]
    N --> O[Persist Model Response]
    O --> P{Tool Calls?}
    P -->|No| Q[Return Response]
    P -->|Yes| R[Permission Check]
    R --> S[Execute Tool Once]
    S --> T[Capture and Persist Result]
    T --> U[Deduplicate or Offload]
    U --> V[Append to Active Context]
    V --> E
```

Every model request undergoes context preparation and budget validation, but expensive compaction only happens conditionally.

The context engine should maintain several important invariants:

- Original session information remains recoverable.
- Every model request respects the applicable context budget.
- Authoritative requirements survive compaction.
- Tool calls and results remain protocol-compatible.
- References remain accessible or explicitly retrievable.
- Tool execution is not automatically repeated for context recovery.
- Model-specific token accounting is respected.
- Context transformations have explicit failure behavior.

These invariants should eventually be enforced through automated tests.

## 20. Evaluating a Context Engine

A smaller context does not automatically mean a better context engine.

Consider two harnesses using the same model:

| Metric | Harness A | Harness B |
|---|---:|---:|
| Average context | 90K | 35K |
| Cache-hit ratio | 95% | 75% |
| Task success rate | 90% | 75% |
| Average cost | $0.80 | $0.35 |

Harness B is cheaper but produces more failures.

Over 100 tasks:

| Metric | Harness A | Harness B |
|---|---:|---:|
| Model expenditure | $80 | $35 |
| Successful tasks | 90 | 75 |
| Failed tasks | 10 | 25 |
| Cost per successful task | $0.89 | $0.47 |

Harness B is more economical per successful task. However, if every failed task requires $10 worth of human intervention, the result changes:

```text
Harness A: $80 + (10 x $10) = $180
Harness B: $35 + (25 x $10) = $285
```

Harness A now has a lower overall cost. The break-even intervention cost in this example is $3 per failed task.

This demonstrates why task success, reliability and human intervention must be considered alongside token efficiency.

### GoCode Evaluation Metrics

| Category | Metrics |
|---|---|
| Correctness | Task success and regression rate |
| Quality | Requirement adherence and fact retention |
| Efficiency | Average and peak context size |
| Caching | Cached and uncached input tokens |
| Cost | Cost per attempted and successful task |
| Performance | TTFT and total execution time |
| Compaction | Frequency, latency and reduction ratio |
| Recovery | Repeated investigations and tool calls |
| Reliability | Context overflow and protocol failures |

```mermaid
flowchart TD
    A[Same Evaluation Dataset] --> B[Baseline Harness]
    A --> C[Improved Context Engine]
    D[Same Model and Configuration] --> B
    D --> C
    B --> E[Baseline Results]
    C --> F[Experimental Results]
    E --> G[Compare Success, Cost and Latency]
    F --> G
```

Experiments should control model version, tool definitions, execution environment, task dataset and evaluation criteria. Repeat tests where practical because model output can be nondeterministic.

GoCode's existing evaluation framework provides a foundation for measuring whether each context-management improvement actually benefits the harness.

## 21. Lessons from Existing Harnesses

Different products solve different parts of the context engineering problem particularly well.

| Product | Approach Worth Studying | Key Lesson |
|---|---|---|
| Codex | Stable prefixes, deterministic request construction, native compaction | Small request-construction decisions affect cache efficiency |
| Claude Code | Context lifecycle, dynamic retrieval, compaction and subagents | Context engineering is more than summarization |
| Factory | Fill and drain thresholds, structured incremental summaries | Compression frequency and information retention must be balanced |
| Manus | Append-only context and filesystem-based information storage | Information can remain outside active context |
| Pi | Minimal harness, session projection and compaction boundaries | A useful context engine does not require unnecessary complexity |
| Aider | Repository maps and symbol relationships | Codebase information can be represented compactly |
| Cursor | Semantic retrieval and context selection | Retrieval quality matters more than information volume |

These lessons are based on public engineering articles and documentation, not a complete audit of every product's implementation.

In particular, Claude Code's complete internal compaction policy is not publicly documented. Anthropic platform capabilities should not automatically be treated as confirmed Claude Code implementation details.

## 22. Preliminary GoCode Design Decisions

Based on this chapter, we have established the following design directions.

| Decision | Reason |
|---|---|
| Centralize context management policy | Avoid duplicated implementation |
| Use model-aware token accounting | Respect provider differences |
| Prefer append-only context | Preserve reusable prefixes |
| Construct requests deterministically | Improve cache efficiency |
| Optimize incoming tool results | Prevent unnecessary context growth |
| Use context-aware deduplication | Avoid inaccessible references |
| Track information freshness | Prevent reasoning from outdated code |
| Offload large tool outputs | Reduce pressure without rewriting history |
| Prune historical information in batches | Avoid frequent cache invalidation |
| Use fill and drain thresholds | Prevent repeated compaction |
| Preserve investigation history when possible | Avoid unnecessary rediscovery |
| Protect authoritative constraints | Maintain task correctness |
| Separate canonical history from active context | Maintain recoverability |
| Preserve tool-call relationships | Maintain protocol validity |
| Keep session state isolated | Support future concurrent agents |
| Evaluate successful task completion | Avoid misleading efficiency metrics |

The initial context engine should focus on predictable behavior, straightforward policies and reliable context integrity.

Advanced features such as semantic triggering, adaptive budgets, repository indexing and long-term memory should be introduced only after evaluation demonstrates their value.

These decisions are preliminary design directions, not finalized ADRs.

## 23. Chapter Summary

```mermaid
flowchart TD
    subgraph Environment
        A[Repository and Tools]
        B[Session History]
        C[Project Instructions]
    end

    subgraph GoCode Harness
        D[Context Retrieval]
        E[Admission Control]
        F[Context Management]
        G[Active Context Projection]
        H[Cache-friendly Request Construction]
    end

    subgraph Inference Provider
        I[Tokenization]
        J[Prefill]
        K[KV Cache]
        L[Attention and Decoding]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M[Response or Tool Call]
    M --> N[Agent Core]
    N --> A
    N --> B
```

The environment contains available information. The harness selects, organizes and manages that information. The provider performs inference, and the agent core coordinates execution.

### Quick Reference

| Concept | Simple Explanation |
|---|---|
| Tokenization | Convert text into model-processable tokens |
| Context window | Supported token capacity |
| Attention | Combine information from token positions |
| Prefill | Initial processing of input tokens |
| Decoding | Generate subsequent output tokens |
| KV cache | Reuse previously computed keys and values |
| Prompt caching | Reuse eligible computation across requests |
| Append-only context | Add information without rewriting history |
| Deduplication | Avoid unnecessary copies of information |
| Offloading | Store information externally for later retrieval |
| Pruning | Remove eligible unnecessary information |
| Compaction | Compress existing context |
| Semantic triggering | Compact at meaningful task boundaries |
| Semantic compression | Preserve meaning while reducing size |
| Hysteresis | Use separate fill and drain thresholds |
| Admission control | Decide what enters active context |
| Context rot | Reduced effectiveness from long or noisy context |
| Context integrity | Preserve necessary facts and constraints |
| Context projection | Derive active context from canonical history |

The most important lessons are:

1. Cached tokens still occupy the context window.
2. Changing early context can invalidate later cached computation.
3. Compaction reduces context size but may introduce information loss.
4. Preventing unnecessary context growth is often better than fixing it later.
5. References are only useful when the referenced information is accessible.
6. Authoritative requirements must survive compaction.
7. A larger context window does not eliminate context engineering.
8. Context quality and successful task completion matter more than token count alone.

Context engineering is not about maximizing context size, minimizing tokens or maximizing cache hits independently.

It is about supplying the right information, in the right representation, at the right time, while balancing correctness, relevance, freshness, efficiency and cost.

## 24. References

### Engineering Articles

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [OpenAI — Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Manus — Context Engineering for AI Agents](https://www.manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Factory — Compressing Context](https://factory.com/news/compressing-context)
- [Factory — Evaluating Context Compression](https://factory.com/news/evaluating-compression)
- [Anthropic — Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

### LLM Fundamentals and Caching

- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Hugging Face — KV Cache Explanation](https://huggingface.co/docs/transformers/cache_explanation)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [OpenAI — Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [DeepSeek — Context Caching](https://api-docs.deepseek.com/guides/kv_cache/)
- [Anthropic — Context Editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)

### Context Quality Research

- [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/)
- [Chroma — Context Rot](https://www.trychroma.com/research/context-rot)

### Open-Source Implementations

- [OpenAI Codex](https://github.com/openai/codex)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Aider Repository Map](https://aider.chat/docs/repomap.html)

---

**Next Chapter: Context Anatomy**

Study the actual composition of model requests, instruction hierarchy, tool schemas, tool-call relationships, reasoning items, provider-specific message formats and how they should map into GoCode's canonical context representation.
