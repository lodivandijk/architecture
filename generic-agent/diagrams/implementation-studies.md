# Implementation studies

[All diagrams](README.md)

## JVM startup

```mermaid
flowchart LR
 A[Start JVM] --> B[Initialise Spring] --> C[Establish connections] --> D[Call LLM] --> E[Return result] --> F[Terminate JVM]
```

## Operating system analogy

```mermaid
flowchart TB
 subgraph AgentLayer[Agent Applications]
 A[User Agent]
 B[Build Agent]
 C[Data Agent]
 end
 subgraph Runtime[Generic Agent Runtime]
 AM[Agent Management]
 MM[Context and Memory]
 TM[Tool Management]
 EM[Event Management]
 end
 subgraph Infrastructure[Execution Infrastructure]
 PM[Process Management]
 NET[Networking]
 FS[Filesystem]
 ISO[Isolation]
 end
 AgentLayer --> Runtime --> Infrastructure --> OS[Operating System Kernel]
```

## Exploratory Rust compiler feedback

```mermaid
flowchart LR
 A[Coding Agent] --> B[Generate Rust] --> C[Compiler]
 C -->|Errors| A
 C -->|Success| D[Tests]
 D -->|Failure| A
 D -->|Success| E[Evaluation]
```

## Spring AI boundary

```mermaid
flowchart TB
 subgraph Ours[Our Implementation]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 N[Notebook] --> CM
 AR[Active References] --> CM
 H[Recent History] --> CM
 end
 subgraph Framework[Spring AI]
 P[Prompt and Messages] --> M[Model Client]
 T[Tool Calling] <--> M
 end
 CM --> P
 M <--> L[LLM]
```

## Engineering responsibilities

```mermaid
flowchart TB
 subgraph A[Agent Behaviour]
 S[Skills]
 C[Context Management]
 N[Notebook]
 E[Execution Loop]
 end
 subgraph B[Agent Infrastructure]
 P[Process Management]
 R[Resource Management]
 H[Host Management]
 M[Messaging]
 end
 subgraph D[External Integration]
 L[LLM APIs]
 MCP[MCP Clients]
 API[REST Clients]
 DB[Persistence]
 end
 A <--> B
 A <--> D
```

## Exploratory alternative runtimes

```mermaid
flowchart TB
 D[Common Agent Definition] --> J[Java Generic Agent] & G[Go Generic Agent] & R[Rust Generic Agent]
 J & G & R --> C[Common Contracts]
 C --> MCP[MCP Servers] & DB[(Persistent Storage)] & EG[(Execution Graph)]
```
