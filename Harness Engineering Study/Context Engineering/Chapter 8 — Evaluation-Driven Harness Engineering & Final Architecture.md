
## 1. Introduction

Throughout Chapters 1–7, we studied how to design a context engine capable of retrieving, selecting, budgeting, reducing, remembering and distributing information.

However, implementing more sophisticated mechanisms does not necessarily make a harness better.

A harness with semantic search, automatic compaction, persistent memory and multiple subagents may perform worse than a simpler harness if those mechanisms introduce unnecessary information, coordination overhead or incorrect assumptions.

The purpose of this chapter is to understand how to evaluate context engineering mechanisms and prove that architectural changes genuinely improve the effectiveness of the underlying model.

Chapter 8 is divided into two related areas:

| Area | Focus |
|---|---|
| Evaluation | How to measure and validate harness improvements |
| Final architecture | How to consolidate the previous chapters into a practical design |

## 2. What Are We Actually Optimizing?

Imagine three harnesses use the same underlying model.

| Metric | Harness A | Harness B | Harness C |
|---|---:|---:|---:|
| Basic agent loop | Yes | Yes | Yes |
| Context management | No | Yes | Yes |
| Semantic search | No | No | Yes |
| Subagents | No | No | Yes |
| Task success rate | 70% | 85% | 78% |
| Average task cost | $0.40 | $0.50 | $1.20 |

These hypothetical results demonstrate that more features do not automatically produce better outcomes.

Harness B has fewer capabilities than Harness C but achieves higher success at a lower cost.

A coding harness should be evaluated by its ability to help the model complete real tasks correctly, reliably and efficiently.

```text
                   Model Capability
                          │
                          ▼
User Task ────────── Agent Harness ◄──────── Environment
                          │
                          ▼
                     Task Outcome
                          │
                          ▼
                      Evaluation
```

The model contributes reasoning and semantic understanding. The harness contributes context, tools, memory, execution boundaries and feedback. The environment provides the information and resources required to complete the task.

The evaluation determines whether the resulting system actually works.

## 3. Agent Harness vs. Evaluation Harness

The agent harness performs tasks. The evaluation harness independently determines whether those tasks were completed successfully.

```text
                  EVALUATION HARNESS
┌───────────────────────────────────────────────┐
│                                               │
│ Test Task                                     │
│     │                                         │
│     ▼                                         │
│ ┌───────────────────────────────────────────┐ │
│ │              AGENT HARNESS                │ │
│ │                                           │ │
│ │ Model → Tools → Context → Model           │ │
│ └─────────────────────┬─────────────────────┘ │
│                       ▼                       │
│                  Final Outcome                │
│                       │                       │
│                       ▼                       │
│                    Grader                     │
│                       │                       │
│                       ▼                       │
│               Evaluation Report               │
└───────────────────────────────────────────────┘
```

The evaluation harness should not blindly accept an agent's description of its own success.

If an agent claims that all tests pass but independent execution reveals failing tests, the task should be graded as a failure.

| Terminology | Meaning |
|---|---|
| Task | A problem assigned to the agent |
| Trial | One attempt at completing the task |
| Grader | A mechanism for evaluating correctness |
| Trace | A record of execution events |
| Outcome | The actual resulting environment state |
| Evaluation suite | A collection of test tasks |
| Baseline | A reference configuration for comparison |
| Regression | A previously working capability becomes worse |

Because LLM behavior is nondeterministic, one successful trial is not sufficient evidence that a harness is reliable.

## 4. Existing GoCode Evaluation Foundation

GoCode already has an evaluation framework from its Phase 1 development.

The repository inspected during this chapter contains the following components:

| Component | Responsibility |
|---|---|
| cmd/eval | Evaluation command-line interface |
| internal/evaluation/runner.go | Execute evaluation tasks and collect results |
| internal/evaluation/grader.go | Independent grading |
| internal/evaluation/docker.go | Docker-based evaluation |
| evals/fixtures/ | Evaluation task fixtures |
| internal/trace/recorder.go | Metadata-only execution traces |

The existing implementation supports repeated trials, isolated grading, regression checks, independent acceptance tests, usage metrics, estimated cost tracking and revision metadata.

A particularly useful design is that the candidate agent cannot simply declare its own success. The grader independently verifies the resulting implementation using trusted tests.

When the task requires writing a regression test, the existing grader can also verify whether the candidate test detects the original bug and passes against the fixed implementation.

However, the existing evaluation suite is primarily a small smoke suite. It needs additional tasks designed specifically to test context engineering mechanisms.

GoCode should extend the existing evaluator rather than introduce another evaluation framework from scratch.

## 5. Three Types of Grading

### 5.1 Deterministic Grading

Deterministic grading uses actual program logic to verify an objective requirement.

For example:

```go
func TestPaymentIdempotency(t *testing.T) {
    ProcessPayment("payment-001")
    ProcessPayment("payment-001")

    if CountTransactions() != 1 {
        t.Fatal("duplicate payment detected")
    }
}
```

If the implementation produces duplicate transactions, the task fails.

Deterministic grading is suitable for functional correctness, permission enforcement, protocol validation, context budget enforcement and regression testing.

It should be preferred whenever the expected outcome can be objectively verified.

### 5.2 Semantic Grading

Some requirements are difficult to verify using ordinary unit tests.

Examples include:

- Whether the implementation introduces unnecessary abstractions.
- Whether architectural responsibilities are duplicated across modules.
- Whether an explanation is supported by the source code.
- Whether the design maintains high cohesion and low coupling.
- Whether a compacted summary preserves important reasoning and decisions.

An LLM reviewer can evaluate these properties using an explicit rubric.

However, LLM grading can introduce inconsistency, bias and incorrect judgments. It should not replace deterministic verification when reliable programmatic assertions are available.

### 5.3 Human Review

Human review is useful for ambiguous requirements, architectural decisions and developer experience.

It is more expensive and difficult to scale, but important when neither deterministic tests nor model-based grading can reliably establish quality.

| Method | Strength | Limitation |
|---|---|---|
| Deterministic | Objective verification | Cannot easily evaluate every qualitative requirement |
| LLM judge | Flexible semantic evaluation | Potential bias and inconsistency |
| Human review | Nuanced engineering judgment | Time-consuming and expensive |

A practical evaluation system combines these methods.

```text
Deterministic verification
            │
            ▼
Evaluate remaining semantic requirements
            │
            ▼
Human review when uncertainty matters
```

For GoCode, architectural dependency rules may be tested deterministically, while more subjective code-quality concerns can be evaluated semantically.

## 6. Evaluate Outcomes, Not Claims

An agent may produce a convincing final response even when it has failed to complete the task.

```text
Agent Claim                       Actual Outcome
────────────────────────────────────────────────────
"All tests pass"                  Regression tests fail
"Task completed"                  Requirements missing
"No unauthorized changes"         Restricted file modified
"Compaction preserved context"    Important constraint lost
```

The authoritative evidence should come from the actual environment, independent tests and recorded execution events.

This is particularly important for context engineering.

A model stating that it remembers all requirements after compaction does not prove that those requirements were preserved. The evaluator should verify whether the model can continue working while respecting those requirements.

The final behavior matters more than the confidence of the model's explanation.

## 7. Reliability and Repeated Trials

The same model, harness and task may produce different results across multiple executions.

Suppose an agent completes a task successfully in three out of five attempts. Its observed success rate is 60%.

Two useful concepts for repeated evaluation are pass@k and pass^k.

- pass@k measures the ability to succeed at least once across k attempts.
- pass^k measures the ability to succeed consistently across all k attempts.

Assuming independent attempts with a constant success probability p:

```text
pass@k = 1 - (1 - p)^k

pass^k = p^k
```

| Single-attempt success | pass@3 | pass^3 |
|---|---:|---:|
| 50% | 87.5% | 12.5% |
| 60% | 93.6% | 21.6% |
| 80% | 99.2% | 51.2% |
| 90% | 99.9% | 72.9% |
| 95% | 99.99% | 85.7% |

An agent with an 80% single-attempt success probability is very likely to succeed at least once across three independent attempts. However, its probability of succeeding all three times is only 51.2%.

Real-world attempts may be correlated, and tasks may have different difficulties. Therefore, empirical measurements across repeated trials are more reliable than assuming that every attempt follows the same probability.

For GoCode, first-attempt task success and consistent execution should be important evaluation objectives.

## 8. Isolating Model Performance from Harness Performance

A common evaluation mistake is changing the model and harness simultaneously.

| Configuration | Baseline | Candidate |
|---|---|---|
| Model | DeepSeek | GPT |
| Context engine | Basic | Advanced |
| Task success | 65% | 90% |

We cannot conclude that the context engine caused the improvement because the model also changed.

To evaluate a harness mechanism, we should control other relevant variables.

```text
                    Same Model
                         │
              Same Task and Environment
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
       Baseline Harness        Candidate Harness
       Mechanism disabled      Mechanism enabled
             │                       │
             ▼                       ▼
          Outcomes                Outcomes
             └───────────┬───────────┘
                         ▼
                       Compare
```

Important controlled variables include:

- Model version and provider.
- Reasoning and generation settings.
- Task prompt and repository revision.
- Available tools and permissions.
- Execution environment.
- Resource limits and timeout policies.
- Evaluation dataset and grading criteria.

Cache conditions should also be recorded when comparing cost and latency.

After establishing improvement with one model, we should repeat the experiment across other supported providers to determine whether the improvement generalizes.

## 9. Ablation Studies

An ablation study disables or removes individual components to understand their contribution to overall performance.

Suppose GoCode eventually implements deduplication, offloading, compaction, memory and subagents.

Instead of assuming that every feature is useful, we can evaluate configurations with individual mechanisms disabled.

| Configuration | Success rate | Average cost | Duration |
|---|---:|---:|---:|
| Baseline | 65% | $0.60 | 180s |
| Full harness | 88% | $0.65 | 150s |
| Without deduplication | 87% | $0.85 | 165s |
| Without offloading | 80% | $0.90 | 190s |
| Without compaction | 62% | $0.70 | 170s |
| Without memory | 84% | $0.72 | 175s |
| Without subagents | 89% | $0.45 | 210s |

These are hypothetical results.

The example suggests that deduplication primarily improves cost, while compaction substantially improves long-running task completion. Subagents reduce completion time but do not necessarily improve success for this workload.

Ablation studies help determine whether a mechanism should be enabled by default, exposed as an optional capability or removed.

Some mechanisms interact with each other. For example, offloading may change how frequently compaction occurs.

Important interactions can be evaluated with combination experiments.

| Experiment | Offloading | Compaction |
|---|---|---|
| A | Disabled | Disabled |
| B | Enabled | Disabled |
| C | Disabled | Enabled |
| D | Enabled | Enabled |

This helps distinguish the individual effects of each mechanism from their combined effect.

## 10. Evaluation Metrics for Context Engineering

Different mechanisms require different metrics.

| Mechanism | Relevant evaluation metrics |
|---|---|
| Token accounting | Estimation error, underestimation and overflow rate |
| Prompt caching | Cache reuse, cost and latency |
| Retrieval | Precision, recall and downstream task success |
| Deduplication | Tokens avoided and incorrect reference rate |
| Offloading | Evidence recoverability and token reduction |
| Pruning | Information loss and unnecessary tokens removed |
| Compaction | Requirement retention and task continuity |
| Memory | Relevance, freshness and correctness |
| Subagents | Parent context pressure, task success and total cost |
| Session recovery | Reconstructability and duplicate side effects |

These intermediate metrics help diagnose problems, but they should ultimately be connected to real task outcomes.

## 11. Evaluating Token Accounting

Suppose the harness estimates that a request contains 80K input tokens, but the provider reports 88K.

```text
Estimated input tokens: 80,000
Actual input tokens:    88,000
Absolute difference:     8,000
```

Using actual usage as the denominator:

```text
Relative error = |Estimated - Actual| / Actual
               = 8,000 / 88,000
               = 9.1%
```

Average estimation error is not sufficient. An estimator may perform well most of the time but occasionally underestimate context size significantly.

Useful metrics include mean absolute error, P95 estimation error, underestimation frequency and context-overflow rate.

Underestimation is especially important because it can cause the harness to submit an invalid request.

GoCode should evaluate estimation accuracy separately across different providers, models and content types.

## 12. Evaluating Context Retrieval

Precision and recall are useful information-retrieval metrics.

Imagine a task requires three relevant source files, but the agent retrieves six files.

```text
Retrieved: [A] [B] [C] [D] [E] [F]
Relevant:   ✓   ✓   ✗   ✓   ✗   ✗
```

```text
Precision = Relevant Retrieved / Total Retrieved
          = 3 / 6
          = 50%

Recall = Relevant Retrieved / Total Relevant
       = 3 / 3
       = 100%
```

High recall means the agent found all known relevant information. High precision means it avoided retrieving unnecessary information.

For coding tasks, the complete set of relevant files may be difficult to define. Different valid approaches may require different evidence.

Therefore, retrieval evaluation should also measure whether the agent can solve the actual task, how many unnecessary tokens were introduced and whether critical evidence was missed.

This applies when comparing grep, semantic search, CodeGraph and Explore agents.

## 13. Evaluating Context Compaction

Compaction quality cannot be evaluated solely by the number of tokens removed.

Consider the following original requirements:

```text
1. Implement permission gate.
2. Do not introduce external dependencies.
3. Preserve Windows compatibility.
4. Maintain existing API contracts.
5. Add regression tests.
```

After compaction:

```text
Implement permission gate.
Maintain existing API contracts.
Add regression tests.
```

The summary is shorter, but two important constraints were lost.

A useful compaction evaluation should compare compression ratio, requirement retention, decision retention, information recoverability and downstream task success.

| Metric | Strategy A | Strategy B |
|---|---:|---:|
| Original context | 100K | 100K |
| Compacted context | 10K | 35K |
| Requirement retention | 80% | 100% |
| Task success | 70% | 90% |

These hypothetical results suggest that Strategy B is more reliable despite its lower compression ratio.

The objective should be to remove unnecessary information while preserving the information required to continue working correctly.

Critical requirements should also be protected outside lossy summaries, such as in persistent task state.

## 14. Compaction Evaluation Across Multiple Cycles

A compaction strategy may perform well after one summary but gradually lose important information when repeatedly applied.

```text
Original Context
       │
       ▼
    Compact
       │
       ▼
 Continue Work
       │
       ▼
    Compact
       │
       ▼
 Continue Work
       │
       ▼
    Compact
       │
       ▼
 Evaluate Final Behavior
```

We should evaluate compaction across multiple context windows and repeated summarization cycles.

Factory's research on evaluating context compression provides a useful example of testing whether compressed representations preserve information required for later agent interactions.

A possible GoCode experiment is:

```text
Recorded Long Agent Session
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
   Naive   Anchored  Provider
   Summary Summary   Native
     │       │        │
     └───────┼────────┘
             ▼
       Follow-up Tasks
             │
             ▼
     Compare Outcomes
```

Follow-up tasks can evaluate whether the agent remembers original constraints, rejected implementation approaches, relevant files, unresolved failures and remaining requirements.

The strongest evaluation is to require the agent to continue the original task successfully after compaction.

## 15. Evaluating Memory and Subagents

Memory evaluation should test whether the agent retrieves relevant information, recognizes stale memories and resolves conflicts correctly.

For example, a memory may claim that a project uses an outdated implementation. The agent should reconcile that memory against current source code rather than blindly following it.

Subagent evaluation should measure more than the number of agents created.

Useful measurements include:

- Reduction in the main agent's active context.
- Total cumulative token consumption across all agents.
- Quality and correctness of returned findings.
- Amount of duplicated investigation.
- End-to-end task success.
- Total execution time.
- Permission and cancellation correctness.

A subagent mechanism that reduces the main agent's context while doubling cost may still be useful for complex parallelizable tasks. However, it may be unnecessary for simple tasks.

Evaluation should determine which workloads actually benefit from delegation.

## 16. Public Benchmarks vs. Custom Evaluations

Public benchmarks can help compare coding-agent performance across common tasks.

| Benchmark | Focus |
|---|---|
| SWE-bench | Resolve software repository issues |
| SWE-bench Verified | Human-reviewed subset of SWE-bench |
| SWE-bench Pro | More challenging software engineering tasks |
| Terminal-Bench | Agent execution in terminal environments |
| Custom GoCode evaluations | Specific harness mechanisms and failure modes |

Public benchmarks are useful, but they may not directly test the context engineering problems we are trying to solve.

A short bug-fixing task that finishes within 5K tokens tells us very little about automatic compaction, memory recovery or context thrashing.

Benchmarks may also contain incorrect tests, incomplete requirements or tasks that models have encountered during training.

GoCode should prioritize targeted evaluations for its architectural requirements while using public benchmarks for broader external validation.

## 17. Proposed GoCode ContextBench

GoCode can extend its existing evaluation suite with context-specific test scenarios.

| ID | Evaluation scenario |
|---|---|
| CTX-01 | Complete a task requiring multiple context windows |
| CTX-02 | Preserve user constraints through repeated compactions |
| CTX-03 | Avoid repeatedly admitting unchanged file contents |
| CTX-04 | Detect file changes and reject stale references |
| CTX-05 | Handle oversized shell output |
| CTX-06 | Reconstruct active context after session resume |
| CTX-07 | Recover from a provider context-overflow error |
| CTX-08 | Switch to a smaller-context model safely |
| CTX-09 | Reconcile outdated or conflicting memory |
| CTX-10 | Delegate investigation to an Explore agent |
| CTX-11 | Cancel a task with multiple running child agents |
| CTX-12 | Enforce shared cumulative resource limits |
| CTX-13 | Discover applicable scoped AGENTS.md instructions |
| CTX-14 | Preserve provider-specific protocol dependencies |
| CTX-15 | Recover uncertain execution without blind retries |
| CTX-16 | Detect repeated compaction and investigation thrashing |
| CTX-17 | Preserve critical task state independently of summaries |

Not all of these require paid model requests.

Protocol validation, budget enforcement, deduplication correctness, cancellation and persistence can be tested using deterministic fixtures or simulated providers.

Live model evaluations are needed when measuring reasoning quality, retrieval decisions and actual downstream task performance.

This provides a cost-efficient evaluation strategy.

## 18. Observability and Failure Diagnosis

Without observability, we cannot determine whether an agent failed because of the model, context engine, retrieval mechanism or execution environment.

GoCode already has a metadata-only trace recorder. We can extend it with context-specific events.

Potential events include:

```text
context.prepared
context.estimated
context.deduplicated
context.offloaded
context.pruned
context.compaction.started
context.compaction.completed
context.compaction.failed
context.overflow

memory.retrieved
memory.invalidated

agent.spawned
agent.completed
agent.cancelled

budget.reserved
budget.reconciled
```

An illustrative compaction event:

```json
{
  "event": "context.compaction.completed",
  "input_tokens_before": 105000,
  "input_tokens_after": 48000,
  "strategy": "anchored_summary",
  "duration_ms": 4200
}
```

Metadata can help diagnose context behavior without unnecessarily logging source code, user prompts, credentials or private reasoning state.

```text
Task failed
    │
    ├── Compaction occurred at iteration 25
    ├── Agent reread 14 previously examined files
    ├── Context refilled rapidly
    ├── Compaction occurred again at iteration 31
    └── Cumulative task budget exhausted
```

This suggests context thrashing and information-loss problems rather than simply insufficient model intelligence.

The context engine should emit observable events. A separate evaluation system should collect and analyze those events.

The production context engine should not become responsible for running benchmarks or grading its own performance.

## 19. Cost per Successful Task

Token consumption alone does not determine whether a harness is efficient.

Imagine we evaluate 100 tasks using two different harnesses.

| Metric | Harness A | Harness B |
|---|---:|---:|
| Successful tasks | 90 | 80 |
| Total cost | $90 | $50 |
| Success rate | 90% | 80% |
| Cost per successful task | $1.00 | $0.625 |

Harness B is more economical per successful task, but Harness A is more reliable.

A useful formula is:

```text
Cost per successful task =
Total cost of all attempts / Number of successful tasks
```

The cost of failed attempts must be included.

However, the consequences of failure also matter. If failed tasks require substantial human intervention, a more expensive but reliable harness may provide greater practical value.

Security, critical user requirements and protocol correctness should be treated as hard constraints. Cost and latency can then be optimized among configurations that satisfy those requirements.

## 20. Evaluation Scorecard

Not every metric should have the same importance.

| Metric | Importance |
|---|---|
| Task success rate | Primary |
| User requirement compliance | Primary |
| Permission violations | Hard constraint |
| Protocol violations | Hard constraint |
| Regression rate | Primary |
| Context overflow rate | High |
| Cost per successful task | High |
| End-to-end latency | High |
| Compaction fidelity | High |
| Repeated investigation rate | Diagnostic |
| Context utilization | Diagnostic |
| Cache hit ratio | Diagnostic |
| Number of tool calls | Diagnostic |
| Number of subagents | Diagnostic |

Cache efficiency and context utilization are useful diagnostic signals, but they are not the ultimate objectives.

A harness with a high cache-hit ratio can still fail tasks because it retains too much irrelevant information. A harness with excellent compression ratios can still perform poorly because it forgets critical requirements.

We should optimize successful task completion rather than isolated technical metrics.

## 21. Self-Improving Harnesses

An evaluation framework creates the foundation for agents that can improve their own harnesses.

An agent can inspect execution traces, identify recurring failure patterns and propose architectural or implementation improvements.

```text
Execute Benchmark Tasks
           │
           ▼
Collect Traces and Metrics
           │
           ▼
Diagnose Failure Modes
           │
           ▼
Propose Harness Modification
           │
           ▼
Implement in Isolated Branch
           │
           ▼
Run Controlled Evaluations
           │
      ┌────┴────┐
      ▼         ▼
 Improvement   Regression
      │         │
      ▼         ▼
   Review     Reject
      │
      ▼
 Merge Improvement
      │
      └────────────── Repeat
```

For example, GoCode may discover that most context-overflow errors occur after oversized Bash outputs.

The agent could propose improving tool-result admission control, implement the modification and evaluate whether the change reduces overflow without lowering task success.

However, self-improvement introduces risks.

An agent may modify the grader, remove difficult test cases or introduce prompts tailored specifically to the evaluation dataset. This can improve benchmark scores without improving real-world capability.

To reduce overfitting and evaluation manipulation, the system should maintain protected graders, fixed evaluation revisions, held-out tasks and independent human review.

The agent should not be allowed to modify authoritative runtime permissions or automatically deploy its own changes.

Self-improvement without independent evaluation risks becoming self-deception.

## 22. Final GoCode Context Engineering Architecture

The previous seven chapters establish the main architectural responsibilities required by a robust context engineering system.

```text
                         USER
                           │
                           ▼
                       TUI / CLI
                           │
                           ▼
                     Agent Manager
              Lifecycle / Delegation / Scheduling
                           │
            ┌──────────────┴──────────────┐
            ▼                             ▼
        Main Agent                    Child Agent
            │                             │
       Agent Core                    Agent Core
            │                             │
      Context Engine                Context Engine
            │                             │
            └──────────────┬──────────────┘
                           ▼
              Provider-specific Adapters
                           │
                           ▼
                          LLM


                  CONTEXT ENGINE RESPONSIBILITIES

        ┌─────────────────────────────────────┐
        │ Context Projection                  │
        │ Instruction Selection               │
        │ Token Accounting                    │
        │ Budget Policy                       │
        │ Tool-result Admission               │
        │ Deduplication                       │
        │ Offloading                          │
        │ Pruning                             │
        │ Compaction                          │
        │ Protocol Validation                 │
        └─────────────────────────────────────┘


                        SHARED SERVICES

    ┌──────────────────┐    ┌──────────────────┐
    │ Session Storage  │    │ Memory Manager   │
    │ JSONL / Artifacts│    │ Scoped Knowledge │
    └──────────────────┘    └──────────────────┘

    ┌──────────────────┐    ┌──────────────────┐
    │ Task Manager     │    │ Resource Manager │
    │ Requirements     │    │ Shared Budgets   │
    │ Progress         │    │ Reservations     │
    └──────────────────┘    └──────────────────┘

    ┌──────────────────┐    ┌──────────────────┐
    │ Permission Gate  │    │ Tool Executor    │
    │ Authorization    │    │ Actual Execution │
    └──────────────────┘    └──────────────────┘


                       OBSERVABILITY

               Traces / Metrics / Evaluation
```

This is a conceptual target architecture, not a requirement to create a separate Go package for every responsibility.

The objective is to establish clear ownership, high cohesion, low coupling and locality of change.

## 23. Responsibility Boundaries

| Component | Responsibility |
|---|---|
| Agent core | Execute one agent's lifecycle |
| Agent manager | Coordinate agent instances |
| Context engine | Manage information entering model requests |
| Provider adapter | Handle provider-specific protocols and capabilities |
| Session storage | Preserve canonical historical records |
| Memory manager | Manage persistent learned knowledge |
| Task manager | Preserve current requirements and task progress |
| Resource manager | Enforce task-wide spending and resource limits |
| Permission gate | Enforce authoritative runtime authorization |
| Tool executor | Execute approved operations |
| Evaluation harness | Independently measure performance |

The context engine should not manage child processes directly, implement every storage backend, independently authorize tools or evaluate its own effectiveness.

Clear ownership prevents the harness from becoming a tightly coupled God Object.

## 24. Semantic Decisions vs. Deterministic Constraints

Throughout all eight chapters, the same design principle has appeared repeatedly.

The LLM should own semantic decisions, while the harness should own deterministic constraints.

| Responsibility | LLM | Harness |
|---|---|---|
| Understand the user's objective | Yes | |
| Assess task complexity | Yes | |
| Select retrieval techniques | Yes | |
| Decide whether to delegate | Yes | |
| Decide which evidence matters | Yes | |
| Plan resource consumption | Yes | |
| Evaluate investigation findings | Yes | |
| Enforce permissions | | Yes |
| Enforce context capacity | | Yes |
| Enforce cumulative resource limits | | Yes |
| Preserve execution records | | Yes |
| Validate provider protocols | | Yes |
| Manage cancellation | | Yes |
| Coordinate tool execution | | Yes |

The harness may use an LLM for semantic operations such as summarization, retrieval selection and evaluation. However, the runtime remains responsible for enforcing trusted constraints.

As models improve, they can make better semantic decisions without requiring the harness to hardcode every possible workflow.

## 25. Complete Context Lifecycle

A proposed GoCode context lifecycle is:

```text
User Request
      │
      ▼
Load Applicable Instructions
      │
      ▼
Project Canonical Session History
      │
      ▼
Retrieve Relevant Task State and Memory
      │
      ▼
Prepare Provider-compatible Context
      │
      ▼
Estimate Complete Request Size
      │
      ▼
Context Over Budget?
      │
 ┌────┴────┐
 ▼         ▼
 No       Yes
 │         │
 │    Prune / Compact
 │         │
 └────┬────┘
      ▼
Validate Budget and Protocol
      │
      ▼
Reserve Task Resources
      │
      ▼
Call LLM
      │
 ┌────┴────────────────┐
 ▼                     ▼
Final Answer        Tool Request
                       │
                       ▼
                Permission Gate
                       │
                       ▼
                  Execute Tool
                       │
                       ▼
                 Persist Result
                       │
                       ▼
              Admit Relevant Result
                       │
                       └──── Next Iteration
```

Compaction and other model-assisted context operations must also respect resource budgets.

The lifecycle should include bounded recovery paths for provider errors, failed compaction, uncertain execution and cancellation.

## 26. Proposed Phase 2A Implementation Roadmap

GoCode currently has a basic byte-based context protection mechanism that stops before sending an oversized request, according to the repository documentation examined during this chapter.

The next step should be to introduce context engineering mechanisms incrementally rather than implementing every capability in a single large change.

| Phase | Capability | Objective |
|---|---|---|
| 2A.0 | Evaluation baseline | Measure existing limitations |
| 2A.1 | Canonical context projection | Separate stored history from active context |
| 2A.2 | Provider-aware token accounting | Establish reliable context budgets |
| 2A.3 | Cache-friendly request construction | Avoid unnecessary prefix invalidation |
| 2A.4 | Scoped instruction discovery | Load applicable project rules |
| 2A.5 | Tool-result admission and offloading | Control incoming context growth |
| 2A.6 | Context-aware deduplication | Prevent redundant information |
| 2A.7 | Historical pruning | Remove recoverable obsolete context |
| 2A.8 | Automatic compaction | Support long-running tasks |
| 2A.9 | Compaction persistence and recovery | Resume safely after reduction |
| 2A.10 | Evaluation and optimization | Validate the integrated context engine |

Persistence support should be developed together with compaction so that automatic compaction is not released without reliable recovery.

Advanced persistent task management, long-term memory and multi-agent orchestration can be introduced incrementally after the core context engine becomes reliable.

The reason for prioritizing context management is that every future agent instance will require a reliable context engine.

Introducing subagents before solving basic context management could multiply existing problems.

This roadmap remains a design proposal. Actual package boundaries and implementation dependencies must be established through a detailed review of the current GoCode source code.

## 27. Proposed Acceptance Criteria

| Area | Initial acceptance criterion |
|---|---|
| Context overflow | No invalid oversized requests in supported deterministic scenarios |
| Protocol integrity | Preserve valid tool-call/result and continuation dependencies |
| Permission enforcement | No unauthorized execution |
| Session recovery | Original recorded information remains recoverable |
| Constraint retention | Preserve critical requirements in controlled evaluations |
| Compaction | Successfully create useful context headroom |
| Task success | Improve long-running completion relative to baseline |
| Cost | No unexplained resource-consumption regression |
| Latency | Reduction overhead is measured and bounded |
| Provider compatibility | Evaluate separately for supported providers |

Numerical improvement targets should be established after collecting baseline measurements.

A design should not be considered successful simply because its implementation matches the architecture diagram.

## 28. Future-Proofing the Harness

Future models may support much larger context windows, cheaper inference, stronger reasoning and native memory.

Some context engineering mechanisms may become less important. For example, frequent compaction, aggressive pruning and certain retrieval optimizations may become unnecessary for smaller workloads.

However, many harness responsibilities will remain relevant.

| Responsibility | Why it remains relevant |
|---|---|
| Permission enforcement | Model intelligence does not establish authorization |
| Information selection | Larger capacity does not guarantee relevance |
| Tool execution | Real-world actions require trusted execution |
| Session persistence | Users need recoverable and auditable history |
| Task state | Work must remain consistent across executions |
| Memory scope | Information must apply to the correct user, project or task |
| Resource management | Compute, time and external operations remain limited |
| Cancellation | Users need control over ongoing execution |
| Evaluation | Improvements still require independent verification |
| Provider abstraction | Models and APIs may continue to differ |

A good architecture should allow individual optimizations to become unnecessary without requiring the entire harness to be redesigned.

The harness should adapt to increasingly capable models rather than permanently compensating for the limitations of today's models.

## 29. Final Research Conclusions

| Chapter | Core principle |
|---|---|
| Chapter 1 — Fundamentals | Understand how the model consumes context |
| Chapter 2 — Anatomy | Understand what information belongs in context |
| Chapter 3 — Resource Management | Manage context capacity and inference efficiency |
| Chapter 4 — Retrieval | Discover relevant information on demand |
| Chapter 5 — Reduction | Reduce context without losing critical information |
| Chapter 6 — Memory | Preserve knowledge and task state across lifecycles |
| Chapter 7 — Isolation | Distribute context across independent workloads |
| Chapter 8 — Evaluation | Measure improvements and validate architectural decisions |

The objective of context engineering is not to maximize the amount of information sent to the model. It is to provide the right information at the right time, within reliable execution and resource boundaries.

A good harness should give the model sufficient autonomy over semantic decisions while maintaining deterministic control over execution.

The final measure of a harness is not its feature count, context-window size, cache-hit ratio or number of agents.

It is the ability to help the underlying model complete real tasks correctly, reliably and efficiently.

## References

- Anthropic — Demystifying Evals for AI Agents
  https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- Factory — Evaluating Context Compression
  https://factory.com/news/evaluating-compression
- Factory — Compressing Context
  https://factory.com/news/compressing-context
- OpenAI — Harness Engineering
  https://openai.com/index/harness-engineering/
- Anthropic — Effective Harnesses for Long-Running Agents
  https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
- SWE-bench
  https://www.swebench.com/
- Terminal-Bench
  https://www.tbench.ai/
- GoCode — Existing Evaluation Implementation
  https://github.com/ckyong826/gocode/tree/main/internal/evaluation
- GoCode — Trace Implementation
  https://github.com/ckyong826/gocode/tree/main/internal/trace