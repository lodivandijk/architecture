# Execution hosts

[All diagrams](README.md)

## Host registry

```mermaid
flowchart TB
 UA[User Agent] --> AM[Agent Manager] --> HR[Host Registry]
 HR --> H1[Raspberry Pi] & H2[Mac Mini] & H3[Linux Server] & H4[Cloud Cluster]
 H1 --> A1[Data Agent]
 H2 --> A2[Build Agent] & A3[Evaluation Agent]
 H3 --> A4[Testing Agent]
 H4 --> A5[Large Analysis Agent]
```

## Local JVM launch

```mermaid
flowchart TB
 subgraph Mac[Mac Mini]
 subgraph Parent[Parent JVM]
 UA[User Agent] --> AM[Agent Manager]
 end
 AM -->|ProcessBuilder| Child
 subgraph Child[Child JVM]
 DA[Data Agent]
 end
 end
 DA --> DB[(Agent Storage)]
 UA --> DB
```

## Remote launch

```mermaid
sequenceDiagram
 participant P as Parent Agent
 participant A as Agent Manager
 participant S as Agent Storage
 participant H as Raspberry Pi
 participant C as Child Agent
 P->>A: Commission investigation
 A->>S: Persist AG-002
 A->>H: Request launch over SSH
 H->>C: Start generic agent
 C->>S: Retrieve AG-002
 C->>C: Execute investigation
 C->>S: Persist result
 S-->>P: Result available
```

## Earlier alternative resident host service

```mermaid
flowchart TB
 P[Parent Agent] --> AM[Agent Manager]
 AM -->|REST| HS1
 AM -->|REST| HS2
 subgraph PI[Raspberry Pi]
 HS1[Execution Host Service] --> A1[Agent JVM] & A2[Agent JVM]
 end
 subgraph MAC[Mac Mini]
 HS2[Execution Host Service] --> A3[Agent Container] & A4[Agent Container]
 end
```

## Kubernetes option

```mermaid
flowchart TB
 PA[Parent Agent] --> AM[Agent Manager] --> KA[Kubernetes Adapter]
 subgraph K8S[Kubernetes Cluster]
 KA --> J1[Agent Job] & J2[Agent Job] & J3[Agent Job]
 J1 --> P1[Agent Pod]
 J2 --> P2[Agent Pod]
 J3 --> P3[Agent Pod]
 end
 P1 & P2 & P3 --> DB[(Agent Storage)]
```

## Remote build from a Raspberry Pi

```mermaid
flowchart TB
 subgraph PI[Raspberry Pi]
 A[Build Agent] --> CM[Context Manager]
 end
 A --> L[Cloud LLM] & G[GitHub]
 subgraph MAC[Mac Mini]
 E[Development Execution Tool] --> W[Working Directory] & B[Java Build Environment]
 end
 A -->|Execute build| E
 B -->|Build results| A
```
