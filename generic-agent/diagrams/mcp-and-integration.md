# MCP and integration

[All diagrams](README.md)

## Independently managed capabilities

```mermaid
flowchart TB
 subgraph GA[Generic Agent Framework]
 S[Skill] --> CM[Context Manager]
 O[Objective] --> CM
 N[(Notebook)] <--> CM
 CM --> EL[Execution Loop] --> TR[Tool Registry] --> MCP[MCP Client]
 end
 EL <--> LLM[LLM]
 subgraph External[Independently Managed Capabilities]
 C[Context Graph MCP]
 SF[Snowflake MCP]
 GH[GitHub MCP]
 EX[Code Execution MCP]
 EV[Evaluation MCP]
 end
 MCP <--> C & SF & GH & EX & EV
 C --> CG[(Business Catalogue)]
 SF --> CA[Cortex Agents] & CS[Cortex Search] & CV[Semantic Views]
 GH --> G[(Repositories)]
 EX --> H[Execution Hosts]
```

## Discovering authorised tools

```mermaid
sequenceDiagram
 participant P as Parent Agent
 participant G as Generic Agent
 participant R as Tool Registry
 participant M as MCP Server
 participant L as LLM
 P->>G: Create agent
 G->>R: Resolve permitted capabilities
 R->>M: Discover available tools
 M-->>R: Descriptions and contracts
 R-->>G: Authorised tool definitions
 G->>L: Objective, skill and tools
 L-->>G: Request tool invocation
 G->>M: Execute authorised tool
 M-->>G: Result
 G->>L: Updated context
```

## Internal delegation

```mermaid
flowchart TB
 A[Generic Agent] -->|Create| B[Generic Agent]
 B --> C[Own context] & D[Own notebook] & E[Own tools]
```

## External delegation

```mermaid
flowchart TB
 A[Generic Agent] --> M[Snowflake MCP] --> B[Cortex Agent]
 B --> C[Cortex Analyst] & D[Cortex Search] & E[Custom Tools]
```

## Adapter choices

```mermaid
flowchart TB
 L[LLM] --> E[Tool Executor] --> R[Tool Registry]
 R --> I[Internal Tool Adapter] & M[MCP Adapter] & A[API Adapter]
 I --> N[Notebook] & C[Agent Creation]
 M --> CG[Context Graph MCP] & SF[Snowflake MCP] & GH[GitHub MCP]
 A --> X[Existing Services]
```

## Local Java tool

```mermaid
flowchart TB
 subgraph Spring[Spring Application]
 A[Generic Agent] <--> CM[Context Manager]
 A --> T[Context Graph Tool] --> S[Context Graph Service]
 end
 CM <--> L[LLM]
 S <--> DB[(Snowflake)]
```

## Same operation over MCP

```mermaid
flowchart TB
 subgraph GA[Generic Agent Application]
 A[Generic Agent] <--> CM[Context Manager]
 A --> MC[MCP Client]
 end
 subgraph CG[Context Graph Application]
 MS[MCP Server] --> T[Context Graph Tool] --> S[Context Graph Service]
 end
 CM <--> L[LLM]
 MC <-->|MCP| MS
 S <--> DB[(Snowflake)]
```

## MCP message sequence

```mermaid
sequenceDiagram
 participant L as LLM
 participant G as Generic Agent
 participant C as MCP Client
 participant S as MCP Server
 participant D as Snowflake
 G->>C: Discover capabilities
 C->>S: tools/list
 S-->>C: Tool definitions
 C-->>G: Available tools
 G->>L: Context and tool definitions
 L-->>G: Search duplicate clients
 G->>C: Invoke tool
 C->>S: tools/call
 S->>D: Execute query
 D-->>S: Results
 S-->>C: Tool response
 C-->>G: Results
 G->>L: Updated context
```

## Common tool interface

```mermaid
flowchart TB
 subgraph Generic[Generic Agent]
 TR[Tool Registry] --> CM[Context Manager] --> TE[Tool Executor] --> TR
 end
 TR --> LP[Local Tool Provider] & MP[MCP Tool Provider] & AP[API Tool Provider]
 LP --> NB[Notebook] & AC[Agent Creation]
 MP --> CG[Context Graph MCP] & SF[Snowflake MCP] & GH[GitHub MCP]
 AP --> LS[Existing REST Services]
```
