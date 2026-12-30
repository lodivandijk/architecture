# ADR-002 — Independent agent processes and immediate parent ownership

**Agreed for the first implementation · 29 December 2026**

## Context

[ADR-001](ADR-001-generic-agent.md) gives all roles one implementation. We need a deployment model that supports recursive delegation, independent execution and continuity while a child works.

## Decision

Run each active agent in an independent process using the same versioned Java, Spring Boot and Spring AI application. The platform starts the root agent. Every parent owns its immediate children through a deterministic Agent Manager inside its process. No hierarchy-wide manager is required.

Keep waiting parents alive by default. The listener handles routine events without invoking the model. Persist logical state, messages and results externally so a replacement process can resume the same assignment. Preserve both logical run ID and physical attempt ID in execution evidence.

## Alternatives and consequences

A shared JVM could reduce startup and connection overhead. Independent processes allow separate termination and reduce the impact of a process crash. They also consume memory and connections while waiting. Stopping idle parents would release those resources at the cost of repeated startup and restoration.

Measure startup to first model call, idle memory, connection count and resume latency before revisiting the default. Compare a short lookup with a longer build waiting for CI.

## Open infrastructure decisions

[ADR-003](ADR-003-runtime-distribution.md) settles packaging and on-demand bootstrap. Host selection, launch transport, supervision and event delivery remain implementation choices. A host supplies compute. The parent retains responsibility for the outcome. See [agent creation](../interactions/agent-creation.md) and [lifecycle](../components/lifecycle.md).
