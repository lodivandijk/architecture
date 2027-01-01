# Context manager

**In development · 1 January 2027**

Memory can hold an entire investigation. Each inference sees the information assembled for that call. The context manager must make selection observable so we can diagnose missing or misleading evidence.

## Agreed context composition

| Part | Owner | Contents |
|---|---|---|
| Fixed | Platform and parent | Instructions, skill, objective, acceptance criteria, authorised amendments, constraints and permitted tool definitions |
| Working | Executing agent | Latest [notebook](memory.md) and resolved active references |
| Recent | Harness | Recent complete exchanges, preserving paired calls and results |

A tool read enters recent history. Selecting the source in the notebook keeps it available after the exchange expires. The two-exchange window in the [walkthrough](../../blogs/what-the-agent-sees.md) is illustrative.

Engineer-managed selection is predictable but requires anticipation of each role's needs. Model-managed retrieval is flexible but depends on the model discovering what exists. Start by testing a small guaranteed core alongside model-selected material.

```mermaid
flowchart TB
    Goal[Skill, objective and acceptance criteria] --> Assembly[Context assembly]
    Policy[Constraints and permitted tools] --> Assembly
    State[Task state and recent exchanges] --> Assembly
    Notes[Notebook and selected references] --> Assembly
    Assembly --> Call[Model call]
    Call --> Retrieval[Memory and knowledge tools]
    Retrieval --> State
```

## Optional business knowledge

The context manager uses the same assembly path for a skill reference, an authorised business rule lookup or another tool result. It does not open a dedicated connection to a business context database. A skill can explain when to consult a catalogue and how to check the returned rule. The tool registry supplies the available operations.

Keep the source and revision with selected evidence. Distinguish an unavailable lookup from an empty result. If a current rule is essential, surface the gap when the available material cannot establish it. See [ADR-005](../decisions/ADR-005-tools-and-business-context.md).

## Assembly proposal

1. Resolve the [run snapshot](skills-and-assignments.md#resolving-a-run), current state and authorised tools. Keep skill recommendations distinct from callable tool definitions. Reserve space for a response and any required protocol messages.
2. Include the objective, acceptance criteria and constraints. Include the latest complete exchange and pending obligations. Handle a mandatory set that exceeds capacity explicitly.
3. Load the latest notebook and resolve each selection through the authorised read operation in the [tool registry](tools.md). Provide a searchable inventory of other material. Indicate omissions and truncation.
4. Record ordered references, revisions, selection policy and token counts alongside the call. Keep the original evidence retrievable within retention limits.

For example, 300 instruction tokens, 800 skill tokens, 300 objective tokens, 1,500 tool tokens, 2,000 notebook tokens, 2,000 recent exchange tokens and 4,000 evidence tokens give 10,900 input tokens. These figures illustrate allocation only.

## Resolution and capacity

Recheck access at assembly. Label each resolved block with source, ID and revision. If the source is unavailable, access has changed or the requested version cannot be served, surface that status and withhold the payload. Keep a required evidence check outstanding until resolved. Substituting a newer rule requires an explicit selection change.

Offer the agent a chance to consolidate notes before dropping old exchanges. Keep older history searchable. If mandatory input cannot fit even after compaction, report the capacity failure. The policy for choosing among oversized active references remains open.

## Optional resource policy

Begin with all discretionary limits unset. Platform, parent and run policies may later restrict input per call, total token usage, iterations, elapsed time, children or cost. An omitted or null field adds no restriction. Apply the tightest applicable ceiling and respect remaining shared budgets. Model capacity and protocol requirements always apply.

Measure composition, input and output tokens, latency, tool calls and available cost data from the first run. Distinguish direct usage from descendant totals. A repeated notebook contributes to each request. Track cached usage separately where reported.

## Experiment and open questions

Compare a notebook plus the latest exchange against longer history and automatic summarisation. Hold the task, model, evidence snapshot and total budget constant. Repeat trials. Measure answer accuracy, missed evidence, repeated calls, token cost and latency. Include an early correction that changes the final answer and a large result that cannot fit in one call.

What survives compaction? How does a run discover an earlier observation after its summary omits it? Which evidence must remain visible until completion?
