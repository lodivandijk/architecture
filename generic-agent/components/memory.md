# Memory

**Exploratory · 26 December 2026**

A notebook should let a resumed agent identify its current question, what it has established and where to look next. A revised conclusion must remain traceable to its original observations.

| Scope | Lifetime | Example |
|---|---|---|
| Active context | One inference | Selected query rows |
| Working memory | Individual run, including suspension | Investigation notebook |
| Shared task memory | Related authorised runs | Published child findings |
| Domain knowledge | Across tasks under retention policy | Approved current-record definition |

## Notebook alternatives

Markdown lets an agent organise material according to the task. Typed entries make it easier to check coverage and follow evidence links. A hybrid would allow free-form notes and require structure when publishing a finding. The following candidate entry illustrates the boundary.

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

Candidate operations include listing, searching, reading, recording, revising, pinning and archiving entries. Use expected revisions on updates. An agent publishes selected findings to task memory. A harvesting agent could propose a domain rule with evidence, scope and provenance for review. Promotion requires the relevant domain authority.

## Open question

Compare free-form, typed and hybrid notebooks on resumption after a long interruption. Can a fresh worker recover the outstanding question, identify a superseded claim and retrieve the primary evidence? Record the cost of maintaining each representation. See [context assembly](context-manager.md).
