# Skills, agent definitions and assignments

**Design contract · 1 January 2027** · [ADR-004](../decisions/ADR-004-skills-and-assignments.md)

An agent can learn how to investigate a workbook from a skill. The assignment identifies the particular workbook and question. The commissioning agent chooses which tools to delegate. The executor checks access before every operation.

```mermaid
flowchart TD
    S["Versioned skills"] --> D["Agent definition"]
    D --> R["Resolve run"]
    A["Assignment"] --> R
    P["Commissioning agent"] --> A
    P --> T["Requested tools"]
    T --> G["Check delegation"]
    E["Engineer policy"] --> G
    G --> R
    R --> C["Context manager"]
    R --> X["Tool executor"]
    E --> X
```

## Skill package

Store an immutable release in Git independently of the executable. A release includes the manifest and everything it references. Resolve references inside that release. Record the release version and content digest. A change to instructions, schemas, examples or evaluation material requires a new release.

```json
{
  "skillId": "spreadsheet-discovery",
  "version": "1.0.0",
  "description": "Investigate how a workbook supports an existing business process.",
  "direction": "SKILL.md",
  "references": ["references/methodology.md"],
  "toolGuidance": [
    {
      "toolId": "inspect_workbook",
      "guidance": "Look for repeated headers and hidden data before identifying record boundaries."
    }
  ],
  "schemas": {
    "workingMemory": "schemas/investigation.schema.json",
    "outputs": {"findings": "schemas/findings.schema.json"}
  },
  "evaluation": "evaluation/criteria.json"
}
```

The example paths describe a proposed package layout. Markdown supplies the method. Keep essential direction in fixed context and make detailed references retrievable. Record the excerpts actually included. The working schema can structure hypotheses, evidence and open questions within the existing notebook. A findings schema describes the output shape. Neither schema selects a database, creates a table or permits a write.

If a preferred tool is missing, use an authorised equivalent when it meets the assignment. If the objective cannot be met, report the missing capability and identify the affected deliverable. A tool required by the commissioning request must resolve before launch. A recommendation in a skill never imposes this condition.

## Agent definition

```json
{
  "definitionId": "discovery-agent",
  "version": "1.0.0",
  "direction": "Investigate existing workflows and explain unresolved assumptions.",
  "skills": ["spreadsheet-discovery@1.0.0", "business-interview@1.2.0"],
  "execution": {
    "trigger": "parent-assignment",
    "mode": "assignment",
    "host": "default",
    "model": "default",
    "memoryScope": "assignment"
  }
}
```

Reuse a definition by reference or let the parent compose one inline. Pin each selected skill independently. Namespace specialist notebook sections and output schemas by skill ID. If two skills impose incompatible requirements on a shared deliverable, return the conflict for clarification before producing a result. Never let list order decide which contract wins.

## Assignment and delegation

The launch request binds three inputs together. The assignment describes the work. Tool requests and execution overrides travel alongside it. The [agent manager](../interactions/agent-creation.md) validates the request and assigns run identity.

```json
{
  "requestId": "launch-42",
  "definition": "discovery-agent@1.0.0",
  "assignment": {
    "assignmentId": "discovery-42",
    "revision": 1,
    "objective": "Explain why client identifiers repeat.",
    "inputs": ["client-register-snapshot-42"],
    "deliverables": ["spreadsheet-discovery.findings"],
    "successCriteria": ["Classify each repeated key with evidence or mark it unresolved."]
  },
  "tools": ["inspect_workbook", "query.read"],
  "executionOverrides": {"host": "data-analysis"}
}
```

Use the same definition for snapshot 43 with a new assignment and request ID. The previous run's grant is never inherited. Keep the initiating identity, actual grants and environment bindings outside the skill.

## Resolving a run

1. Resolve platform defaults, then the definition's execution block, then explicitly permitted per-launch overrides. Reject unknown or forbidden overrides. Resolve host and model aliases through approved configuration. An override cannot supply credentials, change principal or bypass policy.
2. Expand requested [tool groups](connections.md). Restrict operations and resource scopes to the initiating user's rights, the parent's delegable tools and host policy. A tool the parent can invoke may still be unavailable for delegation. Check required capabilities before dispatch.
3. Persist a run snapshot containing the exact definition, skill versions and digests, assignment revision, resolved execution settings, runtime version, tool contracts and granted scopes. Record references to protected resources without secrets. Show only effective callable tools to the model.
4. Before each call, recheck current authority against that snapshot. Resume with the pinned versions and revalidate access. Revocation takes effect immediately. New grants require explicit authorisation and a recorded revision. If a pinned version is unavailable, report it rather than silently substituting another.
5. Validate results against the bound schemas. The persistence tool selects an approved mapping for a generic JSON store or a structured destination. Validate the destination and write mode independently. Without write access, return findings through the authorised result channel if the assignment permits it. Otherwise report incomplete persistence.

## Interactive invocation

```json
{
  "definitionId": "user-agent",
  "version": "1.0.0",
  "direction": "Maintain the user conversation and delegate bounded investigations.",
  "skills": ["user-interaction@1.0.0", "agent-commissioning@1.0.0"],
  "execution": {
    "trigger": "user-message",
    "mode": "interactive",
    "host": "default",
    "model": "default",
    "memoryScope": "conversation",
    "interfaces": {"input": "chat", "output": ["chat", "canvas"]}
  }
}
```

The launcher authenticates the user and binds the conversation to its owner and workspace. It restores authorised conversation context. A reply to a pending question resumes that assignment. A new objective creates another assignment with its own notebook and lifecycle. Chat and canvas adapters still require authorised operations.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Launcher
    participant A as Generic runtime
    participant S as Persistent storage
    U->>L: Send message
    L->>A: Start interactive invocation
    A->>S: Load scoped session and pending work
    S-->>A: Return authorised state
    A->>S: Checkpoint result or waiting state
    A-->>U: Respond through the interface
    Note over A: Process may exit
    U->>L: Reply to the open question
    L->>A: Resume the same assignment
    A->>S: Restore checkpoint and recheck access
```

A scheduled or event-driven launcher can supply its own authorised trigger in the same model. Keep configuration inline initially. Evaluate shared profiles only when real deployments show repeated settings or independent ownership.

## Acceptance scenarios

| Scenario | Expected evidence |
|---|---|
| One definition, two workbooks | Distinct run IDs, input scopes and notebooks with the same pinned skills |
| Skill recommends a forbidden tool | No callable descriptor or dispatch. Use an approved alternative or return a gap. |
| Parent can use a tool but cannot delegate it | Child receives no grant even if its skill lists the tool |
| Valid findings request a forbidden write | Validation passes, executor denies persistence and the result records the denial |
| A skill changes during a suspended investigation | Resume with the original digest. A new run can opt into the new release. |
| A user returns after process exit | Restore only the authorised conversation and resume pending work once |
| Host override conflicts with policy | Reject before launch and record the decision |
| Evaluation compares two skill versions | Hold assignment, model and tools constant and link results to both release digests |
