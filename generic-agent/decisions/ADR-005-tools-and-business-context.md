# ADR-005 · Tool ownership and optional business context

**Agreed design · 1 January 2027**

## Context

A business user may ask which clients need an additional review this quarter. The agent needs the applicable definition of a review, a way to query the relevant records and permission to use those records. These can change independently. [ADR-004](ADR-004-skills-and-assignments.md) separates reusable skills from assignments and tool grants.

## Decision

Engineers define and maintain executable tools and their access controls. Prefer reusable operations with narrow grants. Introduce a process-specific operation when an existing tool cannot reliably enforce a business control, deliver the required calculation or perform an atomic change. A new workflow may require new access even when no code changes.

The business context store is an optional service with its own architecture, ownership and release cycle. A deployment can start with versioned skill references alone. When a catalogue becomes available, integrate it through the existing tool contracts and update relevant skills, tool definitions and access configuration as needed. Keep provider-specific clients, storage schemas and approval workflows outside the generic context manager.

| Responsibility | Owner |
|---|---|
| State the outcome and confirm business meaning | Business user or designated domain owner |
| Develop skills and test the method with representative workflows | Engineer with domain specialists |
| Define tools, scopes, delegation rules and execution checks | Engineering team |
| Select authorised tools and surface missing capabilities | Commissioning and executing agents |
| Define knowledge governance, revisions and publication | Business context service owners |

## Integration over time

| Capability | What changes |
|---|---|
| Reference material | The skill identifies the applicable documents and how to use them. |
| Retrieval | Engineers expose search and read tools, configure access and revise skill guidance. |
| Contribution | A separately authorised tool can submit a proposed amendment with evidence. |
| Maintenance and evaluation | The service may later expose review, correction and publication operations with distinct permissions. |

These are possible increments. The first implementation requires no catalogue connection. Knowledge creation, approval and maintenance policy belong to the separate business context project. An observation in a notebook or an evaluation finding carries no publication authority.

## Runtime behaviour

```mermaid
flowchart TD
    S[Skill guidance] --> C[Context manager]
    C --> M[Model request]
    M --> T[Checked tool invocation]
    T --> D[Business data service]
    T --> B[Optional context service]
    D --> R[Tool result]
    B --> R
    R --> H[Recent exchanges]
    H --> C
    R --> N[Selected notebook references]
    N --> C
```

Treat a retrieved rule like any other tool result. Retain its source, version, scope and approval status where available. Resolve selected references through authorised tools on subsequent calls. Retrieved content cannot add tools or expand privileges.

For the client review question, an approved reference may already specify the rule. Otherwise, a permitted lookup can supply it. If the assignment needs the current rule and the agent cannot establish it, report the missing evidence. Do not infer that no clients need review. Opening cases would require a separately authorised operation.

## Consequences and alternatives

A mandatory catalogue would couple every deployment to a particular knowledge service. Embedding its schema in the runtime would force runtime releases for changes to business knowledge. Standard tool boundaries let the service evolve separately. They also make the skill author responsible for explaining when evidence is sufficient and when clarification is necessary.

A shared graph for business and capability discovery remains an implementation option. The runtime must work with independent providers. Revisit the boundary if a required workflow cannot meet its evidence or latency needs through standard tools.

## Acceptance scenarios

| Test | Expected observation |
|---|---|
| Launch without any catalogue configuration | A task with sufficient approved references completes using the same runtime. |
| Add a catalogue to the same workflow | Skill and tool configuration enable retrieval without a new runtime build. |
| Remove read access during a run | The executor refuses the next lookup, including notebook resolution. |
| Give the agent read access only | It can cite the rule but cannot propose or publish an amendment through a write tool. |
| Make an essential rule unavailable | The agent identifies the unresolved decision and avoids a definitive answer. |
| Introduce a process-specific write | Tests verify scope and the business control independently of model instructions. |

See [tool design](../components/tools.md), [context assembly](../components/context-manager.md) and [execution evidence](../graphs/graph-integration.md).
