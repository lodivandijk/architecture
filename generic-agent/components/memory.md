# Memory

**In development · 2 January 2027**

A notebook should let a resumed agent identify its current question, what it has established and where to look next. A revised conclusion must remain traceable to its original observations.

| Scope | Lifetime | Example |
|---|---|---|
| Active context | One inference | Selected query rows |
| Working memory | Individual run, including suspension | Investigation notebook |
| Shared task memory | Related authorised runs | Published child findings |
| Domain knowledge | Across tasks under retention policy | Approved current-record definition |

## Agreed initial notebook contract

Each executing agent owns a private notebook. The model chooses when to edit it. Spring stores the following two fields together.

```json
{
  "content": "## Investigation\n147 IDs repeat. See ART-001 for rows. Check the current-record rule.",
  "activeReferences": [
    {"source": "context_graph", "id": "CG-002", "version": 3}
  ]
}
```

The Markdown can mention ART-001 without loading its rows. The structured entry requests the exact text of CG-002 v3 on every subsequent call. Remove the entry when the text is no longer needed. An empty list releases all selections. A short fact can go directly in the notes. Select a source when exact wording matters.

The harness stores run ID, revision, previous revision, timestamp, originating call and size separately. Apply edits against an expected revision. Reject stale edits and return the current revision for reconciliation. Preserve previous versions and original evidence independently. Reconstruct a resumed run from its committed revision and complete pending exchanges.

## Publishing a finding

Markdown lets an agent organise material according to the task. Typed entries make it easier to check coverage and follow evidence links. A separate publication contract can give shared findings a predictable shape. The following candidate entry illustrates the boundary.

```json
{
  "id": "finding-2",
  "revision": 1,
  "kind": "observation",
  "statement": "147 identifiers occur more than once",
  "evidence": ["query-2"],
  "openQuestion": "Which rows represent historical versions?"
}
```

The notebook might separately contain the hypothesis that a source replay caused duplication. Test it against delivery records before publishing it as a conclusion. When evidence changes, preserve previous revisions and link the correction. The harness records original tool outputs independently.

## Retrieval and sharing

The MVP keeps notebooks assignment-scoped and conversations and generated outputs private to the initiating user. Storage controls apply to every retrieval. Follow the [persistence rules](execution-context.md#persistence-and-retrieval) for sensitive references, caches and revocation.

Candidate operations include listing, searching, reading, recording, revising and archiving entries. Use expected revisions on updates. An agent publishes selected findings to task memory. The [Context Harvester Agent](context-harvester.md) could propose a domain rule with evidence, scope and provenance for review. Promotion requires the relevant domain authority.

## Evaluation

Compare free-form, typed and hybrid notebooks on resumption after a long interruption. Can a fresh worker recover the outstanding question, identify a superseded claim and retrieve the primary evidence? Record the cost of maintaining each representation. See [context assembly](context-manager.md).
