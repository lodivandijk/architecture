# Connections and authorisation

[All diagrams](README.md)

## Earlier alternative shared Spring process

```mermaid
flowchart TB
 subgraph Spring[Generic Agent Platform - Spring Boot]
 subgraph Agents[Agent Instances]
 UA[User Agent]
 DA[Data Agent]
 BA[Build Agent]
 end
 UA & DA & BA --> TR[Tool Registry] --> TE[Tool Executor] --> CR[Connection Registry]
 subgraph Connectors[Connectors]
 MC[MCP Client]
 RC[REST Client]
 JT[Java Tools]
 end
 CR --> MC & RC & JT
 end
 MC --> CG[Context Graph MCP] & SF[Snowflake MCP] & GH[GitHub MCP]
 RC --> API[Internal API] & EXT[External API]
 JT --> NB[Notebook] & AC[Agent Creation]
```

## Initialising connections

```mermaid
flowchart TD
 A[Start Spring application] --> B[Load connection definitions] --> C[Validate configuration] --> D{Connection type}
 D -->|MCP| E[Create MCP client] --> H[Discover tools]
 D -->|REST| F[Create REST client] --> I[Load API tool mappings]
 D -->|Local| G[Resolve Spring Bean] --> J[Load local tools]
 H & I & J --> K[Populate tool registry] --> L[Platform ready]
```

## Providers and operations

```mermaid
flowchart LR
 CG[Context Graph MCP] --> S[Search] & R[Read] & B[Browse] & RE[Related]
 SF[Snowflake MCP] --> CA[Client Cortex Agent] & RA[Risk Cortex Agent] & SQL[Execute SQL]
 GH[GitHub MCP] --> GR[Read file] & GS[Search code] & GW[Create branch]
```

## Resolving authorised tools

```mermaid
flowchart TB
 P[Parent Agent] --> AD[Agent Definition] --> R[Tool Resolution]
 TR[(Tool Registry)] --> R
 U[User Permissions] --> R
 PP[Parent Delegation Permissions] --> R
 PC[Platform Policy] --> R
 R --> AT[Authorised Tool Set]
 AT --> CM[Context Manager] --> L[LLM]
 AT --> TE[Tool Executor]
```

## Execution identities

```mermaid
flowchart TB
 U1[User A] --> A1[Agent 1] --> A3[Child Agent 3]
 U2[User B] --> A2[Agent 2]
 A1 & A2 & A3 --> C[Connection Registry] --> SF[Snowflake MCP]
```

## Earlier alternative shared platform configuration

```mermaid
flowchart TB
 subgraph Configuration[Engineering Configuration]
 CON[Connections]
 TG[Tool Groups]
 POL[Policies]
 SK[Skills]
 end
 subgraph Platform[Generic Agent Platform]
 CON --> CR[Connection Registry] --> TR[Tool Registry]
 TG & POL --> TR
 SK --> AM[Agent Manager]
 subgraph Instances[Agent Instances]
 A1[User Agent]
 A2[Data Agent]
 A3[Build Agent]
 end
 AM & TR --> Instances
 Instances --> TE[Tool Executor] --> CR
 end
 CR --> MCP[MCP Servers] & API[REST APIs] & LOCAL[Local Tools]
 Platform --> EG[(Execution Graph)]
```
