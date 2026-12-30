# Generic agent and execution

[All diagrams](README.md)

## The generic agent

```mermaid
flowchart TB
 Parent[Parent Agent] --> Definition
 subgraph Agent[Generic Agent]
 Definition[Agent Definition]
 Skill[Skill]
 Context[Context Manager]
 Runtime[Execution Environment]
 Tools[Tool Registry]
 Memory[Working Memory]
 Lifecycle[Lifecycle Manager]
 Definition --> Skill
 Definition --> Runtime
 Definition --> Tools
 Skill --> Context
 Memory <--> Context
 Context <--> Tools
 Lifecycle --> Context
 end
 Context <--> LLM[LLM]
 Tools <--> Data[Data Sources]
 Tools <--> Git[Git]
 Tools <--> Host[Compute]
 Tools <--> Child[Generic Agent]
```

## Client index delegation

```mermaid
flowchart TD
 U[User Agent] --> A[Data Discovery Agent]
 U --> B[Requirements Agent]
 A --> C[Spreadsheet Analysis Agent]
 A --> D[Existing Data Analysis Agent]
 A --> U
 B --> U
 U --> E[Build Agent]
 E --> F[Database Agent]
 E --> G[Application Agent]
 E --> H[Testing Agent]
 F --> E
 G --> E
 H --> E
 E --> U
 U --> I[Evaluation Agent]
```

## Python execution from Spring

```mermaid
flowchart TB
 subgraph Generic[Generic Agent Java/Spring]
 S[Data Analysis Skill] --> C[Context Manager]
 C <--> T[Tool Registry]
 end
 C <--> L[LLM]
 T --> P[Python Execution Environment]
 T --> Q[Snowflake SQL]
 T --> A[Agent Creation]
 T --> M[Memory Storage]
 P --> R[Execution Results]
 R --> C
```

## Internal components

```mermaid
flowchart TB
 IN[Agent Definition] --> LC
 subgraph AG[Generic Agent]
 LC[Lifecycle Manager] --> EX[Execution Loop]
 SK[Skill] --> CM[Context Manager]
 CM <--> EX
 CM <--> WM[Working Memory]
 EX <--> TR[Tool Registry]
 EX --> EV[Event Publisher]
 end
 EX <--> LLM[LLM]
 TR <--> ET[External Tools]
 WM <--> DB[(Storage)]
 EV --> EG[Execution Graph]
 LC --> OUT[Agent Result]
```

## Execution loop

```mermaid
flowchart TD
 A[Instantiate Agent] --> B[Construct Context]
 B --> C[Call LLM]
 C --> D{Model response}
 D -->|Tool request| E[Validate Request]
 E --> F[Execute Tool]
 F --> G[Record Result]
 G --> B
 D -->|Goal achieved| H[Validate Outcome]
 H -->|Accepted| I[Return Result]
 H -->|Incomplete| B
 D -->|Requires information| J[Suspend Agent]
 J -->|Information received| B
 D -->|Unable to proceed| K[Return Failure]
```

## Logical lifecycle

```mermaid
stateDiagram-v2
 [*] --> Created
 Created --> Initialising
 Initialising --> Running
 Running --> WaitingForTool
 WaitingForTool --> Running
 Running --> WaitingForAgent
 WaitingForAgent --> Running
 Running --> WaitingForUser
 WaitingForUser --> Running
 Running --> Completed
 Running --> Failed
 Running --> Cancelled
 Running --> LimitReached
 Completed --> [*]
 Failed --> [*]
 Cancelled --> [*]
 LimitReached --> [*]
```

## Context sources

```mermaid
flowchart TD
 A[Agent Skill] --> CM[Context Manager]
 B[Current Objective] --> CM
 C[Working Memory] --> CM
 D[Parent Agent Context] --> CM
 E[External Knowledge] --> CM
 F[Available Tools] --> CM
 CM --> P[Model Request]
 P --> L[LLM]
```
