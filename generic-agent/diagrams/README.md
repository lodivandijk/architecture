# Generic agent diagrams

This collection follows the design discussion, including alternatives. For the agreed architecture see [process ownership](../decisions/ADR-002-agent-processes.md) and [runtime distribution](../decisions/ADR-003-runtime-distribution.md). Each heading links to a GitHub Mermaid preview. Open the Markdown source to copy a diagram.

## [Generic agent and execution](generic-agent-and-execution.md)

- [The generic agent](generic-agent-and-execution.md#the-generic-agent)
- [Client index delegation](generic-agent-and-execution.md#client-index-delegation)
- [Python execution from Spring](generic-agent-and-execution.md#python-execution-from-spring)
- [Internal components](generic-agent-and-execution.md#internal-components)
- [Execution loop](generic-agent-and-execution.md#execution-loop)
- [Logical lifecycle](generic-agent-and-execution.md#logical-lifecycle)
- [Context sources](generic-agent-and-execution.md#context-sources)

## [Context and memory](context-and-memory.md)

- [Memory selection](context-and-memory.md#memory-selection)
- [Hybrid context](context-and-memory.md#hybrid-context)
- [Memory scopes](context-and-memory.md#memory-scopes)
- [Context provenance](context-and-memory.md#context-provenance)
- [Context manager inside the agent](context-and-memory.md#context-manager-inside-the-agent)
- [Alternative A growing conversation history](context-and-memory.md#alternative-a-growing-conversation-history)
- [Alternative B engineered selection](context-and-memory.md#alternative-b-engineered-selection)
- [Alternative C agent-managed selection](context-and-memory.md#alternative-c-agent-managed-selection)

## [Notebook and retrieval](notebook-and-retrieval.md)

- [Notebook ownership](notebook-and-retrieval.md#notebook-ownership)
- [Persistent storage and current context](notebook-and-retrieval.md#persistent-storage-and-current-context)
- [Proposed compaction checkpoint](notebook-and-retrieval.md#proposed-compaction-checkpoint)
- [Notebook versions in the execution graph](notebook-and-retrieval.md#notebook-versions-in-the-execution-graph)
- [Private notebooks and shared findings](notebook-and-retrieval.md#private-notebooks-and-shared-findings)
- [How retrieved information enters context](notebook-and-retrieval.md#how-retrieved-information-enters-context)
- [Duplicate client investigation](notebook-and-retrieval.md#duplicate-client-investigation)
- [Reading a business rule](notebook-and-retrieval.md#reading-a-business-rule)
- [Sixth model call](notebook-and-retrieval.md#sixth-model-call)
- [Resolving active references](notebook-and-retrieval.md#resolving-active-references)
- [Notebook relationships](notebook-and-retrieval.md#notebook-relationships)
- [Fixed working and recent context](notebook-and-retrieval.md#fixed-working-and-recent-context)

## [Knowledge and tools](knowledge-and-tools.md)

- [Business catalogue access](knowledge-and-tools.md#business-catalogue-access)
- [Tool definition](knowledge-and-tools.md#tool-definition)
- [Catalogue discovery and automatic resolution](knowledge-and-tools.md#catalogue-discovery-and-automatic-resolution)
- [Definition runtime and capabilities](knowledge-and-tools.md#definition-runtime-and-capabilities)

## [MCP and integration](mcp-and-integration.md)

- [Independently managed capabilities](mcp-and-integration.md#independently-managed-capabilities)
- [Discovering authorised tools](mcp-and-integration.md#discovering-authorised-tools)
- [Internal delegation](mcp-and-integration.md#internal-delegation)
- [External delegation](mcp-and-integration.md#external-delegation)
- [Adapter choices](mcp-and-integration.md#adapter-choices)
- [Local Java tool](mcp-and-integration.md#local-java-tool)
- [Same operation over MCP](mcp-and-integration.md#same-operation-over-mcp)
- [MCP message sequence](mcp-and-integration.md#mcp-message-sequence)
- [Common tool interface](mcp-and-integration.md#common-tool-interface)

## [Connections and authorisation](connections-and-authorisation.md)

- [Earlier alternative shared Spring process](connections-and-authorisation.md#earlier-alternative-shared-spring-process)
- [Initialising connections](connections-and-authorisation.md#initialising-connections)
- [Providers and operations](connections-and-authorisation.md#providers-and-operations)
- [Resolving authorised tools](connections-and-authorisation.md#resolving-authorised-tools)
- [Execution identities](connections-and-authorisation.md#execution-identities)
- [Earlier alternative shared platform configuration](connections-and-authorisation.md#earlier-alternative-shared-platform-configuration)

## [Process models and delegation](process-models-and-delegation.md)

- [Earlier alternative central launch manager](process-models-and-delegation.md#earlier-alternative-central-launch-manager)
- [Earlier alternative central scheduling](process-models-and-delegation.md#earlier-alternative-central-scheduling)
- [Container packaging option](process-models-and-delegation.md#container-packaging-option)
- [Persisted communication](process-models-and-delegation.md#persisted-communication)
- [Optional checkpoint and restart](process-models-and-delegation.md#optional-checkpoint-and-restart)
- [Per-process registries](process-models-and-delegation.md#per-process-registries)
- [Parent-owned agent manager](process-models-and-delegation.md#parent-owned-agent-manager)
- [Recursive ownership](process-models-and-delegation.md#recursive-ownership)
- [Launching children across hosts](process-models-and-delegation.md#launching-children-across-hosts)
- [Child completion notification](process-models-and-delegation.md#child-completion-notification)
- [Failed intermediate parent](process-models-and-delegation.md#failed-intermediate-parent)
- [Hierarchical execution evidence](process-models-and-delegation.md#hierarchical-execution-evidence)
- [Waiting without model calls](process-models-and-delegation.md#waiting-without-model-calls)
- [Event-driven execution](process-models-and-delegation.md#event-driven-execution)

## [Implementation studies](implementation-studies.md)

- [JVM startup](implementation-studies.md#jvm-startup)
- [Operating system analogy](implementation-studies.md#operating-system-analogy)
- [Exploratory Rust compiler feedback](implementation-studies.md#exploratory-rust-compiler-feedback)
- [Spring AI boundary](implementation-studies.md#spring-ai-boundary)
- [Engineering responsibilities](implementation-studies.md#engineering-responsibilities)
- [Exploratory alternative runtimes](implementation-studies.md#exploratory-alternative-runtimes)

## [Execution hosts](execution-hosts.md)

- [Host registry](execution-hosts.md#host-registry)
- [Local JVM launch](execution-hosts.md#local-jvm-launch)
- [Remote launch](execution-hosts.md#remote-launch)
- [Earlier alternative resident host service](execution-hosts.md#earlier-alternative-resident-host-service)
- [Kubernetes option](execution-hosts.md#kubernetes-option)
- [Remote build from a Raspberry Pi](execution-hosts.md#remote-build-from-a-raspberry-pi)

## [Deployment and distribution](deployment-and-distribution.md)

- [Three execution environments](deployment-and-distribution.md#three-execution-environments)
- [Greenhouse investigation](deployment-and-distribution.md#greenhouse-investigation)
- [Isolated development workspace](deployment-and-distribution.md#isolated-development-workspace)
- [Enterprise deployment](deployment-and-distribution.md#enterprise-deployment)
- [Independent build and test workspaces](deployment-and-distribution.md#independent-build-and-test-workspaces)
- [Host API integration option](deployment-and-distribution.md#host-api-integration-option)
- [Rejected alternative persistent polling runner](deployment-and-distribution.md#rejected-alternative-persistent-polling-runner)
- [Independent agent execution](deployment-and-distribution.md#independent-agent-execution)
- [Example process lifetimes](deployment-and-distribution.md#example-process-lifetimes)
- [One versioned JAR](deployment-and-distribution.md#one-versioned-jar)
