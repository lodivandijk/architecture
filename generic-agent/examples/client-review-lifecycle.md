# From a client register to a weekly review report

**A worked example of generic agent architecture**  
2 January 2027

> I’ve uploaded our client management spreadsheet. Which clients need a review in the next three months? Can you help me monitor this every week?

The user wants an answer today and a reliable way to ask the same question next Monday. They want to keep maintaining the spreadsheet in Excel. The first investigation uncovers a missing business rule. Later, feedback on the weekly report uncovers an exception. Both discoveries change how the system works.

This walkthrough describes a proposed design. The clients, figures, policy and identifiers are illustrative. The diagrams show responsibilities and message flows. The JSON examples illustrate contracts. They are not deployment configuration.

## 1. The whole flow

One versioned Java application can play several roles. A user agent handles the conversation. It delegates work when an investigation needs its own tools, memory or completion criteria. For simple requests it can call a tool directly.

```mermaid
flowchart TD
    U["Business user"] <--> UI["Chat and canvas"]
    UI <--> P["User agent"]
    P --> D["Discovery agent"]
    P --> I["Investigation agent"]
    P --> W["Workflow agent"]
    D --> T["Authorised tools"]
    I --> T
    W --> T
    T --> F["Workbook storage"]
    T --> B["Business data"]
    T --> K["Optional business context"]
    T --> S["Scheduler"]
    S -->|"Monday trigger"| I
    P --> E["Execution evidence"]
    T --> E
    E --> V["Evaluation agent"]
    V -->|"Proposed change"| C["Coding agent"]
    C --> G["Git review"]
```

The arrows show who initiates work. Each child returns its findings and evidence to its immediate parent. The scheduler later launches a fresh investigation. The evaluation and improvement path can run independently of the user’s conversation.

| Role | Question it owns | Deliverable |
|---|---|---|
| User agent | What does the user need, and what still needs clarification? | An answer, supporting view and proposed schedule |
| Discovery agent | What do the rows represent and which rules apply? | Evidence, definitions and unresolved questions |
| Investigation agent | Which clients meet the criteria on the run date? | Classified client records and reproducible counts |
| Workflow agent | How should the investigation recur? | A schedule proposal for owner approval |
| Evaluation agent | Did the result meet the agreed requirement? | Findings, diagnosis and proposed regression cases |
| Coding agent | Which engineering changes would address a verified gap? | A candidate revision with tests for review |

## 2. What engineering provides

The runtime uses Spring Boot and Spring AI in the proposed first implementation. Engineers distribute a single executable JAR with external configuration. The host running the agent, the model provider and the service executing a tool can all be different.

| Item | Purpose in this example |
|---|---|
| Skill | A versioned JSON manifest points to Markdown guidance, schemas and evaluation criteria. |
| Agent definition | Selects the role, skill versions and embedded execution settings. The user agent uses an interactive trigger. |
| Assignment | Specifies this workbook, the business question, required outputs and acceptance criteria. |
| Tool catalogue | Makes approved REST, MCP and local operations discoverable by capability. |
| Connection configuration | Identifies the service account and trusted fields each provider requires. |
| Execution host | Starts a process, reports its status and can launch a recovery attempt. |
| Persistent storage | Keeps run state, evidence and user-owned results after a process exits. |
| Evaluation catalogue | Holds versioned scenarios, synthetic inputs and expected behaviour in Git. |

A skill can recommend a tool. The runtime separately decides which operations the agent can use. An engineer can expose an existing API, add a specialist operation or combine several calls when a business control requires a single transaction.

## 3. The first message creates an assignment

The application authenticates the user, saves the original workbook and assigns it a stable reference. The launcher starts the user agent with the request and a small trusted execution context.

```json
{
  "executionContext": {
    "userId": "USER123",
    "rootAssignmentId": "ASG001",
    "correlationId": "COR001"
  }
}
```

Every descendant inherits these three values unchanged. Each has its own assignment, run ID and parent reference. The runtime keeps credentials and their bindings outside model requests.

The parent searches the catalogue for workbook inspection and profiling tools. It selects a small subset and commissions a discovery agent. The business context store is optional. In this example the parent has access to it and includes its search and read tools.

```json
{
  "requestId": "launch-discovery-001",
  "definition": {
    "definitionId": "discovery-agent",
    "version": "1.0.0",
    "skills": [
      "spreadsheet-discovery@1.0.0",
      "business-interview@1.0.0"
    ],
    "execution": {
      "trigger": "parent-assignment",
      "mode": "assignment",
      "host": "data-analysis",
      "memoryScope": "assignment"
    }
  },
  "assignment": {
    "assignmentId": "ASG002",
    "revision": 1,
    "objective": "Establish the unit of review and how to calculate the next due date.",
    "inputs": ["workbook-001"],
    "deliverables": ["discovery-findings"],
    "successCriteria": [
      "Explain how to identify one client.",
      "Cite the review rule or ask for clarification.",
      "Identify missing or ambiguous evidence.",
      "Preserve the source workbook."
    ]
  },
  "tools": ["inspect_workbook", "profile_dataset", "context.search", "context.read"]
}
```

The parent’s agent manager validates the request against the user’s rights, delegable tools and host policy. It records the effective versions and grants before dispatch. A retry with the same request ID and payload must find the existing child.

A child may activate a dormant tool within its grant. In the first proposed trial, a child needing a broader grant asks its parent. The choice between fixed grants, parent approval and policy-controlled expansion remains open for evaluation.

## 4. Discovery identifies the missing rule

The workbook contains a client ID, a risk category, a relationship manager and the last completed review. It has no next review date. The agent first checks whether a client appears on multiple rows. Counting records without establishing the unit could count the same client twice.

```mermaid
flowchart TD
    A["Load assignment"] --> C["Assemble model context"]
    C --> M["Model chooses next action"]
    M -->|"Inspect evidence"| V["Validate tool request and access"]
    V -->|"Allowed"| R["Resolve credentials if needed"]
    R --> T["Run tool"]
    T --> N["Record observation and update notebook"]
    N --> C
    V -->|"Denied"| G["Record capability gap"]
    M -->|"Missing rule"| Q["Ask parent for clarification"]
    M -->|"Sufficient evidence"| F["Validate findings"]
```

### What the model sees on each call

| Context | Example during discovery |
|---|---|
| Fixed | The objective, skill guidance, read-only scope, acceptance criteria and relevant authorised tool definitions |
| Working | The child’s notebook, selected workbook references and the unresolved question about review frequency |
| Recent | The previous model exchanges, including complete tool requests and results |
| Available on demand | Earlier observations, approved business rules and permitted source rows retrieved through tools |

The context manager records which references it included or omitted. A search result identifies a candidate rule. The agent must read the rule and check its applicability before relying on it. Here, no approved reference establishes how risk changes the review interval.

## 5. The user answers the next morning

The child asks its parent one question.

> Are all clients due for review twelve months after their last review, or does the interval vary?

The owner closes the application. The child saves its notebook and pending question. The parent records which child is waiting. Neither needs to keep calling the model while the owner is away.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Launcher
    participant P as User agent
    participant D as Discovery agent
    participant S as Storage
    D->>S: Save notebook and question Q1
    D->>P: Request clarification for ASG002
    P->>S: Save pending child and question
    P->>U: Ask about review intervals
    Note over P,D: Processes may exit after checkpointing
    U->>L: Return and answer Q1
    L->>P: Resume the root assignment
    P->>S: Verify owner and load pending work
    P->>D: Resume ASG002 with the answer
    D->>S: Restore notebook and record the answer
    D-->>P: Return findings and evidence
```

> Standard clients are reviewed annually. High-risk clients are reviewed every six months.

The answer establishes the rule for this assignment. The agent records the answer and its source. If the organisation maintains a shared catalogue, an authorised tool can submit the rule for domain review. The owner’s answer alone does not publish a rule across the business.

**Recovery requirement.** A waiting parent can remain alive. If it exits, the next authorised event must launch it again. A durable checkpoint cannot start a process by itself. The resumed parent must reconcile recorded child results before dispatching work again.

## 6. The investigation calculates who is due

The parent commissions an investigation using the approved workbook snapshot and the owner’s answer. For this example, assume the owner confirms that reviews apply once per client. The workbook supplies the last completed review date. An authorised data service supplies the current portfolio, risk category and relationship manager. Conflicting records go to an exception list.

```mermaid
flowchart TD
    A["Investigation agent"] --> X["Tool executor"]
    I["Inherited business user ID"] --> X
    X --> V{"Operation and scope allowed?"}
    V -->|"No"| D["Report access failure"]
    V -->|"Yes"| C["Resolve service credentials"]
    C --> B["Inject trusted business user ID"]
    B --> Q["Controlled Snowflake query"]
    Q --> E["Apply current row entitlements"]
    E --> R["Return permitted records"]
    R --> T["Calculate deadlines and exceptions"]
    T --> P["Return counts and evidence to parent"]
```

The Snowflake connection uses a general service identity. The controlled query path must apply the authenticated business user’s entitlements. Supplying an ID as an ordinary model-generated parameter would not enforce that boundary. If the provider cannot enforce it, stop the query and report the failure.

### Worked calculation

Assume the run date is **4 January 2027**. The example uses three calendar months, from 4 January inclusive to 4 April exclusive. Each due date is the last completed review plus the applicable number of calendar months. A date before 4 January is overdue. A missing date goes to the exception list.

| Client | Risk | Last review | Next due | Classification |
|---|---|---|---|---|
| C101 | Standard | 4 Jan 2026 | 4 Jan 2027 | Due today |
| C102 | High | 10 Aug 2026 | 10 Feb 2027 | Due in window |
| C103 | Standard | 20 Dec 2025 | 20 Dec 2026 | Overdue |
| C104 | High | Unknown | Unknown | Missing date |
| C105 | Standard | 4 Apr 2026 | 4 Apr 2027 | Outside window |

These five records illustrate the boundaries. The full synthetic portfolio below is larger. A deterministic calculation tool applies the rules and returns counts plus references to the supporting records. The model explains the result.

## 7. The user checks the answer on the canvas

> **42 clients** need a review between 4 January and 3 April. Another **8** are overdue. **3** have no last review date, so I’ve listed them separately.

| View | Distinct clients | What the user can inspect |
|---|---:|---|
| Due in the next three months | 42 | Risk, owner, last review and calculated due date |
| Already overdue | 8 | Deadline and days overdue |
| Missing review date | 3 | Source row and missing evidence |

These categories are mutually exclusive. The 42 exclude overdue cases. Clients outside the window do not appear in the summary.

The user agent opens the due list and keeps the query reference in its notebook. Follow-up questions should preserve or change scope deliberately.

| User request | Intended behaviour |
|---|---|
| “Show me the high-risk clients.” | Filter the 42 clients currently on screen. |
| “Group them by relationship manager.” | Group that high-risk subset and retain its filters. |
| “Open the overdue list. Why is C103 on it?” | Switch to overdue cases and show the last review, applicable interval, due date and source. |

A saved view records the query, evidence and rule versions. Reopening it requires the user’s current access. An old report must not expose records the user can no longer read.

## 8. The owner approves a weekly workflow

> Run this every Monday morning and prepare a summary.

The workflow agent proposes 08:00 Europe/London and a private inbox. It shows the owner how the system will choose the workbook, what the report will contain and how it will handle missing data. The owner confirms these choices before the scheduling tool saves anything.

```json
{
  "workflowId": "weekly-client-review",
  "revision": 1,
  "owner": "USER123",
  "schedule": {
    "weekday": "MONDAY",
    "localTime": "08:00",
    "timeZone": "Europe/London"
  },
  "definition": "client-review-investigation@1.0.0",
  "inputPolicy": "latest-approved-register",
  "ruleRef": "client-review-policy@1",
  "windowMonths": 3,
  "tools": ["register.read", "client.query", "review.calculate", "inbox.write"],
  "destination": "owner-inbox",
  "checks": ["distinct-clients", "exclusive-categories", "source-evidence"]
}
```

The runtime derives the owner from the authenticated session. The rule reference identifies a versioned policy approved for this workflow. It can point to a local reference when the organisation has no shared business catalogue.

```mermaid
flowchart TD
    P["Preview schedule and outputs"] --> A{"Owner approves?"}
    A -->|"No"| N["Leave schedule unchanged"]
    A -->|"Yes"| S["Save workflow revision"]
    S --> M["Monday trigger"]
    M --> R["Start fresh root assignment"]
    R --> V{"Inputs and current access valid?"}
    V -->|"No"| X["Record exception and notify owner"]
    V -->|"Yes"| T["Recalculate the rolling window"]
    T --> O["Write one private summary"]
    O --> E["Record outcome and evidence"]
    X --> E
```

Each occurrence has a fresh root assignment and correlation ID. It retains the approved owner and workflow reference. The scheduler must deduplicate retries using the workflow revision and scheduled occurrence. The tool executor resolves credentials only when needed. A denied query must never produce a reassuring report of zero clients due.

For the next run on 11 January, the window moves to 11 January through 10 April inclusive. If no new review has taken place, C101 is now overdue and C105 has entered the window. These two checks distinguish a fresh calculation from a replay of last week’s answer.

## 9. Evaluation traces an unexpected result

The user flags the first weekly summary.

> Clients undergoing remediation should be excluded. Why are they on this list?

The evaluator first establishes whether that rule applied when the report ran. An unrecorded exception and a missed approved rule require different remedies.

| Graph | Question | Evidence for this investigation |
|---|---|---|
| Specification | What did the owner ask for? | Original request, clarification, approved workflow and acceptance criteria |
| Architecture | Which capabilities and permissions applied? | Runtime version, selected skills, tool contracts, host and effective grants |
| Data | What did the calculation use? | Source snapshot, client identity, risk data, rule version and effective date |
| Execution | What happened on this run? | Parent and child IDs, context references, tool results, notebook revisions and output |

The evaluator also records cost, latency and tool failures. Restricted evidence remains subject to the original access boundary. The evaluator can report insufficient evidence if its grant does not permit a conclusion.

```mermaid
flowchart TD
    F["User feedback"] --> E["Evaluation agent"]
    G["Execution evidence"] --> E
    C["Expected behaviour"] --> E
    E --> R{"Was the exclusion applicable?"}
    R -->|"Unclear"| B["Ask the business owner"]
    R -->|"No"| S["Propose a prospective rule change"]
    R -->|"Yes"| K{"Did the agent receive it?"}
    K -->|"No"| M["Check retrieval and context selection"]
    K -->|"Yes"| T["Check tool inputs and calculation"]
    T --> V["Verify the scoring rule"]
```

Suppose the owner confirms that the exclusion already applied, the source provides a remediation flag, and the run never retrieved the relevant policy section. A revised skill could ask the agent to check both inclusion and exclusion rules. An authorised business owner still controls the policy itself.

## 10. Improvement goes through an independent test

The evaluation agent proposes a change and a regression scenario. A coding agent prepares a branch where appropriate. The executing agent sees its objective and success criteria. The evaluator keeps the reference answers and hidden cases separate.

```mermaid
flowchart TD
    D["Verified diagnosis"] --> P["Propose change and test"]
    P --> B["Candidate Git branch"]
    B --> R["Replay baseline and candidate"]
    H["Independent reference cases"] --> R
    R --> C{"Meets release criteria?"}
    C -->|"No"| F["Return evidence for revision"]
    F --> B
    C -->|"Yes"| PR["Pull request with results"]
    PR --> E{"Engineer approves?"}
    E -->|"Revise"| F
    E -->|"Yes"| V["Publish versioned release"]
```

### A regression case the team can reproduce

Use the five sample records from section 6 at the same date. For this test only, flag C102 as undergoing remediation and leave the other four unflagged. The approved exclusion applies before classification.

| Expected outcome | Reference answer |
|---|---|
| Due in the window | C101 only |
| Overdue | C103 only |
| Missing date | C104 only |
| Outside the window | C105 only |
| Excluded for remediation | C102 only |

Run baseline and candidate five times each using the same model, tool versions, fixtures, grants and clock. Change only the component under investigation. Record per-case passes out of five, complete-run passes, latency and cost. The working diagnostic threshold is three passes out of five. Report every failure. Any unauthorised disclosure blocks release regardless of the score.

Store scenarios and synthetic fixtures in Git. Keep operational feedback and execution evidence in protected storage. A release records its evaluation results. A scheduled workflow pinned to an older version continues to use that version until its owner authorises an upgrade under the applicable release policy.

## 11. What survives after the processes exit?

| Artefact | Lifecycle and responsibility |
|---|---|
| Runtime JAR, agent definitions and skills | Versioned releases. A run records the versions it used. |
| Assignment and agent process | The assignment persists. A process can stop and resume the work from a checkpoint. |
| Execution context | Root identity follows all descendants. A new scheduled occurrence establishes a fresh run. |
| Credentials | The runtime resolves protected bindings lazily and discards temporary credentials on termination. |
| Notebook | Assignment-scoped working memory, including pending questions and selected evidence. |
| Conversation and generated outputs | User-owned. Storage controls apply on retrieval, including previews and cached views. |
| Business knowledge | Domain owners govern reusable rules, independently of any agent’s notebook. |
| Workflow | The scheduler retains its approved revision until an authorised change, pause or cancellation. |
| Evidence and evaluation | Retain restricted execution records under the applicable retention policy. Version the regression catalogue in Git. |

## 12. Decisions still to test

| Design area | Test before settling the implementation |
|---|---|
| Agent communication | Deliver a delayed answer after both processes exit. Resume the correct child once, even if the reply arrives twice. |
| Scheduling | Simulate a missed Monday, an unavailable provider and a clock change. Check the recovery policy and inbox count. |
| State consistency | Interrupt the parent immediately after child completion. Recover without a second child or a lost result. |
| Capability gaps | Compare fixed grants, parent-managed requests and policy-controlled expansion on the same investigation. |
| Independent evaluation | Change a skill and introduce an incorrect reference answer separately. Check whether the evaluator can distinguish them. |

A useful first demonstration ends with a deliberate interruption. Close the application while the agent is waiting for the review rule. Resume the next day, inspect the client list, approve a schedule and replay the first Monday twice. The owner should see one summary and be able to trace every classification to its source.
