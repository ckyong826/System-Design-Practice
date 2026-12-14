# 

## 1. Introduction

In the previous chapters, we studied how to retrieve relevant information, manage context capacity and safely reduce context through pruning and compaction. However, reducing context introduces another problem: how can an agent remember important information after it has been removed from the active context?

Context engineering manages what the model needs to know now, while memory engineering manages what the model should be able to know later.

An LLM does not automatically remember everything from previous requests or sessions. The harness is responsible for preserving important information and making it available when needed. Without persistent memory, an agent may repeatedly investigate the same problems, forget previous architectural decisions or lose track of unfinished tasks.

```text
Without persistent memory:

Session A          Session B          Session C
 Learn              Relearn            Relearn
 Explore            Reexplore          Reexplore
 Implement          Implement          Implement

With persistent memory:

Session A          Session B          Session C
 Learn              Retrieve           Retrieve
 Explore            Continue           Continue
 Implement          Improve            Improve
    │                  │                  │
    └──────────────────┼──────────────────┘
                       ▼
                Persistent Memory
```

The objective of memory management is not to remember everything. It is to preserve useful information at the appropriate scope and retrieve it when relevant.

## 2. Different Types of Memory

Not all information should have the same lifetime or be stored in the same place. A temporary command failure, a project architecture decision and a user's long-term coding preference serve different purposes.

| Memory type | Responsibility | Lifetime | Possible storage |
|---|---|---|---|
| Active context | Information available to the current model request | Current inference | Runtime context |
| Session history | Conversation and execution records | Session retention period | JSONL |
| Task state | Requirements, progress and unfinished work | Until task completion | task.json |
| Project knowledge | Architectural findings and reusable discoveries | Until outdated | Project memory or documentation |
| Project instructions | Authoritative project development rules | Until explicitly changed | AGENTS.md |
| User preferences | Preferences applicable across sessions | Long-term | Global MEMORY.md |
| User instructions | Explicit rules applicable across projects | Until explicitly changed | Global AGENTS.md |

For example, a failed shell command should usually remain in session history, while an architectural decision explaining why the project uses a particular design pattern may be worth preserving across sessions.

The more general and reusable the information is, the longer its useful lifetime may be. However, scope and lifetime are separate properties. A project-specific rule can remain valid for years, whereas a global preference can change tomorrow.

## 3. Session History vs. Active Context

Session history and active context are two different concepts. The session history records previous conversations, tool calls, tool results and execution events. Active context is the selected information that the harness sends to the model.

A session may contain 500K tokens of historical information even when the model only supports a 128K context window. The harness does not need to send the entire session history to the model.

```text
Canonical Session History
500K tokens persisted on disk
┌──────────────────────────────────┐
│ Original user messages           │
│ Assistant responses              │
│ Tool calls and results           │
│ Compaction records               │
│ Provider continuation state      │
│ Execution events                 │
└─────────────────┬────────────────┘
                  ▼
           Context Projection
       Select / Retrieve / Reduce
                  ▼
┌──────────────────────────────────┐
│ Applicable instructions          │
│ Compaction summary               │
│ Current task state               │
│ Relevant recent conversation     │
└──────────────────────────────────┘
Active Context: 75K tokens
```

The active context is a derived projection of the canonical session history. The session history is optimized for persistence, auditability and recoverability, while the active context is optimized for relevance and model performance.

This is similar to the relationship between an event log and a materialized view in an event-driven system.

## 4. Append-Only Session Storage

When compaction occurs, the harness should not destructively rewrite the original session history. Instead, it should append a compaction record that describes how the active context was transformed.

Consider the following session:

```jsonl
{"id":1,"type":"user_message","content":"Refactor permission module"}
{"id":2,"type":"tool_call","name":"read","path":"permission.go"}
{"id":3,"type":"tool_result","call_id":2,"content":"..."}
{"id":4,"type":"assistant_message","content":"Found duplicated policy"}
{"id":5,"type":"compaction","covers_through":4,"summary":"User requested permission refactoring. Investigation identified duplicated policy."}
```

Instead of deleting records 1–4, the harness preserves them and uses the compaction record when constructing future model requests.

```text
Persisted history:

[E1][E2][E3][E4][C1][E6][E7][E8]
 └─────────────┘
    Compacted

Active context:

[Summary C1][E6][E7][E8]
```

This provides several benefits:

- Auditability: inspect what actually happened during the session.
- Recoverability: retrieve original evidence removed from active context.
- Debugging: investigate whether compaction caused information loss.
- Continuity: reconstruct the active context after restarting the harness.
- Evaluation: compare the original information with the compacted representation.

Compaction boundaries must preserve required tool-call/result relationships and provider-specific continuation dependencies. Preserving the original records does not automatically guarantee that every reduced projection is valid.

GoCode should retain its append-only JSONL approach and introduce explicit compaction records rather than replacing historical messages. User-authorized deletion and retention policies should still be supported.

## 5. Compaction, Checkpointing and Replay

These mechanisms solve different problems and should not be confused.

| Mechanism | Purpose |
|---|---|
| Persistence | Prevent information from disappearing when the process terminates |
| Compaction | Reduce information sent to the model |
| Checkpointing | Reduce the amount of work required to reconstruct state |
| Replay | Reconstruct state from previously recorded events |
| Projection | Build the current usable representation of historical state |

For example, a session might contain thousands of historical events. Instead of replaying every event whenever the user resumes a session, the harness can restore a checkpoint and process subsequent events.

```text
[E1] ─── [E2] ─── ... ─── [E5000] ─── [E5001] ─── [E5002]
                              │
                              ▼
                         Checkpoint
                              │
                              └──── Replay subsequent events
```

A checkpoint may contain the current projected context, task state references and other reconstruction metadata. It is not necessarily a summary.

Codex and Pi provide useful examples of reconstructing active session state from persisted records and compaction entries.

For GoCode, reliable reconstruction should be implemented first. Checkpoint optimization can be introduced later if replaying large sessions becomes expensive.

## 6. Task State Should Be Independent of Conversation

Semantic compaction inevitably introduces some risk of information loss. Therefore, important task state should not depend exclusively on the conversation or a generated summary.

Imagine an agent is implementing ten features. After compaction, the agent remembers all ten requirements but forgets which five features have already been completed.

This is primarily a task-state architecture problem, not simply a compaction problem.

A conversation summary describes what happened. Task state describes where the agent currently is.

```json
{
  "objective": "Implement payment processing",
  "constraints": [
    "Do not introduce external dependencies",
    "Preserve Windows compatibility"
  ],
  "tasks": [
    {
      "id": "T1",
      "description": "Implement payment validation",
      "status": "verified"
    },
    {
      "id": "T2",
      "description": "Implement transaction persistence",
      "status": "completed"
    },
    {
      "id": "T3",
      "description": "Implement retry mechanism",
      "status": "in_progress"
    },
    {
      "id": "T4",
      "description": "Write integration tests",
      "status": "pending"
    }
  ]
}
```

Task state should survive multiple compactions independently.

```text
Conversation context:
120K → Compact → 40K → Grow → 110K → Compact → 35K

Persistent task state:
10 requirements / 7 completed / 3 pending
```

Important task requirements, user constraints, implementation progress and major decisions should be preserved outside the lossy conversation projection.

Anthropic's research on long-running agents demonstrates a similar approach using feature lists, progress files, Git history and environment initialization scripts.

Manus also describes maintaining a todo.md file as external memory and repeatedly referring to it during long-running tasks.

GoCode could expose task-management tools such as create_task, update_task and list_tasks. The model decides how to organize its work, while the harness persists and validates task-state changes.

However, external task state is not automatically visible to the model. The context engine must retrieve or inject the relevant information when necessary.

Persistence guarantees availability; retrieval makes information useful.

## 7. Session Resume vs. Execution Recovery

Restoring the conversation does not guarantee that the agent can safely resume execution.

Consider the following scenario:

```text
Agent requests database migration
                 │
                 ▼
Migration executes successfully
                 │
                 X  Harness crashes
                 │
Tool result was not persisted
```

When the harness resumes, it discovers a tool call without a recorded result. It cannot assume that the operation failed.

Automatically retrying the migration could duplicate side effects or corrupt the database.

Making every possible tool operation idempotent is unrealistic. Arbitrary shell commands, deployments, file changes and external API operations may not be safe to repeat.

The harness should distinguish between the following execution states:

| State | Meaning |
|---|---|
| Pending | Requested but not started |
| Running | Execution has started |
| Completed | Result was recorded successfully |
| Failed | Failure is known |
| Cancelled | Execution has stopped following cancellation |
| Unknown | Actual outcome cannot be established |

A safer recovery flow is:

```text
Persist execution started
          │
          ▼
     Execute tool
          │
          X Crash
          │
          ▼
     Resume session
          │
          ▼
    Outcome UNKNOWN
          │
          ▼
 Observe actual environment
          │
    ┌─────┼─────────────┐
    ▼     ▼             ▼
 Applied  Not applied   Uncertain
    │     │             │
 Record   Retry if      Investigate or
 outcome  authorized    ask user
```

The model can inspect the environment to reconcile uncertain execution outcomes. The harness should enforce the execution policy and avoid blindly replaying side-effecting operations.

Three important concepts are involved:

- Idempotency: repeated execution does not produce additional unwanted effects.
- Reconciliation: compare recorded state with actual environmental state.
- Persistence: preserve evidence of what was attempted and what is known.

## 8. Long-Term Memory and Progressive Disclosure

Long-term memory preserves useful knowledge across sessions. However, automatically loading every historical memory would introduce the same context pollution problems discussed in earlier chapters.

Claude Code provides an example of filesystem-based memory with a concise MEMORY.md entrypoint and separate topic files.

A similar design could be used in GoCode:

```text
Project Memory
├── MEMORY.md
├── architecture.md
├── debugging.md
├── testing.md
└── provider-conventions.md
```

The entrypoint contains a concise description of available knowledge:

```markdown
# Project Memory

## Architecture
Provider-specific protocols belong in adapters.
See architecture.md.

## Testing
Integration tests require PostgreSQL.
See testing.md for the environment configuration.

## Debugging
Cancellation issues may involve child-process ownership.
See debugging.md for investigation procedures.
```

The harness can expose the memory entrypoint and allow the model to retrieve detailed information on demand.

This is progressive disclosure: initially provide enough information to discover relevant resources, then load additional details only when needed.

GoCode does not necessarily need a vector database for memory management. Markdown, JSON and existing read/search tools may be sufficient for the initial implementation.

| Storage approach | Advantages | Limitations |
|---|---|---|
| Markdown | Simple, editable and human-readable | Requires organization |
| JSON | Structured and easy to validate | Less convenient for prose |
| SQLite | Transactions and efficient queries | Additional complexity |
| Full-text search | Efficient keyword retrieval | Limited semantic understanding |
| Vector database | Semantic retrieval across large memory collections | Embedding cost, indexing and freshness problems |

More complex retrieval infrastructure should only be introduced when evaluations demonstrate that simpler mechanisms are insufficient.

## 9. Memory Should Preserve Evidence, Not Unverified Assumptions

A dangerous memory system stores the model's conclusions as unquestionable facts.

For example:

Bad memory:

> The cancellation bug is caused by a race condition.

This may be incorrect, outdated or based on an incomplete investigation.

Better memory:

> Intermittent cancellation failures were observed. A possible cause is a race condition in child-process termination. Inspect the execution module, reproduce the failure and run relevant regression tests before confirming the root cause.

The second memory describes the investigation process and helps future agents verify the result independently.

A useful memory record may contain:

```yaml
topic: Cancellation investigation
scope: project
status: unverified_hypothesis

observation:
  Intermittent cancellation failures were observed.

hypothesis:
  Child-process termination may contain a race condition.

evidence:
  - TestSessionCancellation failed intermittently.

verification:
  - Inspect process ownership.
  - Run tests with the race detector.
  - Compare with the current implementation.
```

Verified facts can also be stored when supported by evidence. For example, a memory can identify the commit, regression test or architectural decision that established a particular fact.

The important distinction is between verified knowledge, historical observations and unverified hypotheses.

Memory should accelerate verification, not eliminate verification.

## 10. Memory Authority and Single Source of Truth

Memory should not override authoritative instructions, current source code or trusted runtime policy.

Consider the following conflict:

```text
MEMORY.md:
GoCode uses byte-based token accounting.

AGENTS.md:
Use provider-aware token accounting.

Current source code:
Implements provider-aware token accounting.
```

The old memory is outdated. The agent should rely on the current source code when determining implementation behavior.

Different information types have different authoritative sources.

| Information | Authoritative source |
|---|---|
| Actual implementation behavior | Source code and verified runtime evidence |
| Project rules | Applicable AGENTS.md instructions |
| Permission authorization | Runtime permission gate |
| User preferences | Latest explicit user guidance |
| Task progress | Persistent task state and verification evidence |
| Historical discoveries | Memory, subject to reconciliation |

AGENTS.md and MEMORY.md have different responsibilities. AGENTS.md contains instructions, while MEMORY.md records learned knowledge and preferences.

An automatically generated memory should not silently become an authoritative project rule.

If a conflict cannot be resolved through source code, applicable instructions or existing evidence, the agent should ask the user for clarification.

## 11. Memory Scope

Memory should be stored according to where the information applies.

```text
User Scope
├── Global AGENTS.md
├── User MEMORY.md
│
├── Project A
│   ├── AGENTS.md
│   ├── Project Memory
│   └── Sessions
│       ├── Conversation History
│       └── Task State
│
└── Project B
    ├── AGENTS.md
    ├── Project Memory
    └── Sessions
```

Examples:

| User instruction | Appropriate scope |
|---|---|
| Do not write integration tests for this task | Task state and session |
| Do not write integration tests in GoCode | Project AGENTS.md |
| Prefer unit tests before integration tests across all projects | Global user instructions or preferences |
| Remember how we investigated a specific bug | Project memory |
| Remember my preferred explanation style | User memory |

A project AGENTS.md file cannot represent a preference intended to apply across every future project. Such information belongs at the global user scope.

Temporary task instructions should remain recoverable across compaction without unnecessarily becoming permanent project rules.

## 12. Memory Lifecycle Management

A memory system needs more than read and write operations. It must handle freshness, conflicts and invalidation.

```text
Capture useful information
             │
             ▼
 Determine scope and authority
             │
             ▼
     Validate evidence
             │
             ▼
        Store memory
             │
             ▼
      Retrieve when relevant
             │
             ▼
 Reconcile with current evidence
             │
      ┌──────┴──────┐
      ▼             ▼
 Still valid      Outdated
      │             │
      ▼             ▼
 Use memory      Update / Invalidate
```

Not every observation should become long-term memory. Otherwise, the memory system will accumulate irrelevant, contradictory and outdated information.

The memory manager should support capturing, retrieving, updating and invalidating knowledge. It should preserve provenance where appropriate so future agents can establish how a conclusion was obtained.

The model can participate in deciding what is worth remembering, while the harness enforces storage scope, authorization and persistence requirements.

## 13. Session Branching and Rollback

Some harnesses, such as Pi, represent session history as a tree. This allows users to explore alternative approaches without deleting previous conversation branches.

```text
Original task
     │
Investigation
     │
Design decision
     │
     ├── Approach A
     │       └── Tests fail
     │
     └── Approach B
             └── Tests pass
```

The active context is reconstructed from the selected branch.

However, rolling back the conversation does not automatically roll back the external environment. Files modified by Approach A may still exist when the conversation switches to Approach B.

Conversation rollback, workspace rollback, task-state rollback and external-operation rollback are different responsibilities.

For GoCode, reliable session recovery should take priority over advanced branching functionality.

## 14. Proposed GoCode Memory Architecture

```text
                      Agent Core
                           │
                           ▼
                     Context Engine
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   Session Storage    Task Manager      Memory Manager
         │                 │                 │
         ▼                 ▼                 ▼
   JSONL History       Task State       Scoped Memory
                                             │
                                      ┌──────┴──────┐
                                      ▼             ▼
                                   Project         User

         └─────────────────┬─────────────────┘
                           ▼
                   Context Projection
                           │
                   Budget and Reduction
                           │
                           ▼
                    Provider Adapter
                           │
                           ▼
                          LLM
```

Each component should have clear ownership.

| Component | Responsibility |
|---|---|
| Session storage | Preserve historical conversations and execution records |
| Task manager | Maintain task requirements and progress |
| Memory manager | Manage persistent knowledge and its lifecycle |
| Context engine | Select, retrieve and reduce active context |
| Provider adapter | Interpret provider-specific continuation state |
| Permission gate | Enforce authorized operations |

Memory management should be a separate architectural responsibility rather than being entirely embedded inside the context engine.

The context engine should not need to understand whether memory is stored in Markdown, SQLite or a vector database. Similarly, the memory manager should not need to understand the current model's context-window size.

This supports high cohesion, low coupling, locality of change and clear ownership of state.

Separate responsibilities do not necessarily require separate Go packages immediately.

## 15. GoCode Design Decisions

| Design area | Proposed decision |
|---|---|
| Session persistence | Append-only JSONL |
| Compaction persistence | Append explicit compaction records |
| Active context | Derived projection of session history |
| Task state | Persistent structured task state |
| Important decisions | External recoverable documentation |
| Project rules | Scoped AGENTS.md |
| User preferences | Global user memory |
| Memory retrieval | Progressive disclosure and on-demand retrieval |
| Memory verification | Current evidence and authoritative sources |
| Memory architecture | Independent management responsibility |
| Crash recovery | Execution journal and reconciliation |
| Vector database | Not required initially |
| Session branching | Future enhancement |

## 16. Key Takeaways

- Session history and active model context are separate resources.
- Compaction should transform the active projection without destructively rewriting original history.
- Important task state should survive independently of semantic compaction.
- Different types of information require different storage scopes and lifetimes.
- Memory should preserve evidence, verification procedures and useful knowledge.
- Current source code and applicable instructions remain authoritative.
- Session recovery must reconcile uncertain side effects instead of blindly replaying tools.
- Memory management should remain loosely coupled to the context engine.

The ultimate purpose of memory is continuity, not unlimited accumulation of information.

## References

- Anthropic — Effective Harnesses for Long-Running Agents
  https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
- Claude Code — Memory
  https://code.claude.com/docs/en/memory
- Manus — Context Engineering for AI Agents
  https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
- OpenAI — Unrolling the Codex Agent Loop
  https://openai.com/index/unrolling-the-codex-agent-loop/
- Codex source code
  https://github.com/openai/codex
- Pi source code
  https://github.com/badlogic/pi-mono