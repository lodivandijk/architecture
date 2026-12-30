# Notebook and retrieval

[All diagrams](README.md)

## Notebook ownership

```mermaid
flowchart TB
 subgraph GA[Generic Agent]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 CM --> EL[Execution Loop]
 EL --> NT[Notebook Tool]
 EL --> TR[Other Tools]
 NT --> N[(Notebook)]
 N --> CM
 end
 EL <--> LLM[LLM]
 TR <--> E[External Systems]
```

## Persistent storage and current context

```mermaid
flowchart LR
 subgraph Persistent[Persistent storage]
 H[(Execution history)]
 N[(Notebook)]
 A[(Artifacts)]
 R[(References)]
 end
 subgraph Current[Current context]
 S[Skill and objective]
 W[Notebook content]
 I[Recent interactions]
 T[Available tools]
 end
 N --> W
 H --> I
 Current --> L[LLM]
 L -->|Retrieve| A
 L -->|Retrieve| R
 L -->|Search| H
 L -->|Update| N
```

## Proposed compaction checkpoint

```mermaid
flowchart TD
 A[Execute iteration] --> B{Context approaching limit?}
 B -->|No| A
 B -->|Yes| C[Request notebook consolidation] --> D[Agent updates notebook] --> E[Persist notebook version] --> F[Reduce historical context] --> A
```

## Notebook versions in the execution graph

```mermaid
flowchart TD
 N1[Notebook v1] --> C1[Context 1] --> M1[Model call 1] --> T1[SQL query] --> R1[Observation 1]
 R1 --> C2[Context 2]
 N1 --> C2
 C2 --> M2[Model call 2] --> U[Notebook update] --> N2[Notebook v2] --> C3[Context 3]
```

## Private notebooks and shared findings

```mermaid
flowchart TB
 P[Parent Agent] --- PN[(Parent Notebook)]
 P --> A[Data Agent]
 P --> B[Build Agent]
 P --> C[Evaluation Agent]
 A --- AN[(Data Notebook)]
 B --- BN[(Build Notebook)]
 C --- CN[(Evaluation Notebook)]
 A --> S[(Shared Task Information)]
 B --> S
 C --> S
 S --> P
```

## How retrieved information enters context

```mermaid
flowchart TB
 subgraph Storage[Persistent Storage]
 N[(Notebook)]
 H[(Conversation History)]
 A[(Artefacts)]
 R[(References)]
 end
 subgraph Agent[Generic Agent]
 CM[Context Manager]
 T[Retrieval Tools]
 subgraph Context[Current Context]
 S[Skill and Objective]
 NB[Current Notebook]
 RH[Recent Conversation]
 RT[Retrieved Information]
 TD[Tool Definitions]
 end
 CM --> Context
 end
 N --> CM
 H -->|Recent interactions| CM
 A --> T
 R --> T
 H -->|Historical interactions| T
 T -->|Tool result| CM
 Context --> LLM[LLM]
 LLM -->|Request information| T
 LLM -->|Update notebook| N
```

## Duplicate client investigation

```mermaid
flowchart TB
 U[User] --> UA[User Agent]
 UA -->|Create agent| DA
 subgraph DA[Data Agent]
 S[Skill] --> CM[Context Manager]
 N[(Notebook)] --> CM
 H[(Conversation History)] --> CM
 CM --> T[Tools] --> A[(Artefacts)]
 end
 CM <--> LLM[LLM]
 T <--> SF[(Snowflake)]
 T <--> BK[(Business Knowledge)]
```

## Reading a business rule

```mermaid
sequenceDiagram
 participant L as LLM
 participant S as Spring
 participant M as Memory
 participant C as Context Manager
 L->>S: Read REF-001
 S->>M: Resolve reference
 M-->>S: Business rule content
 S->>M: Record interaction
 S->>C: Construct next context
 C->>M: Retrieve recent interactions
 M-->>C: Includes business rule content
 C->>L: Next model request
```

## Sixth model call

```mermaid
flowchart TB
 subgraph Storage[Persistent Storage]
 H1[Interaction 1]
 H2[Interaction 2]
 H3[Interaction 3]
 H4[Interaction 4]
 H5[Interaction 5]
 N[Notebook v1]
 A[ART-001]
 R[REF-001]
 end
 subgraph Active[Active Context]
 B[Base context]
 NB[Notebook contents]
 BR[Business rule contents]
 AR[147 retrieved records]
 end
 N --> NB
 R --> H4
 A --> H5
 H4 --> BR
 H5 --> AR
 Active --> L[LLM] --> F[Final response]
 style H1 fill:#dddddd,color:#555555
 style H2 fill:#dddddd,color:#555555
 style H3 fill:#dddddd,color:#555555
 style Active fill:#d8f3dc,color:#111111
```

## Resolving active references

```mermaid
flowchart TB
 subgraph Notebook[Agent Notebook]
 A[Working notes]
 B[Active references]
 C[Other references]
 end
 B --> R[Reference Resolver]
 R --> API[(API Contract)]
 R --> DB[(Database Schema)]
 A --> CM[Context Manager]
 B --> CM
 C --> CM
 API --> CM
 DB --> CM
 CM --> L[LLM]
```

## Notebook relationships

```mermaid
flowchart TB
 A[Agent AG-002] --> N[Notebook v12]
 N -->|Active| R1[Business Rule v3]
 N -->|Active| R2[Database Schema v1]
 N -->|Reference| R3[Architecture Document]
 N -->|Reference| R4[Previous Test Results]
 N --> C[Context 037]
 R1 --> C
 R2 --> C
 C --> M[Model Call 037]
```

## Fixed working and recent context

```mermaid
flowchart TB
 subgraph Fixed[Fixed Context]
 S[Skill]
 O[Objective]
 P[Permissions and constraints]
 T[Tool definitions]
 end
 subgraph Working[Working Context]
 N[Markdown notebook]
 AR[Active references] --> RR[Reference resolver]
 end
 subgraph Recent[Recent Context]
 H[Recent interactions]
 end
 RR <--> DS[(Information storage)]
 Fixed --> CM[Context Manager]
 N --> CM
 RR --> CM
 Recent --> CM
 CM --> L[LLM]
 L -->|Update notebook| Working
 L -->|Request actions| E[Execution Loop]
 E --> H
```
