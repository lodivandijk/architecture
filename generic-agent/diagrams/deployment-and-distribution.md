# Deployment and distribution

[All diagrams](README.md)

## Three execution environments

```mermaid
flowchart TB
 subgraph AH[Agent Host]
 A[Generic Agent] --> CM[Context Manager] & AM[Agent Manager] & TR[Tool Registry]
 end
 subgraph MH[Model Hosts]
 M1[Claude]
 M2[OpenAI]
 M3[Local Gemma]
 end
 subgraph TH[Tool Hosts]
 T1[Java Development Environment]
 T2[Python Environment]
 T3[Snowflake]
 T4[GitHub]
 end
 CM <--> MH
 TR <--> TH
 A <--> DB[(Persistent Storage)]
```

## Greenhouse investigation

```mermaid
flowchart TB
 subgraph PI[Raspberry Pi]
 UA[User Agent] -->|Create| DA[Data Agent]
 PG[(PostgreSQL)]
 end
 subgraph MAC[Mac Mini]
 L[Gemma]
 PY[Python Execution Service]
 end
 DA <--> L
 DA <--> PG
 DA <--> PY
```

## Isolated development workspace

```mermaid
flowchart TB
 subgraph AH[Agent Host - Raspberry Pi]
 BA[Build Agent]
 end
 BA <--> L[Claude]
 BA <--> G[GitHub MCP]
 BA <--> CG[Context Graph MCP]
 subgraph DH[Development Host - Mac Mini]
 DEV[Development MCP]
 subgraph Workspace[Isolated Workspace]
 R[Repository Checkout]
 J[Java 21]
 M[Maven]
 T[Test Database]
 end
 DEV --> Workspace
 end
 BA <--> DEV
```

## Enterprise deployment

```mermaid
flowchart TB
 subgraph AgentInfrastructure[Agent Infrastructure]
 U[User Agent] --> D[Data Agent] & B[Build Agent] & E[Evaluation Agent]
 end
 subgraph ModelInfrastructure[Model Infrastructure]
 GW[Enterprise LLM Gateway] --> CL[Claude] & CO[Cortex]
 end
 subgraph EnterpriseTools[Enterprise Capabilities]
 CG[Business Context MCP]
 GH[GitHub MCP]
 SF[Snowflake MCP]
 CI[CI/CD Services]
 EV[Evaluation Services]
 end
 AgentInfrastructure <--> GW
 AgentInfrastructure <--> EnterpriseTools
```

## Independent build and test workspaces

```mermaid
flowchart TB
 P[Parent Agent] --> B[Build Agent] & T[Testing Agent]
 B -->|Create| W1
 T -->|Create| W2
 subgraph DevelopmentHost[Development Host]
 W1[Build Workspace]
 W2[Test Workspace]
 end
 W1 --> G[(Git Repository)] --> W2
```

## Host API integration option

```mermaid
flowchart TB
 subgraph GenericAgent[Generic Agent]
 L[Execution Loop] --> AM[Agent Manager] & TR[Tool Registry]
 AM & TR --> CR[Connection Registry]
 end
 CR --> AH[Agent Host API] & DH[Development MCP] & CG[Context Graph MCP] & SF[Snowflake MCP]
 AH --> CHILD[Child Agent Process]
```

## Rejected alternative persistent polling runner

```mermaid
flowchart LR
 P[Parent Agent] -->|Assign child| S[(Snowflake)]
 S -->|Poll for assignments| H[Host Runner]
 H -->|Start JVM| C[Child Agent]
 C -->|Publish result| S
 S -->|Notify| P
```

## Independent agent execution

```mermaid
flowchart TB
 subgraph H1[Host A]
 P[Parent Agent] --> AM[Agent Manager]
 end
 subgraph H2[Host B]
 C1[Child Agent]
 C2[Child Agent]
 end
 subgraph H3[Host C]
 C3[Child Agent]
 end
 AM -->|Launch| C1
 AM -->|Launch| C2
 AM -->|Launch| C3
 P <--> DB[(Persistent Storage)]
 C1 <--> DB
 C2 <--> DB
 C3 <--> DB
```

## Example process lifetimes

```mermaid
gantt
    title Independent agent execution
    dateFormat HH:mm
    axisFormat %H:%M
    section Host A
    User Agent :a1, 09:00, 30m
    section Host B
    Data Agent :a2, 09:02, 6m
    Build Agent :a3, 09:08, 16m
    section Host C
    Test Agent :a4, 09:17, 7m
    Evaluation Agent :a5, 09:24, 5m
```

## One versioned JAR

```mermaid
flowchart TB
 J[generic-agent-1.0.0.jar] --> U[User Agent] & D[Data Agent] & B[Build Agent] & E[Evaluation Agent]
 U -->|Commissions| D
 U -->|Commissions| B
 B -->|Commissions| E
 D & B & E & U --> S[(Persistent Storage)]
```
