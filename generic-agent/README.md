# Generic agent

**In development · 2 January 2027**

How can one implementation support an ongoing conversation, a short investigation and a software build? Each run receives a definition, a place to work and a limited set of tools. Another agent can write that definition.

[Walk through a complete assignment](examples/client-review-lifecycle.md) from an uploaded client register to a weekly report, a user correction and a tested release proposal. The example includes seven Mermaid diagrams.

[Browse all 82 Mermaid diagrams](diagrams/README.md) by topic, including the design alternatives.

## Reading order

1. [Architecture](architecture.md) and [design principles](design-principles.md) explain the system and its influences.
2. [ADR-001](decisions/ADR-001-generic-agent.md) records the decision to share one implementation.
3. [ADR-004](decisions/ADR-004-skills-and-assignments.md) separates reusable skills and definitions from individual assignments. [Contracts and examples](components/skills-and-assignments.md) cover tool authority, persistence and interactive execution.
4. [Generic agent](components/generic-agent.md), [lifecycle](components/lifecycle.md) and [agent creation](interactions/agent-creation.md) describe how work starts, progresses and ends.
5. [Context manager](components/context-manager.md) and [memory](components/memory.md) explore what the model sees and what the agent retains.
6. [Data investigation](examples/data-investigation.md) follows one assignment. [Graph integration](graphs/graph-integration.md) shows how to evaluate it.
7. [ADR-005](decisions/ADR-005-tools-and-business-context.md) covers engineering ownership of tools and the optional business context service. [Tool design](components/tools.md) explains when a workflow calls for a new operation.
8. [Tool catalogue and progressive activation](components/tool-catalogue.md) describes publishing, discovery and the three expansion policies to test.
9. [ADR-006](decisions/ADR-006-execution-context-and-access.md) and the [execution context contract](components/execution-context.md) cover inherited identity, lazy credential bindings and user-owned storage.
10. [Context Harvester Agent](components/context-harvester.md) follows a correction from execution evidence to a reviewed business rule.

## How to evolve the design

Use stable, lower-case filenames with hyphens and relative links. Update the relevant component when its behaviour changes. Give a new responsibility its own page when it needs an independent contract or example. Document cross-agent behaviour under interactions. Record consequential choices, alternatives and review conditions in numbered decisions.

For each feature, capture purpose, behaviour, contracts, an example, failure handling, observable evidence, acceptance criteria and open questions where relevant. Update the reading order and affected diagrams together. Check links, Mermaid and JSON examples before one coherent Git commit per feature or design milestone. Git holds the revision history.

**Exploratory** means alternatives remain open. **In development** means the direction is established and details are evolving. **Agreed** means the design is ready to guide implementation. **Implemented** requires a reference to working software. Examples here illustrate design proposals.

## Current discussion

The [notebook](components/memory.md) controls which sources stay visible after recent history rolls off. Compare the [six-call walkthrough](../blogs/what-the-agent-sees.md) with the [external tools proposal](components/tools.md). The business context project can decide whether the two catalogues share a graph. Test parent-managed expansion first and compare it with fixed grants and policy-controlled expansion before choosing a default.

See [Connections and tool registries](components/connections.md) for a worked example of assigning tools to a child. [ADR-002](decisions/ADR-002-agent-processes.md) records the initial Java deployment and parent ownership model. [ADR-003](decisions/ADR-003-runtime-distribution.md) defines the single-JAR distribution. [Execution hosts](components/execution-hosts.md) covers Git configuration, launch options and recovery. Whether hosts preinstall the JAR or fetch an approved release on demand remains open.
