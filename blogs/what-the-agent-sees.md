# What does the agent actually see?

*27 December 2026 · A six-call walkthrough of the generic agent’s context manager*

By the fifth call, our agent has run a SQL query, received 147 rows and found the business rule it needs to interpret them. Yet the model about to make that call cannot see a single row. How does it know where to look?

I want to step through this as I would in a Java debugger. Put a breakpoint immediately before the model call and another after Spring has handled the response. At the first breakpoint, inspect the request. At the second, inspect what changed in storage. The difference between those two views explains much of what we mean by *agent memory*.

[Jump to the six-call comparison](#what-survives-across-six-calls) · [Spring pseudocode](#what-spring-has-to-do) · [Open question](#what-if-we-need-two-more-calls)

## The assignment

> Can you investigate whether we have duplicate clients in our client index and establish the scale of the problem?

The User Agent commissions a Data Agent. Both use the [generic agent runtime](../generic-agent/README.md). The child receives a scoped assignment and its own notebook. It starts with no parent conversation history.


```mermaid
flowchart TB
    User[User] --> Parent[User Agent]
    Parent -->|Assignment| Context
    subgraph Child[Data Agent]
        Notebook[(Notebook)] --> Context[Context manager]
        History[(Interaction history)] -->|Last two exchanges| Context
        Context --> Loop[Execution loop]
        Loop --> Tools[Permitted tools]
        Tools -->|Call and result| History
        Tools -->|Update| Notebook
    end
    Loop <--> Model[LLM]
    Tools <--> DB[(Snowflake)]
    Tools <--> Store[(Artefacts and business rules)]
```

This is a worked design example with synthetic data. We use one fixed snapshot, populated Boolean flags and non-null identifiers. Here, “duplicate client” means a client ID with more than one current row. Identifying the same person under different IDs would require a different investigation. We know the rule as readers. The child receives its wording only after asking for it.

## The experiment

I have deliberately limited recent history to **two complete exchanges**. An exchange consists of an assistant tool call and the corresponding tool result. The final answer ends the run. This limit makes forgetting visible in six calls. A production implementation would also account for tokens, response space and provider message rules.

Spring assembles each request in this order.

1. **Fixed context.** Generic instructions, skill, objective, acceptance criteria, reference catalogue and permitted tool definitions.
2. **Working context.** The latest notebook, including an empty notebook at startup. The agent decides when to edit it.
3. **Recent context.** Up to two complete exchanges in chronological order.

The harness retains the full history. Query results are saved as artefacts. A reference identifies material the agent can request. A tool response determines how much of that material reaches the next call. Even a read of the same ID could return a preview, a page or a full object depending on the tool contract.

## Initialisation

The parent submits this definition.


```json
{
  "agentId": "AG-002",
  "parentAgentId": "AG-001",
  "skill": "data-investigation",
  "objective": "Identify duplicate clients and establish the scale of the problem.",
  "acceptanceCriteria": [
    "Quantify duplicate clients.",
    "Apply the approved business definition.",
    "Provide supporting evidence."
  ],
  "references": [
    {
      "id": "REF-001",
      "title": "Client uniqueness business rules"
    }
  ],
  "tools": [
    "describe_schema",
    "execute_sql",
    "notebook_update",
    "memory_read",
    "memory_search"
  ]
}
```

Spring validates access, resolves the skill and opens the workspace. At this point it holds AG-002, notebook v0, an empty history and no query artefacts. The catalogue lists REF-001 by ID and title. The rule itself lives in the business knowledge store.

## Call 1 — Discover the schema

### Before the call

Here is the fixed part of all six requests in simplified, provider-independent form. The identifiers used to manage the run stay with Spring.

**System instructions**


```text
You are an autonomous agent.
Work towards your assigned objective using the available tools.
Maintain a concise working notebook to preserve important information.
Earlier interactions may be removed from context.
Provide supporting evidence for your conclusions.
```

**Skill**


```text
You specialise in data investigation.
Examine data structures, execute SQL queries, investigate discrepancies
and validate findings against applicable business rules.
```

**Assignment**


```text
Identify duplicate clients and establish the scale of the problem.

Acceptance criteria
- Quantify duplicate clients.
- Apply the approved business definition.
- Provide supporting evidence.

Available references
REF-001 — Client uniqueness business rules
```

**Tool definitions**


```json
[
  {
    "name": "describe_schema",
    "description": "List accessible tables and columns",
    "parameters": {}
  },
  {
    "name": "execute_sql",
    "description": "Execute read-only SQL and return a preview and artefact ID",
    "parameters": {
      "sql": "string"
    }
  },
  {
    "name": "notebook_update",
    "description": "Replace your working notebook",
    "parameters": {
      "content": "string"
    }
  },
  {
    "name": "memory_read",
    "description": "Retrieve an authorised artefact or reference",
    "parameters": {
      "id": "string"
    }
  },
  {
    "name": "memory_search",
    "description": "Search accessible stored information",
    "parameters": {
      "query": "string"
    }
  }
]
```

**Variable part of request 1**


```json
{
  "notebook": {
    "version": 0,
    "content": ""
  },
  "messages": []
}
```

### Model response and Spring result

Each pair below shows the model’s request first and the result Spring records after executing it. We will refer to this pair as E1. These messages first become visible together on call 2.


```json
[
  {
    "role": "assistant",
    "tool_call": {
      "id": "CALL-001",
      "name": "describe_schema",
      "arguments": {}
    }
  },
  {
    "role": "tool",
    "tool_call_id": "CALL-001",
    "content": {
      "tables": [
        {
          "name": "CLIENT_MASTER",
          "columns": [
            "CLIENT_ID",
            "CLIENT_NAME",
            "COUNTRY",
            "IS_CURRENT",
            "EFFECTIVE_DATE"
          ]
        }
      ]
    }
  }
]
```

Spring checks the agent’s schema access and obtains the permitted columns. The presence of IS_CURRENT suggests that history may matter. Its meaning still needs checking.

**Stored after call 1** — AG-002, notebook v0, E1 and the REF-001 catalogue entry. No query artefacts yet.

## Call 2 — Find repeated identifiers

**Input** — fixed context, empty notebook v0 and the exact E1 pair above. The schema is now visible to the model.

The model asks the SQL tool to execute this query.


```sql
SELECT
    CLIENT_ID,
    COUNT(*) AS RECORD_COUNT,
    SUM(CASE WHEN IS_CURRENT THEN 1 ELSE 0 END) AS CURRENT_COUNT
FROM CLIENT_MASTER
GROUP BY CLIENT_ID
HAVING COUNT(*) > 1
ORDER BY CLIENT_ID;
```

Spring executes the read and stores all 147 grouped rows as ART-001. Each row represents one repeated ID. These are the first five rows in storage.

| CLIENT_ID | RECORD_COUNT | CURRENT_COUNT |
|---|---:|---:|
| C001 | 3 | 1 |
| C002 | 2 | 2 |
| C003 | 4 | 1 |
| C004 | 2 | 1 |
| C005 | 3 | 2 |

The tool returns only three preview rows. Here is E2 in full.


```json
[
  {
    "role": "assistant",
    "tool_call": {
      "id": "CALL-002",
      "name": "execute_sql",
      "arguments": {
        "sql": "SELECT\n    CLIENT_ID,\n    COUNT(*) AS RECORD_COUNT,\n    SUM(CASE WHEN IS_CURRENT THEN 1 ELSE 0 END) AS CURRENT_COUNT\nFROM CLIENT_MASTER\nGROUP BY CLIENT_ID\nHAVING COUNT(*) > 1\nORDER BY CLIENT_ID;"
      }
    }
  },
  {
    "role": "tool",
    "tool_call_id": "CALL-002",
    "content": {
      "artifactId": "ART-001",
      "rowCount": 147,
      "columns": [
        "CLIENT_ID",
        "RECORD_COUNT",
        "CURRENT_COUNT"
      ],
      "preview": [
        [
          "C001",
          3,
          1
        ],
        [
          "C002",
          2,
          2
        ],
        [
          "C003",
          4,
          1
        ]
      ]
    }
  }
]
```

**Stored after call 2** — AG-002, notebook v0, E1–E2, ART-001 and the REF-001 entry. The artefact holds 147 rows. E2 contains three. On the next call the model can see C002 with two current rows, but it cannot yet tell how common that is.

## Call 3 — Write the notebook

**Input** — fixed context, empty notebook v0, E1 and E2. Both exchanges fit. The model sees the schema, query, result count and preview.

The agent elects to preserve the observation, the reference and the outstanding question. Here is the proposed notebook as Markdown.


```markdown
# Client investigation

## Findings
CLIENT_MASTER contains client records.
147 client identifiers have multiple records.
Some identifiers have multiple current records.
Others appear to contain historical records.

## Evidence
ART-001 contains the grouped client records.

## Outstanding work
- Retrieve the approved uniqueness definition.
- Establish how many repeated identifiers violate the business rule.
```

Spring stores the text as version 1 and acknowledges the update. The exact E3 pair makes a small cost visible.


```json
[
  {
    "role": "assistant",
    "tool_call": {
      "id": "CALL-003",
      "name": "notebook_update",
      "arguments": {
        "content": "# Client investigation\n\n## Findings\nCLIENT_MASTER contains client records.\n147 client identifiers have multiple records.\nSome identifiers have multiple current records.\nOthers appear to contain historical records.\n\n## Evidence\nART-001 contains the grouped client records.\n\n## Outstanding work\n- Retrieve the approved uniqueness definition.\n- Establish how many repeated identifiers violate the business rule."
      }
    }
  },
  {
    "role": "tool",
    "tool_call_id": "CALL-003",
    "content": {
      "status": "SUCCESS",
      "notebookVersion": 1
    }
  }
]
```

**Stored after call 3** — AG-002, notebook versions 0 and 1, E1–E3, ART-001 and the REF-001 entry. Version 1 is current. E1 is now outside the two-exchange window.

On the next two calls the notebook text occurs twice, once in working context and again in the arguments of E3. An implementation can measure that cost before deciding whether to use patch operations. Keep the tool call and result paired when assembling history.

## Call 4 — Retrieve the rule

**Input** — fixed context, notebook v1, E2 and E3. The original schema result has gone. The SQL still names CLIENT_MASTER and the relevant columns. The notebook explains why we need the rule.

The catalogue gives the agent an address. The following exchange, E4, supplies the text.


```json
[
  {
    "role": "assistant",
    "tool_call": {
      "id": "CALL-004",
      "name": "memory_read",
      "arguments": {
        "id": "REF-001"
      }
    }
  },
  {
    "role": "tool",
    "tool_call_id": "CALL-004",
    "content": {
      "id": "REF-001",
      "version": 3,
      "title": "Client uniqueness business rules",
      "content": "A client may have multiple historical records. Each CLIENT_ID must have exactly one current record. Multiple current records constitute a duplicate client record."
    }
  }
]
```

**Stored after call 4** — AG-002, current notebook v1, E1–E4, ART-001 and the catalogue entry. E4 preserves the actual wording and version returned. This matters if the approved rule changes tomorrow.


```mermaid
sequenceDiagram
    participant L as LLM
    participant S as Spring
    participant K as Knowledge store
    participant H as History
    participant C as Context manager
    L->>S: Request REF-001
    S->>K: Resolve authorised reference
    K-->>S: Version 3 and rule text
    S->>H: Append E4
    C->>H: Read two latest complete exchanges
    H-->>C: E3 and E4
    C->>L: Request 5 with rule text
```

The context manager has no special handling for business rules. The normal mechanism for including recent tool results has brought the rule into the request.

## Call 5 — Recover the query result

**Input** — fixed context, notebook v1, E3 and E4. Stop here and inspect the assembled request.

| Question | Where the answer appears |
|---|---|
| How many identifiers repeated? | Notebook v1 records 147 |
| What constitutes a violation? | E4 contains the approved rule |
| Where are the rows? | Notebook v1 names ART-001 |
| Which IDs had two current rows in the preview? | The preview left the window with E2 |
| What was the exact SQL? | E2 remains in storage, outside this call |

The model requests the artefact.


```json
{
  "role": "assistant",
  "tool_call": {
    "id": "CALL-005",
    "name": "memory_read",
    "arguments": {
      "id": "ART-001"
    }
  }
}
```

Spring checks access and returns all 147 rows in this example. The tool result will first enter the model’s input on call 6. With a larger dataset we could expose paging or run an aggregate at the source.

<details>
<summary>Inspect E5 in full, including all 147 synthetic rows</summary>


```json
[{"role":"assistant","tool_call":{"id":"CALL-005","name":"memory_read","arguments":{"id":"ART-001"}}},{"role":"tool","tool_call_id":"CALL-005","content":{"artifactId":"ART-001","columns":["CLIENT_ID","RECORD_COUNT","CURRENT_COUNT"],
"rows":[
["C001",3,1],
["C002",2,2],
["C003",4,1],
["C004",2,1],
["C005",3,2],
["C006",3,1],
["C007",2,1],
["C008",4,1],
["C009",2,1],
["C010",3,1],
["C011",3,1],
["C012",2,1],
["C013",4,1],
["C014",2,1],
["C015",3,1],
["C016",3,1],
["C017",2,1],
["C018",4,1],
["C019",2,1],
["C020",3,1],
["C021",3,1],
["C022",2,1],
["C023",4,1],
["C024",2,1],
["C025",3,1],
["C026",3,1],
["C027",2,1],
["C028",4,1],
["C029",2,1],
["C030",3,1],
["C031",3,1],
["C032",2,1],
["C033",4,1],
["C034",2,1],
["C035",3,1],
["C036",3,1],
["C037",2,1],
["C038",4,1],
["C039",2,1],
["C040",3,1],
["C041",3,1],
["C042",2,1],
["C043",4,1],
["C044",2,1],
["C045",3,1],
["C046",3,1],
["C047",2,1],
["C048",4,1],
["C049",2,1],
["C050",3,1],
["C051",3,1],
["C052",2,1],
["C053",4,1],
["C054",2,1],
["C055",3,1],
["C056",3,1],
["C057",2,1],
["C058",4,1],
["C059",2,1],
["C060",3,1],
["C061",3,1],
["C062",2,1],
["C063",4,1],
["C064",2,1],
["C065",3,1],
["C066",3,1],
["C067",2,1],
["C068",4,1],
["C069",2,1],
["C070",3,1],
["C071",3,1],
["C072",2,1],
["C073",4,1],
["C074",2,1],
["C075",3,1],
["C076",3,1],
["C077",2,1],
["C078",4,1],
["C079",2,1],
["C080",3,1],
["C081",3,1],
["C082",2,1],
["C083",4,1],
["C084",2,1],
["C085",3,1],
["C086",3,1],
["C087",2,1],
["C088",4,1],
["C089",2,1],
["C090",3,1],
["C091",3,1],
["C092",2,1],
["C093",4,1],
["C094",2,1],
["C095",3,1],
["C096",3,1],
["C097",2,1],
["C098",4,1],
["C099",2,1],
["C100",3,1],
["C101",3,1],
["C102",2,1],
["C103",4,1],
["C104",2,1],
["C105",3,1],
["C106",3,1],
["C107",2,1],
["C108",4,1],
["C109",2,1],
["C110",3,1],
["C111",3,1],
["C112",2,1],
["C113",4,1],
["C114",2,1],
["C115",3,1],
["C116",3,1],
["C117",2,1],
["C118",4,1],
["C119",2,1],
["C120",3,1],
["C121",3,1],
["C122",2,1],
["C123",4,1],
["C124",2,1],
["C125",3,1],
["C126",3,1],
["C127",2,1],
["C128",4,2],
["C129",2,2],
["C130",3,2],
["C131",3,2],
["C132",2,2],
["C133",4,2],
["C134",2,2],
["C135",3,2],
["C136",3,2],
["C137",2,2],
["C138",4,2],
["C139",2,2],
["C140",3,2],
["C141",3,2],
["C142",2,2],
["C143",4,2],
["C144",2,2],
["C145",3,2],
["C146",3,2],
["C147",2,2]]}}]
```

</details>

**Stored after call 5** — AG-002, current notebook v1, E1–E5, ART-001 and the catalogue entry. E5 records what the read returned. An implementation can store a reference to the immutable payload and reconstruct the same message when needed.

## Call 6 — Reach a conclusion

**Input** — fixed context, notebook v1, E4 and E5. E3 has left the window. Its lasting effect is the current notebook. The agent wrote that notebook once in the whole investigation.


```mermaid
flowchart TB
    subgraph Stored[Persistent storage]
        Older[E1 to E3]
        Rule[REF-001 v3] --> E4[Rule exchange]
        Rows[ART-001] --> E5[Artefact exchange]
        Book[Notebook v1]
    end
    subgraph Active[Call 6]
        Base[Fixed context] --> Request[Model request]
        Notes[Notebook contents] --> Request
        Evidence[Rule text and 147 rows] --> Request
    end
    Book --> Notes
    E4 --> Evidence
    E5 --> Evidence
    Request --> Answer[Final response]
    style Older fill:#eeeeee,color:#444444
```

The following is the illustrative final model response.


```json
{
  "status": "COMPLETED",
  "result": {
    "repeatedClientIdentifiers": 147,
    "oneCurrentRow": 125,
    "multipleCurrentRows": 22,
    "unresolved": 0
  },
  "evidence": [
    "ART-001",
    "REF-001:v3"
  ],
  "summary": "22 client identifiers have multiple current rows and violate the approved uniqueness rule."
}
```

**Stored after call 6** — AG-002, notebook v1, all five tool exchanges, the final response, ART-001, the rule reference and the completion record. Spring returns the validated result to the parent.

### Check the arithmetic independently

The distinction between records and identifiers matters. C001 has three records and one current row. C002 has two records and both are current. Only C002 belongs in the duplicate count. In this dataset C002, C005 and C128 through C147 make 22 distinct IDs. The remaining 125 repeated IDs each have one current row.

In a real system I would use deterministic code to check the result. Spring could validate the stored rows directly. If the agent asks for a separate SQL aggregation, that costs another tool exchange. Here is the equivalent check with the original grouped query exposed as GROUPED_CLIENTS.


```sql
SELECT COUNT(*) AS REPEATED_IDS,
       SUM(CASE WHEN CURRENT_COUNT = 1 THEN 1 ELSE 0 END) AS ONE_CURRENT,
       SUM(CASE WHEN CURRENT_COUNT > 1 THEN 1 ELSE 0 END) AS DUPLICATES,
       SUM(CASE WHEN CURRENT_COUNT = 0 THEN 1 ELSE 0 END) AS NO_CURRENT
FROM GROUPED_CLIENTS;
```

A missing current row is a separate violation. The original query filters to repeated IDs, so this investigation cannot certify that every single-row ID has a current record. The example establishes the scale of duplicate current records.

## What survives across six calls

### Visible before each model call

| Information | 1 | 2 | 3 | 4 | 5 | 6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Instructions, skill, objective, criteria and tools | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| REF-001 ID and title | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Notebook version | 0 | 0 | 0 | 1 | 1 | 1 |
| E1 · schema response | | ✓ | ✓ | | | |
| E2 · SQL and preview | | | ✓ | ✓ | | |
| E3 · notebook write and acknowledgement | | | | ✓ | ✓ | |
| E4 · approved rule text | | | | | ✓ | ✓ |
| E5 · full artefact contents | | | | | | ✓ |

### Retained after each iteration

| Information | 1 | 2 | 3 | 4 | 5 | 6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Agent definition and reference catalogue | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Schema exchange | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| SQL and preview | | ✓ | ✓ | ✓ | ✓ | ✓ |
| Complete ART-001 | | ✓ | ✓ | ✓ | ✓ | ✓ |
| Notebook v1 | | | ✓ | ✓ | ✓ | ✓ |
| Retrieved rule v3 | | | | ✓ | ✓ | ✓ |
| Artefact read exchange | | | | | ✓ | ✓ |
| Final answer | | | | | | ✓ |

Read down column 5 of the first table. The agent has the business rule and the address of the data. Read across the ART-001 row of the second table. The data has been available since iteration 2. The model only receives the full contents when Spring assembles call 6.

## What Spring has to do

This Java pseudocode shows the assembly step. The two-exchange limit belongs to the experiment.


```java
public ModelRequest buildContext(AgentInstance agent) {
    AgentDefinition definition = agent.definition();
    Notebook notebook = notebookStore.latest(agent.id());
    List<Interaction> history =
        historyStore.lastCompletedInteractions(agent.id(), 2);

    return ModelRequest.builder()
        .systemInstructions(systemInstructions)
        .skill(definition.skill())
        .objective(definition.objective())
        .acceptanceCriteria(definition.acceptanceCriteria())
        .references(definition.references())
        .tools(toolRegistry.availableTools(agent))
        .notebook(notebook)
        .history(history)
        .build();
}
```

The history reader returns complete exchanges in chronological order. The model adapter translates them into the provider’s message format. A production builder must also enforce permissions and input budgets, reserve space for the response and handle oversized tool results.

For the [execution graph](../generic-agent/graphs/graph-integration.md), log the ordered inputs to each call. Here is a compact record for the last request. E4 and E5 refer to the exact messages captured above.


```json
{
  "agentId": "AG-002",
  "call": 6,
  "notebookVersion": 1,
  "exchanges": [
    "E4",
    "E5"
  ],
  "referenceCatalogue": [
    "REF-001"
  ],
  "evidenceInMessages": [
    "REF-001:v3",
    "ART-001"
  ]
}
```

If an answer is wrong, check whether the evidence existed, whether the agent retrieved it and whether the deciding call actually received it. Those checks point to different parts of the implementation.

## What if we need two more calls?

Suppose call 6 requests an ingestion log instead of finishing. Call 7 receives E5 and E6. The exact business rule has dropped out. If call 7 requests a second log, call 8 receives E6 and E7. The 147 rows have gone too. The notebook still names ART-001 and the fixed catalogue still lists REF-001.

The agent could read both again. It could also copy a summary into its notebook, with the risk of losing a qualification. A third possibility is to ask the harness to keep a particular version of a source visible across calls.


```json
{
  "tool": "context.pin",
  "arguments": {
    "reference": "REF-001",
    "version": 3,
    "duration": "UNTIL_RELEASED"
  }
}
```

This proposed tool is outside the five tools used in the example. It would introduce a fourth category, **agent-selected context**. The question worth testing is whether keeping the precise rule visible improves decisions enough to justify the space it occupies on every subsequent call.

Further reading · [Context manager](../generic-agent/components/context-manager.md) · [Data investigation example](../generic-agent/examples/data-investigation.md)
