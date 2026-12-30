# Process models and delegation

[All diagrams](README.md)

## Earlier alternative central launch manager

```mermaid
flowchart TB
 U[User] --> UA
 subgraph P1[Process 1 - Persistent]
 UA[User Agent]
 end
 UA --> AM[Agent Manager]
 AM --> P2 & P3 & P4
 subgraph P2[Process 2 - Temporary]
 DA[Data Agent]
 end
 subgraph P3[Process 3 - Temporary]
 BA[Build Agent]
 end
 subgraph P4[Process 4 - Temporary]
 EA[Evaluation Agent]
 end
 DA --> SF[Snowflake MCP]
 BA --> GH[GitHub MCP] & EX[Execution Environment]
 EA --> SF
 DA & BA & EA & UA --> DB[(Agent Storage)]
```

## Earlier alternative central scheduling

```mermaid
flowchart TB
 A[Parent Agent] -->|Create agent| AM
 subgraph AM[Agent Manager]
 V[Validate definition] --> P[Resolve permissions] --> S[Select execution host] --> L[Launch process] --> M[Monitor lifecycle]
 end
 AM <--> DB[(Agent Registry)]
 AM --> H1[Host A] & H2[Host B] & H3[Host C]
 H1 --> A1[Agent Process]
 H2 --> A2[Agent Process]
 H3 --> A3[Agent Process]
```

## Container packaging option

```mermaid
flowchart TB
 IMG[Generic Agent Image v1.0.0] --> C1 & C2 & C3
 subgraph C1[Container AG-001]
 A1[User Agent]
 N1[Notebook]
 T1[Tools]
 end
 subgraph C2[Container AG-002]
 A2[Data Agent]
 N2[Notebook]
 T2[Tools]
 end
 subgraph C3[Container AG-003]
 A3[Build Agent]
 N3[Notebook]
 T3[Tools]
 end
```

## Persisted communication

```mermaid
sequenceDiagram
 participant U as User Agent
 participant M as Agent Manager
 participant S as Snowflake
 participant D as Data Agent
 U->>M: Create Data Agent
 M->>S: Persist definition
 M->>D: Start process
 D->>S: Retrieve definition
 D->>S: Register running status
 D->>D: Execute investigation
 D->>S: Persist result
 D->>S: Publish completion
 D->>M: Exit
 U->>S: Retrieve result
```

## Optional checkpoint and restart

```mermaid
flowchart LR
 subgraph P1[Process A]
 A[Start] --> B[Execute] --> C[Checkpoint]
 end
 C --> D[(Persistent State)] --> W[Waiting for CI] --> P2
 subgraph P2[Process B]
 E[Restore] --> F[Continue] --> G[Complete]
 end
```

## Per-process registries

```mermaid
flowchart TB
 PC[(Platform Capability Catalogue)] --> AM[Agent Manager]
 AM --> D1[Agent Definition A] --> A1
 AM --> D2[Agent Definition B] --> A2
 subgraph A1[Data Agent Process]
 T1[Tool Registry] --> C1[Connection Registry]
 end
 subgraph A2[Build Agent Process]
 T2[Tool Registry] --> C2[Connection Registry]
 end
 C1 --> SF[Snowflake MCP] & CG[Context Graph MCP]
 C2 --> GH[GitHub MCP] & EX[Development Host] & CG
```

## Parent-owned agent manager

```mermaid
flowchart TB
 subgraph GA[Generic Agent Process]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 N[(Notebook)] <--> CM
 CM <--> EL[Execution Loop]
 LC[Lifecycle Manager] --> EL
 EL --> AM[Agent Manager]
 EL --> TR[Tool Registry] --> CR[Connection Registry]
 end
 EL <--> LLM[LLM]
 CR --> MCP[MCP Servers] & API[APIs]
 AM --> A1[Child Agent] & A2[Child Agent] & A3[Child Agent]
 AM <--> DB[(Persistent Storage)]
```

## Recursive ownership

```mermaid
flowchart TB
 U[User] --> UA
 subgraph UA[User Agent]
 UM[Agent Manager]
 end
 UM --> DA & BA & EA
 subgraph DA[Data Agent]
 DM[Agent Manager]
 end
 subgraph BA[Build Agent]
 BM[Agent Manager]
 end
 subgraph EA[Evaluation Agent]
 EM[Agent Manager]
 end
 DM --> D1[Spreadsheet Investigation] & D2[Database Investigation]
 BM --> B1[Database Build] & B2[Application Build]
 EM --> E1[Functional Evaluation] & E2[Regression Evaluation]
```

## Launching children across hosts

```mermaid
flowchart TB
 subgraph P[Parent Agent]
 L[LLM] --> AM[Agent Manager]
 end
 AM -->|Start process| H1
 AM -->|Start process| H2
 subgraph H1[Execution Host A]
 R1[Process Launcher] --> C1[Child Agent 1] & C2[Child Agent 2]
 end
 subgraph H2[Execution Host B]
 R2[Process Launcher] --> C3[Child Agent 3]
 end
```

## Child completion notification

```mermaid
sequenceDiagram
 participant P as Parent Agent
 participant M as Parent Agent Manager
 participant H as Execution Host
 participant C as Child Agent
 participant S as Storage
 P->>M: Create child
 M->>S: Persist definition and relationship
 M->>H: Launch child process
 H->>C: Start application
 C->>S: Retrieve definition
 C->>C: Execute task
 C->>S: Persist result and completion
 S-->>M: Completion notification
 M-->>P: Child result available
```

## Failed intermediate parent

```mermaid
flowchart TB
 A[User Agent] --> B[Build Agent]
 B --> C[Database Agent] & D[Java Agent] & E[Test Agent]
 style B fill:#ef9999,color:#111
```

## Hierarchical execution evidence

```mermaid
flowchart TB
 G[User Objective] --> A[User Agent]
 A --> B[Data Agent] & C[Build Agent]
 B --> D[Source Investigation] & E[Business Rules Investigation]
 C --> F[Database Implementation] & H[Application Implementation]
 D & E --> I[Findings] --> B --> A
 F & H --> J[Build Results] --> C --> A
```

## Waiting without model calls

```mermaid
sequenceDiagram
 participant P as Parent Agent
 participant A as Data Agent
 participant B as Build Agent
 participant C as Evaluation Agent
 P->>A: Commission investigation
 P->>B: Commission build
 P->>C: Commission evaluation
 Note over P: Waiting no LLM calls
 A-->>P: Investigation complete
 Note over P: LLM reviews findings
 Note over P: Waiting no LLM calls
 B-->>P: Build complete
 Note over P: LLM reviews build
 C-->>P: Evaluation complete
 Note over P: LLM determines outcome
```

## Event-driven execution

```mermaid
flowchart TB
 subgraph Agent[Generic Agent Process]
 EL[Event Listener] --> LC[Lifecycle Manager] --> EX[Execution Loop]
 EX --> CM[Context Manager] & AM[Agent Manager]
 AM --> EL
 end
 U[User message] --> EL
 C[Child agent event] --> EL
 T[Tool completion] --> EL
 S[Scheduled event] --> EL
 CM <--> LLM[LLM]
```
