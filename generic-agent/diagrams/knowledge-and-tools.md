# Knowledge and tools

[All diagrams](README.md)

## Business catalogue access

```mermaid
flowchart TB
 subgraph GA[Generic Agent]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 NB[(Notebook)] --> CM
 H[(Interaction History)] --> CM
 TR[Tool Registry] -->|Tool definitions| CM
 CM --> EL[Execution Loop]
 EL --> TR
 EL --> H
 end
 EL <--> LLM[LLM]
 subgraph Tools[Available Tools]
 CT[Context Graph Tool]
 DT[Data Tool]
 GT[Git Tool]
 AT[Agent Creation Tool]
 end
 TR --> CT & DT & GT & AT
 CT <--> CG[(Snowflake Business Catalogue)]
 DT <--> DB[(Snowflake Business Data)]
 GT <--> GH[GitHub]
 AT --> CA[Child Agent]
```

## Tool definition

```mermaid
flowchart TB
 subgraph Tool[Tool Definition]
 D[Description]
 G[Usage Guidance]
 C[Input and Output Contracts]
 I[Implementation]
 end
 D & G & C --> CM[Context Manager]
 CM --> L[LLM] -->|Tool request| E[Tool Executor] --> I --> DS[(External System)]
```

## Catalogue discovery and automatic resolution

```mermaid
sequenceDiagram
 participant L as LLM
 participant T as Context Graph Tool
 participant N as Notebook
 participant C as Context Manager
 L->>T: Search duplicate clients
 T-->>L: Matching knowledge objects
 L->>T: Read CG-002
 T-->>L: Approved business rule
 L->>N: Add CG-002 to active references
 N-->>C: Notebook and references
 C->>T: Resolve CG-002 v3
 T-->>C: Business rule content
 C->>L: Next model request
```

## Definition runtime and capabilities

```mermaid
flowchart TB
 subgraph Definition[Agent Definition]
 O[Objective]
 S[Skill]
 P[Permissions]
 TC[Tool Catalogue]
 end
 subgraph Runtime[Generic Agent Runtime]
 CM[Context Manager] <--> EL[Execution Loop]
 WM[Working Memory] <--> CM
 LC[Lifecycle Manager] --> EL
 end
 Definition --> Runtime
 EL <--> LLM[LLM]
 subgraph Capabilities[External Capabilities]
 CG[Context Graph]
 DA[Data Access]
 CA[Code Execution]
 AG[Agent Creation]
 GI[Git]
 end
 EL <--> Capabilities
```
