# ADR-003 — Independently executable agent runtime and distribution

**Agreed · 30 December 2026**

## Context

[ADR-002](ADR-002-agent-processes.md) gives each agent an independent process and assigns child management to its immediate parent. We want to commission work on a compatible host even when there are zero agent processes running.

## Decision

Distribute the generic agent framework as a single, versioned, executable JAR containing its application dependencies. Given a compatible Java runtime, an agent definition, configuration, authorised credentials and access to persistent storage and required providers, it must be able to carry out its assignment independently.

The same release supports root and child roles. An external trigger starts the root. Each parent uses its own Agent Manager and an approved launch mechanism to start children. The framework requires no permanent host runner, central scheduler or process polling storage for assignments.

A parent can remain running while its children work. Its listener handles routine events without model calls. All agent processes may exit between assignments. Storage, model endpoints, tools and ordinary infrastructure services have their own lifetimes.

## Alternatives and consequences

A resident worker could amortise startup cost but would require hosts to maintain a running agent service between assignments. Independent launch incurs JVM startup and connection setup for each process. Measure that overhead and retain the process during ordinary waits.

Record the JAR release and digest, configuration revision, effective definition, skill revision, tool contracts, model identifier and relevant knowledge versions in execution evidence where available. This lets investigators distinguish runtime changes from changes in the inputs.

## Acceptance test

On a newly provisioned compatible host, start with zero agent services. Supply the release, configuration and authorised access. Launch a root, commission a child, collect its result and verify that both processes can exit. Confirm the result and parent-child history remain retrievable from a fresh invocation. Repeat with an interrupted parent and verify that recovery consumes the existing child result once.

See [execution hosts](../components/execution-hosts.md) for examples and open distribution choices.
