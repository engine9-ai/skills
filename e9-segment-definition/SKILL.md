---
name: e9-segment-definition
description: >-
  Choose a set of people with a segment definition: the one standard way to say
  "which people" anywhere in engine9. Use whenever code, a plugin, a worker, a flow,
  a model run, a report, an export, or an MCP question needs to select, filter, count,
  or limit people. That includes deciding who a worker reads, who a plugin acts on, and
  who a segment, list, or audience contains. Use it before writing any SQL that returns
  person_id, any IN (subquery) on person_id, or any UNION of people.
---

# Choose people with a segment definition

**Rule: whenever you need a set of people, write a segment definition. Never hand-write SQL
for it.** That covers code, plugins, workers, flows, models, reports, exports, and
questions through MCP. If you are about to write `select person_id from …`,
`person_id IN (…)`, or `… UNION …` to pick people, stop and write a definition instead.

A segment definition is JSON. engine9 compiles it for whatever holds the data (MariaDB or
MySQL, SQLite, DuckDB files, and other engines later), previews it, counts it, and saves it
as a segment. Hand-written SQL does none of that. It also skips the checks the compiler
makes, and it locks the feature to one database.

## Why this matters

- **It works on any engine.** The same definition compiles for SQL today and for file or
  columnar timelines. SQL written for MariaDB does not.
- **It avoids slow query shapes.** The compiler joins clauses with `id in (…) OR id in (…)`.
  A hand-written `person_id IN (a UNION b)` cannot be optimized in MariaDB: it becomes a
  dependent subquery that runs once per outer row. On a 3.4M-row timeline that query never
  returned. This happened in the ActBlue timeline append fix, and a definition would have
  prevented it.
- **The compiler checks it.** Columns are resolved against the account schema. A bad
  reference fails with a clear error before anything runs.
- **People can see and reuse it.** Preview it with MCP `segment` `command: "preview"` to get
  the SQL, the count, and sample people. Save it as a segment, and reuse published clauses.

## Format

A definition is a tree of clauses.

| Clause | Meaning |
| --- | --- |
| `{ "and": [ … ] }` / `{ "or": [ … ] }` | All of, or any of, the clauses inside. Not both in one object. |
| `{ "path": "<plugin>:segment_definition_clause:<name>", "options": { … } }` | A published clause. Prefer these: discover them with MCP `segmentDefinitionClauses`. |
| `{ "eql": { "table", "columns": ["person_id"], "joins", "conditions" } }` | An EQL query object whose rows are person ids. Use it when no published clause fits. |
| `"exclude": true` on any `path` or `eql` clause | People not in that clause. |

The EQL query object format, including conditions and joins, is
[e9-eql](../e9-eql/SKILL.md).

Example: people with a midnight CRM origin on one code, plus people with entries from one
input:

```json
{
  "or": [
    {
      "eql": {
        "table": "timeline",
        "columns": ["person_id"],
        "joins": [
          { "table": "source_code_dictionary", "join_eql": "timeline.source_code_id=source_code_dictionary.source_code_id" }
        ],
        "conditions": [
          "timeline.entry_type_id=1",
          "date(timeline.ts)=timeline.ts",
          {
            "type": "EQUALS",
            "values": [
              { "ref": { "table": "source_code_dictionary", "column": "source_code" } },
              { "value": { "value": "ActBlue API Donation" } }
            ]
          }
        ]
      }
    },
    {
      "eql": {
        "table": "timeline",
        "columns": ["person_id"],
        "conditions": [
          { "type": "EQUALS", "values": [{ "ref": { "column": "input_id" } }, { "value": { "value": "<input uuid>" } }] }
        ]
      }
    }
  ]
}
```

### Traps

- **Name the table of a joined column.** A `ref` with no `table` is looked up on the base
  table only. Write `{ "ref": { "table": "source_code_dictionary", "column": "source_code" } }`,
  not `{ "ref": { "column": "source_code" } }`. The second fails with
  `no such column: source_code for table timeline`.
- **Put values in typed conditions** (`{ "type": "EQUALS", "values": [ref, { "value": … }] }`)
  rather than building strings with quotes. The compiler escapes them for you.
- **Express "and" across rows correctly.** `{ "and": [A, B] }` means a person matches A
  and matches B, possibly on different rows. When the conditions must hold on the same
  row, put them in one `eql` clause.
- **Do not add a `UNION`** anywhere, including inside an `eql` subquery. Use `or`.

## Use it from code

| Where | How |
| --- | --- |
| Server worker: get the SQL | `personWorker.getSegmentDefinitionSQL({ definition })` (`workers/PersonWorker.js`) |
| Server worker: get the person ids | `resolveSegmentDefinitionPersonIds(worker, definition)` and `buildSegmentDefinition(worker, { definition, person_ids, emails })` from `workers/ModelWorker.js` |
| Read the timeline for those people | Pass the ids as `personIds` to `openTimelineSource` (`workers/model/source.js`). It takes ids, not SQL. |
| A plugin that selects people | Export a function or object that returns a definition, for example `transforms.timelineAppend.definition({ options })`. Never export SQL. |
| A reusable predicate | Publish it in the plugin's `segmentDefinitionClauses.js` (see [create-engine9-plugin](../create-engine9-plugin/SKILL.md#segment-definition-clauses)), then use it by `path`. |
| A saved audience | `segments.js` `definition`, or MCP `segment` `createFromDefinition`. |
| An MCP question ("how many people…") | MCP `segment` `command: "preview"` with the definition. |

Combine the caller's definition with extra conditions by nesting it in `and`/`or`. Don't
edit its SQL.

## Before you finish

- [ ] No SQL string selects people. `grep -n "select person_id\|person_id IN (\|union"` on your change finds nothing new.
- [ ] Every people filter is a definition, resolved through `getSegmentDefinitionSQL` or `resolveSegmentDefinitionPersonIds`.
- [ ] You previewed the definition on a real account (MCP `segment` `preview`) and the count matches what you expect.
- [ ] A test compiles the definition through the real compiler, not only its JSON shape (example: `server/test/segment/source-code-clauses.test.js`).

## Related

- [e9-eql](../e9-eql/SKILL.md) — the EQL query object inside `eql` clauses
- [create-engine9-plugin](../create-engine9-plugin/SKILL.md#segment-definition-clauses) — publishing clauses and segments
- [e9-model](../e9-model/SKILL.md) — model membership clauses
