# Context manager

**Exploratory · 26 December 2026**

Memory can hold an entire investigation. Each inference sees the information assembled for that call. The context manager must make selection observable so we can diagnose missing or misleading evidence.

## Proposed hybrid approach

Engineer-managed selection is predictable but requires anticipation of each role's needs. Model-managed retrieval is flexible but depends on the model discovering what exists. Start by testing a small guaranteed core alongside model-selected material.

```mermaid
flowchart TB
    Goal[Skill, objective and acceptance criteria] --> Assembly[Context assembly]
    Policy[Constraints and permitted tools] --> Assembly
    State[Task state and recent exchanges] --> Assembly
    Notes[Notebook and selected references] --> Assembly
    Assembly --> Call[Model call]
    Call --> Retrieval[Memory and knowledge tools]
    Retrieval --> Notes
```

## Assembly proposal

1. Resolve the effective definition, current state and authorised tools. Reserve space for a response and any required protocol messages.
2. Include the objective, acceptance criteria and constraints. Include the latest complete exchange and pending obligations. Handle a mandatory set that exceeds capacity explicitly.
3. Load a bounded notebook and selected, authorised evidence. Provide a searchable inventory of other material. Indicate omissions and truncation.
4. Record ordered references, revisions, selection policy and token counts alongside the call. Keep the original evidence retrievable within retention limits.

For example, 300 instruction tokens, 800 skill tokens, 300 objective tokens, 1,500 tool tokens, 2,000 notebook tokens, 2,000 recent exchange tokens and 4,000 evidence tokens give 10,900 input tokens. These figures illustrate allocation only.

## Candidate tools

The model could call context.inspect to see usage, context.include to request a reference for subsequent turns and context.release to relinquish it. A request to pin material remains subject to permissions and capacity. Test whether these operations justify their complexity.

## Experiment and open questions

Compare a notebook plus the latest exchange against longer history and automatic summarisation. Hold the task, model, evidence snapshot and total budget constant. Repeat trials. Measure answer accuracy, missed evidence, repeated calls, token cost and latency. Include an early correction that changes the final answer and a large result that cannot fit in one call.

How should the [notebook](memory.md) be structured? What survives compaction? How does a run discover an earlier observation after its summary omits it? Which evidence must remain visible until completion?
