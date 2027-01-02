# Generic agent architecture

**In development · 2 January 2027**

A chat application can start a User Agent on demand and restore its session from storage. A user supplies an objective. The agent can call tools directly or delegate a bounded question to another instance of the same [generic agent](components/generic-agent.md). Each instance has its own working memory and context.

## Run inputs

[Skills, definitions and assignments](components/skills-and-assignments.md) describe how the runtime specialises a role. An engineer or parent composes a definition from versioned skills and embedded execution settings. The assignment supplies the objective. Tool executors enforce authority independently of skill guidance. [ADR-004](decisions/ADR-004-skills-and-assignments.md) defers shared execution profiles.

## Tools and business knowledge

Engineers develop reusable tools and skills, adding process-specific controls when needed. A business context service can supply domain knowledge through authorised tools. The same runtime also works with skill references alone. [ADR-005](decisions/ADR-005-tools-and-business-context.md) defines this boundary and the [tool design](components/tools.md) describes how to address capability gaps.

## Identity and storage

The launcher establishes a trusted [execution context](components/execution-context.md) for the root and all descendants. Service identities authenticate connections. Data providers enforce the initiating user's current entitlements through controlled operations. [ADR-006](decisions/ADR-006-execution-context-and-access.md) records the MVP storage boundary.

## Process ownership

The first implementation uses one versioned Java application with Spring Boot and Spring AI. Each instance owns its lifecycle and manages its immediate children. A user, application or scheduled job launches the root using the same executable as its children. Shared storage connects events across the hierarchy. See [ADR-002](decisions/ADR-002-agent-processes.md).

```mermaid
flowchart TB
    User[User Agent] -->|Owns| Build[Build Agent]
    User -->|Owns| Data[Data Agent]
    Build -->|Owns| Test[Test Agent]
    Build -->|Owns| App[Application Agent]
```

The Build Agent integrates the test and application results before reporting to the User Agent. Each arrow represents a durable responsibility that survives a process restart.

## Distribution

Every role runs from a single versioned executable JAR with external configuration and persistent state. The last agent can exit when the assignment ends. A future invocation can restore a session without a resident agent service. The agent process, model inference and tool execution can each run on a different machine. See [ADR-003](decisions/ADR-003-runtime-distribution.md) and [host configuration](components/execution-hosts.md).

## One agent

```mermaid
flowchart TB
    subgraph Agent["Generic agent · Spring reference design"]
        Skill[Skill and objective] --> Context[Context manager]
        Memory[Working memory] <--> Context
        Context --> Loop[Execution loop]
        Loop --> Access[Permitted tools]
        Access --> Memory
    end
    Loop <--> Model[LLM]
    Access <--> External[External action or data source]
```

The model chooses a next action from the capabilities it sees. The harness checks the request, executes it, stores the observation and prepares another call. Each active agent runs in its own process. A host can run several such processes.

## A user commissions a build

```mermaid
flowchart TB
    Chat[Chat UI] --> User
    subgraph U["User Agent · persistent session"]
        User[Context and execution loop] --> Delegate[Agent tool]
        User --> Read[Data tool]
    end
    Read --> Store[(Snowflake)]
    User <--> Model[LLM]
    Delegate -->|Assignment| Build
    subgraph B["Build Agent · task lifetime"]
        Build[Build skill and execution loop] --> Data[Development schema tool]
        Build --> Git[Repository tool]
        Build --> Test[Build and test tool]
    end
    Build <--> Model
    Data --> Store
    Git --> Repo[Authorised GitHub repository]
    Test --> Host[Isolated build host]
    Build -->|Result and evidence| Delegate
```

For a daily client index, the User Agent can clarify the requirement and inspect accessible metadata. In a chat configured for read-only planning, pressing Start authorises the agreed build scope. The Build Agent receives the specification, development schema, repository scope and test environment. It returns change references and test evidence. Deployment requires its own authority.

## A data investigation using Python

```mermaid
flowchart TB
    subgraph D["Data Agent"]
        S[Investigation skill] --> C[Context manager]
        C <--> M[(Run memory)]
        C --> L[Execution loop]
        L --> T[Permitted tools]
        T --> M
    end
    L <--> Model[LLM]
    T --> SQL[(Snowflake)]
    T --> Python[Python environment]
```

The reference harness runs in Java with Spring AI. It can give Python a file reference and receive grouped records. If Python also owns subsequent model calls, tool dispatch and completion, it hosts the agent loop itself. That would require a compatible implementation of the run contract. A Python analysis alone only requires an execution tool.

## When work enters Git

Keep the exact one-off query or script, inputs and evidence with the run under the relevant retention policy. When future callers depend on a parser, query, skill or rule, define its contract, test it and release a version from Git. Record the version used on each run. A scheduled index refresh can then execute ordinary software. An agent can investigate exceptions.

See [agent creation](interactions/agent-creation.md) and the [worked investigation](examples/data-investigation.md).
