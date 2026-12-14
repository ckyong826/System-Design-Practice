

## 1. Introduction

In the previous chapters, we studied how to manage information within a single agent's context window. However, constantly retrieving, reducing and compacting information inside one context window is not always the most effective approach.

Instead of forcing one agent to investigate everything, we can delegate independent workloads to other agents with separate context windows.

The objective of multi-agent architecture is not necessarily to reduce total token consumption. It is to distribute investigation, reasoning and execution workloads while reducing unnecessary context pressure on the main agent.

## 2. Why Do We Need Subagents?

Imagine an agent is asked to investigate the architecture, security and performance of a large repository.

A single agent may accumulate all investigation results in the same context window.

```text
Single Agent
┌───────────────────────────────┐
│ Instructions and history  10K │
│ Architecture research     30K │
│ Security research         30K │
│ Performance research      30K │
├───────────────────────────────┤
│ Total                    100K │
└───────────────────────────────┘
```

When investigating performance, the model may not need all the intermediate results from its security investigation. Nevertheless, that information occupies context capacity and can interfere with reasoning.

With subagents, each investigation can operate independently.

```text
                   Main Agent
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
   Architecture     Security     Performance
      Agent          Agent          Agent
       30K            30K            30K
         │             │             │
         ▼             ▼             ▼
     Report 2K     Report 2K     Report 2K
         └─────────────┼─────────────┘
                       ▼
                   Main Agent
                10K + 6K = 16K
```

The main agent receives synthesized findings rather than every intermediate tool result.

For a 128K shared context window, reducing the main agent's active input from 100K to 16K creates considerably more capacity for subsequent reasoning, output and tool results.

However, this does not automatically increase the model's configured generation limit.

| Metric | Single agent | Multi-agent |
|---|---:|---:|
| Main agent context | 100K | 16K |
| Combined worker context | 0K | 90K |
| Sum of context occupancy | 100K | 106K |
| Main agent context pressure | High | Lower |
| Parallel investigation | Limited | Possible |
| Coordination overhead | Low | Higher |

These numbers illustrate context occupancy, not cumulative billed token consumption.

Subagents improve context isolation, but may increase overall cost because multiple agents perform separate inference requests and repeat some information.

## 3. What Is a Subagent?

A subagent is another agent execution instance. It does not necessarily require a different model or a completely different harness.

Multiple agents can reuse the same agent core while maintaining independent runtime state.

```text
                  Shared Agent Implementation
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
          Main Agent      Explore Agent    Review Agent
              │               │               │
          Context A       Context B       Context C
          Session A       Session B       Session C
          Budget A        Budget B        Budget C
```

Each agent receives its own task, instructions, tools, permissions and context.

For example:

| Property | Main agent | Explore agent |
|---|---|---|
| Objective | Complete the user's task | Investigate a specific problem |
| Model | Configured main model | Same or different model |
| Context | Main task history | Investigation-specific history |
| Tools | General authorized tools | Restricted read and search |
| Session | Parent session | Independent child session |
| Permissions | Runtime-authorized scope | Further restricted scope |

GoCode should reuse the same agent implementation rather than creating separate execution loops for Explore, Review and other agent roles.

SSOT does not mean Singleton. A single canonical implementation can have multiple isolated runtime instances.

## 4. Three Types of Isolation

Context isolation, execution isolation and environment isolation solve different problems.

| Isolation type | What is separated? | Purpose |
|---|---|---|
| Context isolation | Conversation and model input | Reduce information pollution |
| Execution isolation | Runtime state and lifecycle | Independent execution and cancellation |
| Environment isolation | Filesystem, processes and resources | Prevent conflicting or unauthorized side effects |

Two agents can have independent context windows while sharing the same repository.

```text
Agent A Context               Agent B Context
┌──────────────┐             ┌──────────────┐
│ Own history  │             │ Own history  │
└───────┬──────┘             └───────┬──────┘
        └──────────────┬─────────────┘
                       ▼
                 Shared Repository
```

Their contexts are isolated, but their environment is not.

For read-only investigation, sharing a repository is generally acceptable. However, findings may become stale if another agent modifies the repository during exploration.

For implementation agents, shared write access can introduce conflicting changes.

Independent context windows do not guarantee independent execution environments or security isolation.

## 5. Context Inheritance

When creating a child agent, the harness must determine how much of the parent's context should be inherited.

There are three main approaches.

### 5.1 Fresh Context

The child receives its own role instructions, delegated objective, necessary trusted runtime information and relevant constraints. It does not inherit the entire parent conversation.

```text
Parent Context: 80K
         │
         ▼
   Delegation Brief
         │
         ▼
Child Context: 3K
         │
         ▼
Independent investigation
```

Fresh context provides stronger information isolation and reduces the chance of inheriting incorrect assumptions.

For independent investigations and code reviews, this is particularly useful.

The disadvantage is duplicated investigation. A child may need to discover information that the parent already knows.

### 5.2 Full Context Fork

The child receives a snapshot of the parent's existing context.

```text
Parent Context: 80K
          │
          ├─────────────────┐
          ▼                 ▼
    Parent continues     Child Context
                              80K
                               +
                         Delegated task
```

This avoids repeating earlier investigations and may allow prompt-cache reuse when the provider request prefix remains identical.

However, it also inherits irrelevant information, outdated observations and potentially incorrect conclusions.

Full forking requires careful handling of provider-specific continuation state and mutable session data.

### 5.3 Selective Inheritance

The child receives only relevant information selected from the parent context.

```text
Parent Context: 80K
          │
          ▼
    Select relevant information
          │
          ▼
┌────────────────────────────┐
│ Task objective             │
│ Relevant constraints       │
│ Known evidence             │
│ Important file paths       │
│ Expected deliverables      │
└────────────────────────────┘
Child Context: 8K
```

Selective inheritance balances investigation efficiency and context isolation but introduces additional context-selection complexity.

| Property | Fresh | Full fork | Selective |
|---|---|---|---|
| Initial context size | Small | Large | Moderate |
| Independent reasoning | Strong | More influenced by parent | Moderate to strong |
| Investigation duplication | Higher | Lower | Potentially low |
| Context pollution | Lower | Higher | Moderate |
| Prompt-cache reuse | Potentially lower | Potentially higher | Depends |
| Implementation complexity | Low | Moderate | Higher |

For GoCode, fresh context should be the default for Explore agents. The parent can supply the necessary information through a delegation brief.

Full context forking and automatic selective inheritance can be introduced later if necessary.

## 6. Fresh Context and Independent Reasoning

One advantage of fresh context is reducing correlated errors.

Suppose the main agent incorrectly concludes that a payment duplication bug is caused by Redis.

If a reviewer inherits the complete investigation, it may become anchored to that conclusion.

```text
Full fork:

Main Agent: Redis is the suspected cause.
                  │
                  ▼
Reviewer inherits the same investigation
                  │
                  ▼
May continue following the wrong hypothesis
```

A fresh investigation allows another agent to approach the problem independently.

```text
Fresh context:

Main Agent: Investigate payment duplication.
                  │
                  ▼
Reviewer explores independently
                  │
                  ▼
Discovers a database retry problem
```

Fresh context may have lower cache efficiency, but independent reasoning can improve investigation quality.

This does not guarantee that a second agent will be correct. It simply reduces the amount of inherited information that could bias the investigation.

## 7. Subagents as Intelligent Context Filters

Traditional retrieval tools return information directly.

| Retrieval mechanism | Result |
|---|---|
| Grep | Matching text |
| Read | Actual file contents |
| Semantic search | Semantically relevant content |
| CodeGraph | Structural relationships |
| Explore agent | Investigated and synthesized findings |

An Explore agent can perform several retrieval operations, analyze the information and decide what is important before returning it to the main agent.

```text
Traditional retrieval:

Main Agent
    │
    ├── Search repository
    ├── Read file A
    ├── Read file B
    ├── Read file C
    ├── Read 30 additional files
    └── Analyze all results

Subagent retrieval:

Main Agent
    │
    ▼
Explore Agent
    ├── Search repository
    ├── Read relevant files
    ├── Trace execution flow
    ├── Investigate hypotheses
    └── Return concise findings
                │
                ▼
           Main Agent
         Verify key evidence
```

Subagents act as semantic context filters before detailed investigation results enter the main context.

This differs from compaction, which reduces information after it has already been admitted.

The main agent should still verify important findings against actual source code. This does not defeat the purpose of delegation because the main agent only needs to investigate selected evidence instead of exploring the entire repository.

Explore broadly, report selectively, verify independently.

## 8. Delegation Contract and Handoff

A poorly defined delegation such as "explore the repository" can result in unnecessary investigation and high resource consumption.

A good delegation should identify the objective, relevant scope, constraints, expected deliverables and resource limits.

```yaml
objective: Investigate cancellation propagation

scope:
  - internal/agent/
  - internal/executor/
  - internal/tui/

constraints:
  - Read-only investigation
  - Do not modify files

deliverables:
  - Cancellation execution flow
  - Relevant file paths and line numbers
  - Potential failure scenarios
  - Supporting evidence

budget:
  max_tool_calls: 30
  max_result_tokens: 3000
```

An Explore agent should return a high-level report, not its complete investigation history.

```markdown
## Objective
Investigate cancellation propagation.

## Findings
Cancellation is initiated by the TUI and propagated
through the agent execution context.

## Evidence
- internal/agent/loop.go:120-145
- internal/executor/process.go:42-68

## Potential issue
Windows child-process termination requires verification.

## Limitations
Windows behavior was not tested.

## Detailed investigation
session://explore-001
```

The report should clearly distinguish established findings, hypotheses and limitations.

```text
Explore Agent Context
┌────────────────────────────┐
│ Search results         15K │
│ Source code            30K │
│ Failed hypotheses      10K │
│ Investigation           8K │
│ Other results           7K │
├────────────────────────────┤
│ Total                  70K │
└──────────────┬─────────────┘
               ▼
        Synthesize findings
               │
               ▼
          Report: 3.5K
               │
               ▼
           Main Agent
```

Returning a 40K-token report would undermine much of the benefit of context isolation. The harness should provide a configurable result budget and preserve detailed investigation records externally.

When more evidence is needed, the main agent can retrieve selected information from the child session.

## 9. Who Should Decide When to Spawn a Subagent?

There are two possible approaches.

| Approach | Decision maker | Characteristics |
|---|---|---|
| Harness-driven delegation | Hardcoded rules | Predictable but inflexible |
| LLM-driven delegation | Model | Flexible but requires enforcement |

A hardcoded rule might spawn a subagent whenever a task involves more than ten files. However, renaming a variable across fifty files may be simpler than investigating a concurrency bug across three files.

Task complexity cannot be reliably determined by a single deterministic heuristic.

GoCode should expose spawn_agent as a tool and allow the LLM to decide when delegation is useful.

```text
User Task
    │
    ▼
Main LLM assesses complexity
    │
    ├── Work directly
    │
    └── Request spawn_agent
                │
                ▼
          Agent Manager
                │
       Validate permissions
       Validate resources
                │
                ▼
            Child Agent
```

The model should have autonomy over semantic decisions, including task decomposition, retrieval strategy and resource planning.

The harness should enforce deterministic constraints such as permission boundaries, resource limits and lifecycle correctness.

The LLM decides whether to delegate; the runtime decides whether delegation can actually be executed.

## 10. Agent Orchestration Patterns

### 10.1 Orchestrator-Worker

The main agent delegates independent tasks and synthesizes worker results.

```text
              Main Agent
                   │
      ┌────────────┼────────────┐
      ▼            ▼            ▼
   Worker A     Worker B     Worker C
      └────────────┼────────────┘
                   ▼
              Main Agent
```

This is the simplest useful multi-agent architecture and a suitable starting point for GoCode.

### 10.2 Sequential Pipeline

Different agents perform specialized stages of a task.

```text
Explore → Plan → Implement → Review
```

This provides separation of responsibilities, but every handoff can introduce information loss. It may also be unnecessary when one agent can perform all stages effectively.

### 10.3 Agent Teams

Agents communicate directly with each other and coordinate through shared tasks.

```text
              Team Leader
                   │
              Shared Tasks
                   │
      Agent A ◄──► Agent B ◄──► Agent C
```

This supports more complex collaboration but introduces additional communication, scheduling, synchronization and resource-management requirements.

| Pattern | Suitable workload | Complexity |
|---|---|---|
| Orchestrator-worker | Independent investigations | Low |
| Sequential pipeline | Specialized processing stages | Medium |
| Agent teams | Interdependent collaborative tasks | High |

GoCode should begin with orchestrator-worker architecture rather than implementing a general-purpose agent team platform immediately.

## 11. More Agents Does Not Automatically Mean Better Results

Multi-agent systems are particularly useful when tasks can be decomposed into independent investigations.

They may perform worse when tasks require sequential decisions, closely shared state or frequent synchronization.

| Task | Subagents useful? |
|---|---|
| Fix a typo | No |
| Locate a known function | Usually no |
| Investigate an unfamiliar repository | Often useful |
| Review security and performance independently | Often useful |
| Investigate competing bug hypotheses | Often useful |
| Refactor a tightly coupled module | Not necessarily |
| Implement independent modules | Potentially |
| Independently review a completed implementation | Potentially |

Anthropic's multi-agent research demonstrated substantial improvements on its internal research evaluation, but also significantly higher token consumption.

Google's research on scaling agent systems similarly found that multi-agent coordination benefited certain parallelizable tasks while harming some sequential workloads.

These findings should not be treated as universal coding-agent performance guarantees.

Task decomposability matters more than the number of agents.

## 12. Per-Agent Context Budget vs. Shared Task Budget

Context capacity and cumulative token consumption are different resources.

A main agent and three child agents may each have a 128K context window. However, this does not create a single 512K context window.

Each model request remains subject to its own context capacity.

Furthermore, every inference request consumes resources. An agent using a 20K context across ten requests may consume considerably more than 20K cumulative tokens.

| Budget type | Purpose |
|---|---|
| Context budget | Prevent individual request overflow |
| Cumulative token budget | Limit total task consumption |
| Monetary budget | Control actual or conservatively estimated cost |
| Tool-call budget | Prevent excessive exploration |
| Time budget | Limit execution duration |
| Concurrency limit | Control simultaneous agent executions |
| Spawn depth | Prevent recursive delegation explosion |
| Result budget | Protect parent context |

Context compaction does not directly solve cumulative resource consumption. Even if every agent has a compact context, their combined requests may still exceed the user's authorized budget.

## 13. Shared Resource Management

Imagine three agents each request 50K cumulative tokens, while the entire task has only 60K remaining.

```text
Root Task Budget: 60K
        │
        ├── Agent A requests 50K
        ├── Agent B requests 50K
        └── Agent C requests 50K

Total requested: 150K
```

Allowing each agent to independently check the shared balance introduces a resource allocation race condition.

The solution is a shared resource manager with atomic reservations.

### Static Allocation

```text
Root Budget: 60K
        │
        ├── Agent A: 20K
        ├── Agent B: 20K
        └── Agent C: 20K
```

Static allocation is simple and predictable, but unused resources may be wasted.

### Dynamic Allocation

Unused reservations can be released and redistributed according to the authorized task budget.

| Agent | Reserved | Actual usage | Released |
|---|---:|---:|---:|
| A | 20K | 12K | 8K |
| B | 15K | 10K | 5K |
| C | 25K | 18K | 7K |
| Total | 60K | 40K | 20K |

The resource manager can allow another agent to consume the remaining 20K, subject to its allocation policy.

```text
Prepare model request
          │
          ▼
Estimate resource consumption
          │
          ▼
Reserve shared budget atomically
          │
     ┌────┴────┐
     ▼         ▼
  Granted     Denied
     │         │
 Call LLM     Wait / Reduce / Stop
     │
     ▼
Record actual usage
     │
     ▼
Release unused reservation
```

The model can request additional resources, but the resource manager owns the final allocation.

Conservative token estimates and enforceable generation limits are necessary because actual consumption may differ from estimated consumption.

The context engine determines whether an individual request fits the model. The resource manager determines whether the task can afford that request.

## 14. Permission Inheritance

Subagents must not provide a path for bypassing the runtime permission gate.

Imagine the main agent is running in read-only mode but attempts to spawn an implementation agent with editing capabilities.

The child should not be allowed to gain additional permissions simply because it has a different role.

```text
          Canonical Runtime Policy
                     │
                     ▼
               Main Agent Scope
                     │
                     ▼
              Child Role Restrictions
                     │
                     ▼
             Effective Permissions
```

The proposed permission relationship is:

Effective Child Permissions =
Runtime Policy ∩ Parent Scope ∩ Child Role Restrictions

All agents should use the same authoritative permission gate. Individual agents can have different effective scopes without introducing independently authoritative permission systems.

For example:

| Capability | Main agent | Explore agent |
|---|---|---|
| Read files | Allowed | Allowed |
| Search repository | Allowed | Allowed |
| Edit files | Policy-controlled | Denied |
| Shell execution | Policy-controlled | Denied initially |
| Spawn child agents | Policy-controlled | Denied initially |
| Modify persistent memory | Policy-controlled | Denied initially |

Removing an edit tool is insufficient if the child can still execute arbitrary shell commands that modify files.

Actual capability enforcement must happen at the trusted execution boundary.

## 15. Workspace Isolation

When multiple implementation agents modify the same repository, independent contexts alone cannot prevent write conflicts.

File-level locking can serialize modifications, but may introduce waiting, contention and deadlocks when multiple locks are acquired inconsistently.

Git worktrees provide separate working directories for independent branches.

```text
                Main Repository
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
      Worktree A                Worktree B
       Branch A                  Branch B
          │                         │
   Token Accounting             Compaction
          │                         │
          └────────────┬────────────┘
                       ▼
                 Integration
                       │
               Resolve conflicts
                       │
                    Test
```

| Approach | Advantages | Limitations |
|---|---|---|
| Shared read-only workspace | Simple exploration | Findings can become stale |
| Shared writable workspace | No merge overhead | Concurrent modification conflicts |
| File locking | Prevents simultaneous writes | Contention and deadlocks |
| Git worktrees | Independent filesystem changes | Merge and semantic conflicts |
| Separate sandbox | Stronger environment isolation | Additional infrastructure |

Worktrees do not eliminate integration conflicts. They move conflict resolution from execution time to integration time.

For example, one agent may change an interface while another agent implements a feature against the original interface. Both branches may pass independently but fail when merged.

Git worktrees also do not provide security sandboxing or isolate external resources such as databases.

GoCode should use shared read-only workspaces for exploration and consider worktrees when introducing sufficiently independent implementation agents.

Strongly dependent tasks may still be better executed sequentially.

## 16. Agent Lifecycle and Hierarchical Cancellation

If the user cancels the root task, all descendant agents should receive cancellation signals.

```text
User presses Esc
        │
        ▼
Root Task Cancellation
        │
        ├── Main Agent
        │
        ├── Explore Agent A
        │
        └── Explore Agent B
                  │
                  ▼
            Running Bash Process
```

Go's context.Context provides a foundation for propagating cancellation through related execution instances.

```go
rootCtx, cancelRoot := context.WithCancel(ctx)
defer cancelRoot()

childCtx, cancelChild := context.WithCancel(rootCtx)
defer cancelChild()
```

However, context cancellation alone does not guarantee that external processes have terminated.

Provider requests, tool executors and process managers must cooperate with the cancellation lifecycle.

A reliable shutdown sequence should include cooperative cancellation, a bounded waiting period, escalation for owned processes where supported and persistence of the final known execution state.

The system should distinguish cancellation requested, cancelling, cancelled and unknown execution outcomes.

The TUI should remain responsive during shutdown.

Cancellation is not rollback. A cancelled operation may already have produced external side effects, which must be reconciled when necessary.

## 17. Proposed GoCode Multi-Agent Architecture

Managing multiple agent instances should not become a responsibility embedded inside the ordinary agent loop.

```text
                       TUI / CLI
                           │
                           ▼
                      Agent Manager
              Lifecycle / Scheduling / Delegation
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
      Agent Core       Agent Core       Agent Core
      Main Agent       Explore A        Explore B
          │                │                │
      Context A        Context B        Context C
      Session A        Session B        Session C
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                    Shared Services
        ┌───────────┬───────────┬─────────────┐
        ▼           ▼           ▼             ▼
    Permission    Resource     Tool         Memory
       Gate       Manager     Executor      Manager
```

| Component | Responsibility |
|---|---|
| Agent core | Execute one agent loop |
| Agent manager | Create, coordinate and terminate agent instances |
| Context engine | Manage active context per agent |
| Resource manager | Enforce shared resource limits |
| Permission gate | Enforce effective permissions |
| Session storage | Persist independent agent histories |
| Tool executor | Execute authorized operations |
| Memory manager | Manage persistent knowledge |

The main agent can request delegation through a tool, while the agent manager performs the actual orchestration.

Potential tool contracts include spawn_agent, get_agent_status, wait_agent and cancel_agent.

Additional capabilities such as send_agent_message, resume_agent and agent teams can be introduced later.

This design maintains high cohesion and low coupling while preserving a reusable canonical agent implementation.

## 18. Future Direction: Self-Improving Harnesses

As models become more capable, agents may be able to analyze and improve their own harness implementations.

For example, an agent could inspect execution traces and discover that unnecessary delegation increases cost or that oversized child reports reduce context efficiency.

```text
Execute tasks
      │
      ▼
Collect traces and metrics
      │
      ▼
Diagnose failure patterns
      │
      ▼
Propose harness improvements
      │
      ▼
Implement in isolated branch
      │
      ▼
Run controlled evaluations
      │
      ▼
Human review and approval
      │
      ▼
Improved harness
```

The agent should not be allowed to unilaterally modify its authoritative permissions or production execution boundaries.

A reliable evaluation system is necessary to determine whether self-proposed modifications genuinely improve the harness. This is discussed in Chapter 8.

## 19. GoCode Design Decisions

| Design area | Proposed decision |
|---|---|
| Delegation | LLM-driven through spawn_agent |
| Agent implementation | Reuse the canonical agent core |
| Agent runtime state | Independent per instance |
| Default Explore context | Fresh context with delegation brief |
| Context management | Independent per agent |
| Exploration | Restricted read-only investigation |
| Handoff | Concise findings with supporting evidence |
| Fact-checking | Selective verification by the main agent |
| Detailed evidence | Recoverable child session |
| Permission enforcement | Shared authoritative permission gate |
| Shared resource limits | Dynamic resource manager |
| Workspace isolation | Git worktrees where appropriate |
| Cancellation | Hierarchical and bounded |
| Agent orchestration | Separate agent manager |
| Recursive delegation | Disabled initially |
| Agent teams | Future enhancement |

## 20. Key Takeaways

- Subagents distribute investigation and reasoning workloads across independent context windows.
- Context isolation does not necessarily reduce total token consumption.
- Fresh context can reduce inherited assumptions and context pollution.
- Explore agents act as intelligent context filters.
- The main agent should verify important findings without repeating the entire investigation.
- Context capacity and cumulative resource consumption require separate management.
- Child agents must not bypass the authoritative permission gate.
- Git worktrees isolate file changes but do not eliminate integration conflicts.
- Agent lifecycle management should remain separate from the ordinary agent loop.
- The LLM should decide when delegation is useful, while the harness enforces deterministic constraints.

The purpose of multi-agent architecture is not to create as many agents as possible. It is to allocate context, reasoning and execution resources to the right workloads.

## References

- Anthropic — Effective Context Engineering for AI Agents
  https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- Anthropic — How We Built Our Multi-Agent Research System
  https://www.anthropic.com/research/multi-agent-research-system
- Claude Code — Subagents
  https://code.claude.com/docs/en/sub-agents
- Claude Code — Agent Teams
  https://code.claude.com/docs/en/agent-teams
- OpenCode — Agents
  https://opencode.ai/docs/agents
- Codex source code
  https://github.com/openai/codex
- Google Research — Towards a Science of Scaling Agent Systems
  https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/