# Graph integration

**In development · 27 December 2026**

Apply the [v0.3 framework](../../agent_design_evaluation_framework_v0.3.md) incrementally. The first three graphs describe design intent. Runtime events supply the fourth. Evaluation independently checks observed behaviour against expectations.

| Graph | Investigation example |
|---|---|
| Specification | Classify each repeated identifier using the agreed current-record rule or report it unresolved |
| Architecture | Parent may commission a read-only investigator with an isolated Python tool |
| Data | Snapshot, rule version, query results and finding references with provenance |
| Execution | Actual delegation, model inputs, tool requests, observations and completion |

## Evidence for one call

```mermaid
flowchart LR
    Skill[Skill v1] --> Context[Context 3]
    Rule[Rule v3] --> Context
    Query[Query 2 result] --> Context
    Context --> Call[Model call 3]
    Call --> Request[Query 3 request]
    Request --> Result[Query 3 result]
    Result --> Next[Context 4]
```

A proposed event envelope carries event ID, run ID, parent run ID, causation ID, per-run sequence, timestamp, event type and authorised payload references. Record creation and start, context assembly, model request and response, tool request and result, child links, suspension, resumption and terminal outcomes. Include versions, usage, errors and omitted references where available. Store sensitive payloads under their own access and retention policies.

## Diagnosis

If the investigator labels every repeated ID a duplicate, check whether the rule existed at the selected snapshot, whether access was granted, whether the agent discovered and retrieved it, and whether the relevant passage reached the deciding call. Compare any summary with its source. If the rule was present, test interpretation and result validation separately.

Replaying context selection from fixed observations can isolate a retrieval regression. A change to the source query also needs a test from the source boundary. Compare repeated runs for variable model behaviour. See the [investigation](../examples/data-investigation.md).

## Tool and context evidence

Record the effective tool descriptions and contracts presented on each call, the notebook revision, requested selections and the ordered source versions actually included. Distinguish explicit reads from automatic resolution. Connect both to their result or omission reason.

For [external providers](../components/tools.md), record the logical provider, protocol revision, deployment version where available, contract and guide revisions or fingerprints, provider request ID and authorised result reference. Mark unavailable telemetry as unknown. Attribute costs once when a parent aggregates child usage. Compare a failed run with a passing run for changes in guidance, selection, software and business evidence independently.
