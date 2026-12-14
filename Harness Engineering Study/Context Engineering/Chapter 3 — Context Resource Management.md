## 1. Introduction

Context is a limited computational resource. A coding harness needs to manage how much information enters the model's context window, how long that information remains available, and when it needs to be reduced.

The objective is not simply to minimize token consumption. It is to maximize successful task completion while maintaining reasonable cost, latency and context quality.

This chapter focuses on:
- Token accounting and estimation.
- Context budgeting and operational limits.
- Admission control for tool results.
- Compaction budgeting and recovery.
- Context thrashing and observability.
- Dedicated compaction models.
- Deterministic versus agentic context management.

## 2. Context Window and Context Budget

A model's context window represents its supported token capacity. For models that share context capacity between input and output, we cannot allocate the entire window to input because the model also needs space to generate reasoning, tool calls and responses.

Consider a model with a 128K context window.

| Term | Description | Example |
|---|---|---:|
| Context Window | Total supported token capacity | 128K |
| Maximum Output | Maximum generation supported by the model | 32K |
| Output Reserve | Generation allowance configured by the harness | 16K |
| Hard Input Limit | Maximum usable input capacity | 112K |
| Fill Line | Threshold that triggers context reduction | 100K |
| Drain Line | Target context size after reduction | 50K |

The basic formula for a shared context window is:

```text
Hard Input Limit = Context Window - Output Reserve
                 = 128K - 16K
                 = 112K
```

If a provider imposes a separate maximum input limit, the harness must also respect that limit.

Model capability and harness configuration are different. A model supporting 32K output does not necessarily require a 32K reserve if the harness configures its generation allowance to 16K.

### 2.1 Reasoning Token Consumption

For reasoning models, the generation allowance may include both reasoning tokens and visible output tokens.

| Generated Content | Tokens |
|---|---:|
| Reasoning | 8K |
| Visible response and tool calls | 2K |
| Total generation | 10K |

Although the user only sees 2K tokens, the model may have generated 10K tokens.

If reasoning exhausts the configured generation allowance, the model may terminate before producing a complete response or valid tool call. The harness must detect incomplete responses and must not execute partially generated tool arguments.

### 2.2 What Consumes Context?

The context budget must account for the complete prepared model request, including:

- Base system and developer instructions.
- Project instructions such as AGENTS.md.
- Tool definitions and parameter schemas.
- User and assistant messages.
- Tool calls and tool results.
- Provider-specific reasoning or continuation state where applicable.
- Request formatting and serialization overhead.

Cached tokens still occupy the context window. Prompt caching reduces repeated computation and potentially cost, but does not increase the model's context capacity.

## 3. Token Accounting

Different models may use different tokenizers, message formats and reasoning representations. Therefore, counting characters or bytes alone is insufficient for reliable context management.

### 3.1 Token Counting Techniques

| Technique | How It Works | Advantages | Limitations |
|---|---|---|---|
| Byte estimation | Estimate tokens from content size | Simple and fast | Inaccurate across languages and content types |
| Local tokenizer | Use a model-compatible tokenizer | Fast and relatively accurate | May miss provider formatting overhead |
| Provider counting API | Ask the provider to count the prepared request | More authoritative estimate | Additional network latency |
| Actual inference usage | Use usage statistics reported after inference | Measured baseline without extra requests | Retrospective and provider-dependent |

#### Byte Estimation

A simple implementation could estimate:

```go
estimatedTokens := len(content) / 4
```

However, English text, Chinese text, source code, JSON schemas and Base64 data can have significantly different byte-to-token ratios.

Byte estimation is useful as a fallback but should not be considered authoritative.

#### Local Tokenizer

A local tokenizer converts text into tokens using the encoding associated with a specific model.

It is generally more accurate than byte estimation and does not require network requests. However, it may not account for provider-specific request formatting, hidden instructions or opaque reasoning state.

#### Provider Counting API

Some providers expose dedicated token-counting endpoints.

Examples:
- OpenAI: `POST /v1/responses/input_tokens`
- Anthropic: `POST /v1/messages/count_tokens`

These endpoints can account for structured requests, including messages and tool schemas, subject to provider-specific limitations.

The disadvantage is an additional network round trip.

If a task requires 100 model requests and each counting request takes 300ms, calling the counting endpoint every time adds approximately 30 seconds of latency.

#### Actual Inference Usage

Providers may return token usage statistics after inference.

```text
Input tokens:        80,000
Output tokens:        4,000
Cached input tokens: 75,000
Reasoning tokens:     3,000
```

The harness can use reported input usage as a measured baseline for estimating the next request.

However, providers may retain or discard previous reasoning differently. We cannot blindly assume that every generated token becomes part of the next input.

### 3.2 Hybrid Token Accounting

Instead of relying on a single counting technique, combine several approaches.

```text
Previous provider-reported usage
                +
Locally estimated new context
                |
                v
Estimated next request size
                |
                v
Near budget threshold?
    |
    +-- No  -> Use local estimate
    |
    +-- Yes -> Provider counting API if supported
```

For example:

| Component | Tokens |
|---|---:|
| Previous measured input | 80K |
| Newly retained assistant output | 2K |
| New tool result | 3K |
| Estimated next input | 85K |

This assumes that the previous context remains compatible and has not been rewritten.

The previous accounting baseline should be invalidated or recalculated when:
- Existing history is compacted or modified.
- The provider or model changes.
- Tool definitions change.
- Instructions change.
- Provider-specific context retention changes.

The harness should maintain a safety margin based on observed estimation errors. A fixed percentage reduces risk but does not guarantee exact counting.

### 3.3 GoCode Design Decision

Use hybrid, provider-aware token accounting:
- Use local estimation during normal execution.
- Use previous provider-reported usage as a measured baseline.
- Call provider counting APIs when approaching thresholds or uncertainty becomes significant.
- Reconcile estimated usage with actual usage after inference.
- Recalculate accounting after significant context transformations.

Token-accounting policy belongs to the context engine, while provider-specific counting behavior belongs to the provider adapter.

## 4. Fill Line, Drain Line and Hysteresis

Waiting until the context reaches its hard limit before compacting is dangerous. The agent may receive another large tool result or require additional capacity for the compaction request itself.

Introduce a fill line and a drain line.

```text
128K ── Total context window
     │
     │  Output reserve
     │
112K ── Hard input limit
     │
     │  Safety headroom
     │
100K ── Fill line
     │
     │  Normal context growth
     │
 50K ── Drain line
     │
     │  Retained context
     │
  0K ──
```

- **Hard Limit:** Maximum valid input size under the configured model constraints.
- **Fill Line:** Threshold that triggers context reduction.
- **Drain Line:** Target retained context size after reduction.

The separation between the fill and drain lines is called **hysteresis**.

Without hysteresis, GoCode might compact from 100K to 99K. The next tool result could immediately trigger another compaction.

Compacting toward 50K gives the agent more space to continue working before another reduction is required.

### 4.1 Model-Aware Budgeting

A fixed 100K threshold cannot work for every model.

| Model Context Window | Illustrative Fill Line |
|---:|---:|
| 32K | 24K |
| 128K | 100K |
| 200K | 140K |
| 1M | 250K |

These values are illustrative, not benchmark-derived defaults.

A model supporting 1M context does not necessarily need to accumulate 900K tokens before compaction.

Larger contexts may introduce:
- More irrelevant information.
- Context rot.
- Higher inference cost.
- Increased latency.
- More expensive compaction.

We should distinguish two types of capacity:
- **Physical capacity:** What the provider supports.
- **Operational capacity:** What the harness considers effective.

One possible policy:

```text
HardLimit = ContextWindow - OutputReserve

FillLine = min(
    HardLimit * FillRatio,
    OperationalLimit
)

DrainLine = target below FillLine
```

Smaller models must still maintain enough absolute headroom for unexpected tool results and compaction requests.

The drain line is a target, not an absolute requirement. Protected instructions and required continuation state may prevent the harness from reaching it safely.

### 4.2 GoCode Design Decision

Use model-aware relative and absolute operational limits. Select the actual thresholds through evaluation rather than relying on one universal percentage or token count.

## 5. Context Admission Control

Context admission control determines how newly retrieved information enters the active context.

Instead of allowing every tool result into context and compacting afterward, prevent unnecessary information from entering in the first place.

Imagine the current context contains 95K tokens and three tools execute in parallel.

| Tool | Original Output | Admitted Output |
|---|---:|---:|
| Read source file | 10K | 10K |
| Search repository | 15K | 2K |
| Run tests | 40K | 3K |
| Total | 65K | 15K |

Without admission control:

```text
95K + 65K = 160K
```

With admission control:

```text
95K + 15K = 110K
```

The second request fits the illustrative 112K hard input limit, although it crosses the fill line and may require context reduction.

The original captured tool results should remain recoverable from session or artifact storage.

### 5.1 Tool-Specific Admission Strategies

Different tools produce different types of information.

| Tool | Admission Strategy |
|---|---|
| Read | Return selected line ranges |
| Grep | Limit matches and include source locations |
| Bash | Return exit status, bounded preview and artifact reference |
| Test | Preserve failures and retrievable logs |
| Edit | Return concise execution results |
| Web | Return relevant extracts and source references |

We should not use an LLM to summarize every tool result.

For example, a test runner may already produce structured failure information. The harness can extract that deterministically.

### 5.2 Deduplication

If the agent reads the same unchanged file repeatedly, the harness can avoid inserting another identical copy.

```text
First read:
    agent.go, lines 1-200
    Full content: 5K tokens

Second read:
    File unchanged.
    Refer to previous tool result #42.
```

However, a reference is only useful if the original information remains accessible to the model or can be explicitly retrieved.

If compaction removes the original content from active context, the agent may need to recover the actual content.

Deduplication must consider both source freshness and active context availability.

### 5.3 Offloading

Large tool results can be stored outside active context.

```text
Bash result:
    Exit code: 1
    Failed tests: 2
    Output preview: ...
    Full output: artifact://result-42
```

The model can retrieve the complete output or selected portions when needed.

The harness should not rerun an already executed command merely to recover its output, particularly when that command has side effects.

Artifact storage should also have resource limits. If the complete result cannot be captured, the harness should explicitly report that limitation.

### 5.4 Concurrent Tool Admission

Parallel tool execution introduces a resource allocation problem.

Suppose the context has 20K tokens of remaining capacity. Three workers each produce 10K tokens.

```text
Worker A: 10K
Worker B: 10K
Worker C: 10K
             |
             v
Combined output: 30K
Available capacity: 20K
```

If each worker independently checks the remaining capacity, they may all decide that their result fits.

The solution is coordinated admission.

```text
Parallel Tool Execution
          |
          v
Capture and persist results
          |
          v
Per-session Context Engine
          |
          +-- Calculate available budget
          +-- Deduplicate results
          +-- Apply output limits
          +-- Offload oversized results
          +-- Preserve protocol dependencies
          |
          v
Validated Model Context
```

This is fundamentally a concurrency and ownership problem, not a problem requiring another intelligent agent.

### 5.5 GoCode Design Decision

Tool workers execute and capture their results independently. A centralized per-session context engine coordinates how the combined results enter active context.

Centralized ownership does not require a global singleton. Different sessions should maintain independent context state.

## 6. Compaction Requires Its Own Budget

Compaction itself requires computational resources.

Suppose the model has a 128K context window, and the existing context already occupies 125K tokens.

| Component | Tokens |
|---|---:|
| Existing context | 125K |
| Compaction instructions | 1K |
| Summary generation reserve | 5K |
| Total required | 131K |

The compaction request cannot fit within the model's context window.

This creates a circular dependency: we need to reduce context, but reducing context requires another valid model request.

### 6.1 Recovery Strategies

| Strategy | Advantages | Disadvantages |
|---|---|---|
| Earlier compaction | Prevents overflow | May compact unnecessarily |
| Deterministic pruning | Fast and inexpensive | Limited semantic understanding |
| Segment summarization | Processes history in smaller requests | May lose cross-segment relationships |
| Larger-context summarizer | Processes more information at once | Additional cost and dependency |
| Provider-native compaction | May preserve provider-specific continuity | Less portable |

### 6.2 Hierarchical Summarization

If the entire context cannot fit into a summarization request, divide it into smaller segments.

```text
Original Context: 125K
          |
    +-----+-----+
    |     |     |
    A     B     C
   40K   40K   45K
    |     |     |
    v     v     v
   S1    S2    S3
   3K    3K    3K
    |     |     |
    +-----+-----+
          |
          v
 Consolidated Summary
```

This resembles a map-reduce summarization strategy.

However, information across different segments may be related. Segment A may contain a requirement while Segment C contains a decision that contradicts it.

Independent summarizers might not identify this conflict.

Critical requirements should therefore be preserved separately, and consolidated summaries should be checked for conflicting decisions.

Using a subagent does not automatically solve context overflow. A subagent provides an independent context window, not necessarily a larger one.

### 6.3 GoCode Design Decision

Prevent overflow through early budgeting. Prefer deterministic reduction before semantic summarization.

Use bounded segment summarization as a recovery mechanism when the original context cannot fit into a single summarization request.

A full autonomous subagent is not necessary if a bounded summarization request can solve the problem.

## 7. Context Thrashing

Context thrashing occurs when the agent repeatedly spends resources managing context without making meaningful task progress.

```text
Read large file
      |
      v
Context grows
      |
      v
Compact context
      |
      v
Lose useful information
      |
      v
Read same file again
      |
      +---- Repeat
```

Even if every compaction successfully reduces token consumption, the context engine may still be performing poorly.

The information removed during compaction could be exactly what the agent needs.

### 7.1 Detecting Context Thrashing

| Metric | What It Detects |
|---|---|
| Compactions per task | Excessive context management |
| Iterations between compactions | Insufficient headroom |
| Tokens removed per compaction | Ineffective reduction |
| Repeated unchanged-file reads | Potential information loss |
| Repeated failed commands | Lack of progress |
| Requirement retention | Loss of critical constraints |
| Task success rate | Overall effectiveness |
| Compaction cost | Management overhead |

Repeated reads alone are not necessarily a problem. An agent may need to verify that a modification succeeded.

However, repeatedly reading the same unchanged file immediately after compaction while making no progress is a stronger indication of context thrashing.

Possible solutions include:
- Increasing headroom between fill and drain lines.
- Improving compaction summary quality.
- Preserving frequently referenced evidence.
- Retrieving smaller source ranges.
- Offloading large tool results.
- Limiting repeated compaction attempts.

### 7.2 GoCode Design Decision

Introduce observability before introducing another intelligent monitoring agent.

Use telemetry and task-progress metrics to identify excessive compression, ineffective reduction and possible information loss.

## 8. Dedicated Compaction Models

The main coding model does not need to perform every summarization operation.

A dedicated model could handle semantic compaction while the main model focuses on reasoning and implementation.

```text
Main Coding Model
        |
        v
Context Engine
        |
        v
Dedicated Summarization Model
        |
        v
Validate Compacted Context
        |
        v
Main Coding Model Continues
```

A summarization model should be selected based on:
- Supported context capacity.
- Summarization quality.
- Requirement retention.
- Structured-output reliability.
- Cost and latency.
- Provider compatibility.
- Data-sharing and privacy policy.

The cheapest model is not necessarily the best summarization model.

| Metric | Model A | Model B | Model C |
|---|---:|---:|---:|
| Context Window | 32K | 200K | 200K |
| Compaction Cost | $0.01 | $0.05 | $0.20 |
| Requirement Retention | 80% | 97% | 99% |

These values are hypothetical.

Model B may provide a better balance between cost and reliability even though Model A is cheaper.

### 8.1 Model Switching

Imagine the user switches from a 200K model to a 64K model while the active context contains 150K tokens.

The destination model cannot consume the existing context directly.

A safe transition could be:

1. Finish or safely cancel the current tool interaction.
2. Persist execution results.
3. Extract portable task state.
4. Select a summarization model capable of processing that state.
5. Compact to the destination model's budget.
6. Validate required constraints and protocol compatibility.
7. Switch models.

Provider-specific opaque reasoning state should not be replayed into incompatible providers.

The original model is a reasonable default summarizer if its request fits. A dedicated model may be used when it is suitable and authorized.

### 8.2 GoCode Design Decision

Allow configurable compaction models, but select them using evaluation results rather than price alone.

## 9. Compaction Economics

Compaction incurs an upfront cost but may reduce the input cost of future model requests.

For example:

| Metric | Value |
|---|---:|
| Tokens removed | 70K |
| Effective input price per million tokens | $0.20 |
| Compaction cost | $0.10 |
| Savings per subsequent request | $0.014 |

Simplified calculation:

```text
Savings per request
    = 70,000 / 1,000,000 * $0.20
    = $0.014

Break-even iterations
    = $0.10 / $0.014
    = approximately 8 iterations, rounded up
```

If the agent only needs one more request to complete the task, proactive compaction may not be economically worthwhile.

If the agent needs another 50 iterations, compaction could provide substantial savings.

However, the calculation excludes cache invalidation, cache rebuilding, additional retrieval, summarization errors and failed tasks.

The effective input price may also differ between cached and uncached tokens.

We should optimize total task cost rather than simply minimizing active context size.

## 10. Deterministic vs. Agentic Context Management

Not every context-management operation requires intelligence.

Many operations can be handled more efficiently and reliably using ordinary software.

| Deterministic Operations | LLM-Assisted Operations |
|---|---|
| Token budget arithmetic | Semantic summarization |
| Threshold detection | Relevance assessment |
| Content-hash deduplication | Identifying important findings |
| Output size limits | Semantic contradiction detection |
| Artifact storage | Reviewing summary quality |
| Protocol validation | Understanding task progress |
| Preserving known explicit constraints | Identifying implicit requirements |

Using an LLM for every context-management operation introduces additional latency, cost, failure modes and orchestration complexity.

The context engine should be deterministic by default and invoke an LLM only when semantic judgment is necessary.

```text
Agent Core
     |
     v
Deterministic Context Engine
     |
     +-- Token accounting
     +-- Budget management
     +-- Admission control
     +-- Deduplication
     +-- Protocol validation
     |
     v
Semantic reduction required?
     |
     +-- No  -> Prepare model request
     |
     +-- Yes -> Summarization service
                      |
                      v
               Validate result
```

A bounded model request without tools may be sufficient for summarization. There is no need to introduce a full agent loop for every semantic operation.

## 11. Proposed GoCode Architecture

### 11.1 Component Responsibilities

| Component | Responsibility |
|---|---|
| Model capabilities | Declare supported context and generation limits |
| Provider adapter | Provider-specific counting and serialization |
| Context engine | Accounting, budgeting, admission and reduction |
| Session storage | Preserve canonical history and artifacts |
| Tool executor | Execute tools and capture results |
| Agent core | Coordinate execution and model switching |
| TUI | Display usage and compaction events |

### 11.2 Context Preparation Lifecycle

```text
Resolve model capabilities
          |
          v
Resolve context budget
          |
          v
Project canonical session history
          |
          v
Admit new tool results
          |
          v
Estimate token consumption
          |
          v
Fill line reached?
     |
     +-- No -------------------+
     |                         |
     +-- Yes -> Reduce context |
                     |         |
                     v         v
              Recount and validate
                       |
                       v
              Check protocol integrity
                       |
                       v
                 Invoke model
                       |
                       v
              Reconcile actual usage
```

If the candidate context cannot fit after bounded recovery attempts, the harness should return a controlled failure rather than silently deleting essential information.

### 11.3 Preliminary Design Decisions

| Area | Proposed Approach |
|---|---|
| Token accounting | Hybrid local estimation and provider usage |
| Output reserve | Configured and model-aware |
| Fill line | Relative and absolute operational thresholds |
| Drain line | Sufficient headroom for future iterations |
| Admission control | Centralized per session |
| Concurrent tools | Coordinated batch admission |
| Large tool results | Bounded previews and recoverable artifacts |
| Compaction | Deterministic reduction before semantic summarization |
| Compaction recovery | Bounded segment summarization |
| Compaction model | Configurable and independently evaluated |
| Context thrashing | Telemetry and progress-based detection |
| Evaluation | Correctness, cost, latency and context quality |

These are preliminary study conclusions, not finalized ADRs. Numerical thresholds and costs are illustrative and require validation against actual GoCode sessions.

## 12. Key Takeaways

- Context is a limited resource that requires explicit budgeting.
- Cached tokens still occupy the context window.
- Token accounting must consider the complete prepared model request.
- Hybrid accounting balances accuracy and latency.
- Model capability and harness configuration are different.
- Admission control prevents unnecessary context growth.
- Concurrent tool workers should not independently allocate context capacity.
- Compaction itself requires a valid context budget.
- Successful compression does not necessarily mean successful context management.
- Use deterministic software where possible and LLMs only where semantic intelligence is required.
- Optimize successful task completion rather than token reduction alone.

## 13. References

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Factory — Compressing Context](https://factory.com/news/compressing-context)
- [Factory — Evaluating Context Compression](https://factory.com/news/evaluating-compression)
- [OpenAI — Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [OpenAI — Reasoning Models](https://developers.openai.com/api/docs/guides/reasoning)
- [OpenAI — Compaction](https://developers.openai.com/api/docs/guides/compaction)
- [Anthropic — Token Counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Anthropic — Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [DeepSeek — Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode/)
- [Claude Code — Troubleshooting](https://code.claude.com/docs/en/troubleshooting)
- [Pi — Source Code](https://github.com/earendil-works/pi)