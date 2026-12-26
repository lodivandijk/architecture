# Worked example — repeated client identifiers

**Illustrative scenario · 26 December 2026**

A user asks whether repeated identifiers indicate duplicate current records. The parent commissions the [investigation](../interactions/agent-creation.md). All data and counts below are synthetic.

## Inputs and acceptance criteria

Snapshot 42 contains record versions. For this example, rule v3 requires exactly one current row per client ID. Two current rows violate that rule. Establish the number of affected identifiers, distinguish historical rows and supply evidence or an unresolved reason for every repeated ID.

## Execution

1. The child reads the schema. It discovers CLIENT_ID and IS_CURRENT on CLIENT_MASTER.
2. It calls the read tool against the pinned snapshot. Query 2 finds 147 repeated identifiers. The notebook records the count and the outstanding question about historical versions.
3. It retrieves rule v3. Query 3 counts current rows within each repeated identifier group.
4. The agent checks coverage and returns a summary plus a reference to per-ID evidence. A missing or ambiguous flag would require explicit handling. The example assumes populated Boolean flags.

```sql
SELECT CLIENT_ID, COUNT(*) AS ROW_COUNT,
       SUM(CASE WHEN IS_CURRENT THEN 1 ELSE 0 END) AS CURRENT_COUNT
FROM CLIENT_MASTER
GROUP BY CLIENT_ID
HAVING COUNT(*) > 1;
```

## Result

```json
{
  "runStatus": "COMPLETED",
  "repeatedIdentifiers": 147,
  "oneCurrentRow": 125,
  "multipleCurrentRows": 22,
  "unresolved": 0,
  "evidence": ["query-2", "query-3", "current-record-rule-v3"],
  "perIdentifierResults": "classification-42"
}
```

The parent checks that the classification contains exactly the same 147 distinct IDs as query 2, each once, and verifies the assignments against query 3. The 22 exceptions establish a record-level rule violation. Establishing whether two different identifiers refer to the same legal entity would require additional evidence.

If query 3 times out, retain query 2 and report the outstanding classification when the retry budget expires. If the desk wants a daily check, place the agreed rule, query and fixtures under version control and evaluate them before scheduling. See [graph integration](../graphs/graph-integration.md).
