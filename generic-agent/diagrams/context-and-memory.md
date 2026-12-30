# Context and memory

[All diagrams](README.md)

## Memory selection

```mermaid
flowchart TB
 subgraph Memory[Agent Memory]
 A[Observations]
 B[Decisions]
 C[Working Notes]
 D[Execution History]
 E[Retrieved Knowledge]
 F[Child Agent Results]
 end
 subgraph CM[Context Manager]
 G[Context Selection] --> H[Context Assembly]
 end
 A & B & C & D & E & F --> G
 H --> L[LLM]
 L --> T[Tool Requests]
 T --> Memory
```

## Hybrid context

```mermaid
flowchart TB
 subgraph Mandatory[Harness-managed context]
 A[Skill]
 B[Objective]
 C[Constraints]
 D[Available Tools]
 E[Current Task State]
 end
 subgraph Dynamic[Agent-managed context]
 F[Retrieved Knowledge]
 G[Selected Evidence]
 H[Working Notes]
 I[Relevant History]
 J[Child Agent Findings]
 end
 Mandatory --> CM[Context Manager]
 Dynamic --> CM
 CM --> L[LLM]
 L --> MT[Memory and Knowledge Tools]
 MT --> Dynamic
```

## Memory scopes

```mermaid
flowchart TB
 L1[Active Context] <--> L2[Agent Working Memory]
 L2 <--> L3[Shared Task Memory]
 L3 <--> L4[Persistent Domain Knowledge]
 L1 --> M[LLM]
```

## Context provenance

```mermaid
flowchart LR
 S[Skill v3] --> C[Context 037]
 O[Objective] --> C
 F[Finding F002] --> C
 D[Document v7] --> C
 Q[Query Result 004] --> C
 C --> M[Model Call 037]
 M --> T[Tool Request]
 T --> R[Query Result 005]
 R --> C2[Context 038]
```

## Context manager inside the agent

```mermaid
flowchart TB
 subgraph GA[Generic Agent]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 CM --> EL[Execution Loop]
 EL --> TR[Tool Registry]
 EL --> CM
 subgraph Memory[Memory]
 WM[Working Notebook]
 HM[Historical Interactions]
 RF[Information References]
 end
 CM <--> Memory
 TR <--> Memory
 end
 EL <--> LLM[LLM]
 TR <--> ED[(External Data)]
 TR <--> EA[External Actions]
```

## Alternative A growing conversation history

```mermaid
flowchart LR
 A[Initial instructions] --> B[Call 1] --> C[History 1] --> D[Call 2] --> E[History 1–2] --> F[Call 3]
```

## Alternative B engineered selection

```mermaid
flowchart TB
 A[Historical interactions] --> CM[Context selection engine]
 B[Vector database] --> CM
 C[Knowledge graph] --> CM
 D[Working memory] --> CM
 E[Current task] --> CM
 CM --> R[Rank and filter] --> P[Construct prompt] --> L[LLM]
```

## Alternative C agent-managed selection

```mermaid
flowchart TB
 subgraph GA[Generic Agent]
 N[Notebook] --> CM[Context Manager]
 H[Recent Interactions] --> CM
 T[Memory Tools] <--> N
 end
 CM --> L[LLM]
 L --> T
 T <--> DB[(Historical Memory)]
 T <--> KG[(Knowledge Graph)]
 T <--> EX[External Sources]
```
