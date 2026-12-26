# ADR-001 — A single generic agent implementation

**Agreed · 26 December 2026**

## Context

A conversational agent, a short data investigation and a build have different lifetimes, knowledge and permissions. All need to call a model, act through tools and return evidence.

## Decision

Use one generic implementation for every role, including the User Agent. Supply a definition at instantiation. The platform creates the initial agent. Permitted agents can compose child definitions dynamically. Resolve capabilities before execution and check each use. Keep a versioned snapshot of the effective definition for each run.

## Alternatives considered

Dedicated applications per role give each team local control but duplicate lifecycle and evidence handling. Generating an application for every assignment allows arbitrary customisation but adds a build and verification step to routine delegation. Both remain possible for work that produces reusable software.

## Consequences

Shared lifecycle, context interfaces and events make runs comparable. A defect in the shared loop can affect every role, so evaluate changes against several representative roles. Tool implementations can use different languages. A common implementation permits multiple hosts and isolated workers.

## Review conditions

Revisit if a workload needs execution semantics or isolation that the common runtime and its tools cannot provide. See the [architecture](../architecture.md).
