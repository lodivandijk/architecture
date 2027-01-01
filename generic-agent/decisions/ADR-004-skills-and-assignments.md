# ADR-004 · Skills, definitions and assignments

**Agreed design · 1 January 2027**

## Context

A discovery role can investigate many workbooks. Its investigation method, the user's question and the access available on a particular host change independently. [ADR-001](ADR-001-generic-agent.md) established one runtime for all roles. This decision clarifies what the runtime snapshots when commissioning a run.

## Decision

Maintain three principal artefacts. Keep execution settings embedded in the definition for the first implementation.

| Artefact | Contents | Ownership and lifetime |
|---|---|---|
| Skill | Versioned specialist guidance, reference material, schemas and evaluation criteria | A skill author maintains a reusable package independently of the JAR. |
| Agent definition | Role, direction, selected skill versions and embedded execution settings | An engineer or commissioning agent can create it. Reuse a published version or retain a dynamically composed definition with its run. |
| Assignment | Objective, inputs, deliverables and acceptance criteria for one piece of work | A user, application or parent commissions it. Persist its identity and revisions across attempts. |

A skill may describe specialist tools. It cannot grant, deny or delegate access. Engineers define capabilities and enforce permissions through tools and their executors. The commissioning agent chooses a subset of its delegable capabilities for each child. Root launches use the platform's configured authority. Apply the same checks to persistence.

A logical agent instance takes one assignment. Its process can exit and resume from a checkpoint. The User Agent uses the same mechanism. Its trigger, conversation binding and interface distinguish an interactive run. A session may span many completed assignments without sharing their permissions.

Capture the resolved configuration and actual grants as evidence for each run. This snapshot is runtime output and requires no separately administered profile. See [contracts and examples](../components/skills-and-assignments.md).

## Alternatives and consequences

- A separate execution profile catalogue would reduce duplication but introduce another version, lookup and deployment dependency. Defer until multiple definitions share settings that need an independent release cycle or environment owners require separate promotion.
- If that need arises, resolve a versioned profile reference into the same execution block. Preserve inline settings and previously recorded runs. Profile selection must never expand tool access.
- Avoid bundling executable tools in skills. Independent tool releases can change compatibility, so validate contracts and record the actual versions selected.
- A special long-running User Agent would duplicate lifecycle and recovery behaviour. The existing launcher can restore conversation state when the next message arrives.

## Verification

Run the [acceptance scenarios](../components/skills-and-assignments.md#acceptance-scenarios) against one runtime. Revisit this decision if profile duplication or incompatible skill contracts become recurring operational problems.
