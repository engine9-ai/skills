---
name: e9-attribution-debug
description: >-
  Start here for "attribution isn't working", "attributed revenue is zero",
  "revenue isn't being credited to our emails / texts / ads", or "the jobs are
  running but there's no attribution". Triage in order: (1) which warehouse
  the account is on (engine9 tables or legacy `{prefix}_*` tables), (2) read
  job OUTPUT, not job status — green jobs routinely skip work
  (`skipped`, `missing_legacy_tables`, `no_messages`, `no_transaction_table`),
  (3) coverage by channel: is every channel that brings in money loaded as
  messages, and (4) only then the last-click A–F pipeline in e9-source-code.
  Use for any last-click attribution complaint before reading code.
---

# Debugging attribution

"Attribution isn't working" is one of the most common requests. It almost
never means attribution code is broken. Usually one of three things is true:
the jobs are green but skipped the work, the channel that raised the money
has no messages loaded, or the codes on the two sides do not match. This
skill finds which one, in that order. It covers **last click**: a
transaction credited to a message. For First Touch or "original revenue",
read [e9-first-touch-vs-last-click](../e9-first-touch-vs-last-click/SKILL.md).

## Quick reference

| Step | Question | Where |
| --- | --- | --- |
| 1 | Which tables does this account use? | [Find the warehouse](#1-find-the-warehouse) |
| 2 | Did the jobs do the work, or skip it? | [Read job output, not status](#2-read-job-output-not-status) |
| 3 | Which channels have money but no messages? | [Coverage by channel](#3-coverage-by-channel) |
| 4 | For one code: where does the chain break? | [e9-source-code A–F](../e9-source-code/SKILL.md#last-click-pipeline-debug-af) |
| 5 | Attributed rows exist, but reports show $0 | [Rollup](#5-attributed-rows-exist-but-revenue-shows-zero) |

Rule: Do the steps in order. Steps 2 and 3 settle most reports in two
queries, before any per-code digging.

Rule: Never read or join the `message` table. It is a deprecated fork and is being removed; its ids match nothing. Message identity is `global_message`: the transaction table's `final_message_id` / `recommended_message_id` (UUID) join `global_message.id`, and the integer `message_id` is the key the summary views and source-code tables use.

Rule: "The jobs are running" is not evidence. A run can be COMPLETED with
every useful step skipped. Read each step's output.

## Workflow

### 1. Find the warehouse

Run `sql` `command: tables` with `filter: "transaction"`.

| You see | Warehouse | Tables to use |
| --- | --- | --- |
| `transaction_summary`, `message_source_code`, `global_message_summary` | engine9 | As written in [e9-source-code](../e9-source-code/SKILL.md) |
| Many `<prefix>_transaction`, `<prefix>_global_message`… (shared database, often `missioncontrol`); `transaction_summary` does not exist | Legacy Frakture | The legacy map below, with this account's prefix (often the `account_id`, e.g. `dgfg_`) |

Legacy map (replace `p_` with the prefix):

| Step | engine9 | Legacy |
| --- | --- | --- |
| Transaction and its code | `transaction_summary.transaction_source_code` | `p_transaction.source_code` |
| Message codes | `message_source_code` | `p_message_source_code` (`bot_id`, `message_id`, `source_code`) |
| Message publish date | `message_source_code.publish_date` | `p_global_message.publish_date` |
| Attribution result | `transaction_summary.recommended_message_id` | `p_attribution` (`transaction_bot_id`, `remote_transaction_id`, `recommended_message_id`) |
| Rollup | `global_message_summary.attributed_revenue` | `p_global_message_stats.attributed_revenue` |

Rule: A legacy account lists every client's tables in the shared database.
Filter by the prefix and never query another prefix.

### 2. Read job output, not status

List recent runs with `task` `action: list`, `search: "attribut"` (the
transaction load contains the `attribute` step) and
`include_task_runs: ["label","method","state_name","output","errors"]`.
The response is large. Save it and pull `output` per task.

| Output says | Means |
| --- | --- |
| `attribute` → `attribution.records: 0` | Nothing matched a loaded message. Go to step 3 |
| `attribute` → `message_stats.no_messages: true` while `message_source_code` has recent messages | The rollup skipped, usually because `transaction_metadata` is missing (legacy). Go to step 5 |
| `skipped: true, missing_legacy_tables: [...]` | The step needs tables this account never got. It did nothing and still reported success |
| `importTransactions` → `no_transaction_table: true`, `records: 0` | Transactions never reached engine9's own tables |
| `pushAttribution` → `no_push_message_attribution: true` | Nothing to push back to the platform (normal when there is no attribution) |
| `errors` set, or state FAILED | A real failure. Read the log (`action: log`) |

Write down every skipped step and its reason. A missing table is a setup
problem for an engineer (the note names the fix, e.g.
`ensureGlobalSchemas({ legacy: true })`), not something to rerun.

### 3. Coverage by channel

Attribution can only credit a message that engine9 has loaded. Group the
transactions by channel (the code's prefix: `EM` email, `P2P`/`SMS` texts,
`AD` ads…) and count how many carry a code that appears on any message.

```sql
-- legacy shown; engine9: transaction_summary.transaction_source_code and message_source_code
SELECT SUBSTRING_INDEX(COALESCE(NULLIF(t.source_code, ''), '(blank)'), '_', 2) AS channel,
       COUNT(*) AS transactions,
       SUM(t.amount) AS revenue,
       SUM(EXISTS (SELECT 1 FROM p_message_source_code m
                   WHERE m.source_code = t.source_code)) AS code_on_a_message,
       SUM(EXISTS (SELECT 1 FROM p_attribution a
                   WHERE a.remote_transaction_id = t.remote_transaction_id
                     AND a.recommended_message_id IS NOT NULL)) AS attributed
FROM p_transaction t
WHERE t.ts >= NOW() - INTERVAL 60 DAY
GROUP BY 1
ORDER BY revenue DESC
LIMIT 50;
```

Then list which platforms load messages:
`SELECT bot_id, COUNT(DISTINCT message_id) FROM p_message_source_code GROUP BY 1`.

| Pattern | Cause | Fix |
| --- | --- | --- |
| A channel has revenue and `code_on_a_message = 0` | That channel's platform (texting tool, ad account) is not connected as a message source | Connect that platform and load its messages. Nothing on the transaction side will fix it |
| `code_on_a_message` ≈ `attributed` | Attribution works for that channel | Not a bug for that channel |
| `code_on_a_message` > `attributed` | Codes match but the join failed | Step 4 for one code (dates, overrides) |
| A channel's codes look nearly like message codes (case, suffix, `?amount=15`) | Coding mismatch at the link or payment platform | Step 4, A–B |

Rule: Say the answer per channel in money: "$43k of $85k came from P2P
texts, and no texting platform is loaded, so none of it can be attributed."
That is the sentence the requester needs.

### 4. One code through the pipeline

For a channel that has messages but still does not attribute, take one
code and walk [A–F in e9-source-code](../e9-source-code/SKILL.md#last-click-pipeline-debug-af),
using the step 1 map on a legacy account.

### 5. Attributed rows exist, but revenue shows zero

The attribution rows (`recommended_message_id`) and the message rollup
(`attributed_revenue`) are written by different steps. Compare them:

```sql
SELECT a.recommended_message_id, COUNT(*) AS tx, SUM(t.amount) AS revenue,
       MAX(s.attributed_revenue) AS rollup
FROM p_attribution a
JOIN p_transaction t ON t.remote_transaction_id = a.remote_transaction_id
LEFT JOIN p_global_message_stats s ON s.message_id = a.recommended_message_id
WHERE a.recommended_message_id IS NOT NULL
GROUP BY 1
LIMIT 50;
```

`revenue` set and `rollup` 0 or null means the rollup did not run for these
messages. On engine9 that is `updateAllAttributionStatistics` (see
[F](../e9-source-code/SKILL.md#f-updateallattributionstatistics--global_message_summary),
including its 270-day window).

On legacy, the rollup (`updateAllAttributionStatistics`, run inside
`attribute`) reads attributed transactions from `p_transaction_metadata`.
**When that table is missing, the rollup quietly does nothing and reports
`message_stats.no_messages: true`**, even when messages are loaded. This is
the usual cause. Check it first:

```sql
SELECT table_name FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name LIKE 'p\_transaction%';
```

| What exists | Who writes `attributed_*` | Fix |
| --- | --- | --- |
| `p_transaction_metadata` | Legacy rollup | Rerun `updateAllAttributionStatistics` with `start` before the gap |
| No `p_transaction_metadata`, and engine9 `transaction` table exists | engine9 `importTransactions` / `loadTransactionRollups` | Check that step's output |
| Neither (`importTransactions` says `no_transaction_table`) | **Nobody** | Install legacy tables: the transaction bot's `ensureGlobalSchemas` with `legacy: true`. Then `loadTransactionMetadata` with a `start` before the first transaction, then `updateAllAttributionStatistics` with a `start` before the first message. This writes to the warehouse, so get a yes first |

## What to tell the requester

1. The answer first, per channel, in dollars: what is attributed, what
   cannot be and why.
2. What is set up correctly (often email), so they know it is not all
   broken.
3. The fix and who does it: connect a platform (account team), install
   missing tables (engineering), fix link coding (whoever sends).

## Examples

Granger (`dgfg`, legacy, December 2026). Report: "no attribution, but the
jobs are running."

```text
Step 2: every ActBlue load COMPLETED, but attribute had message_stats.no_messages,
        loadSourceCodeStatsByDate skipped (missing_legacy_tables: transaction_metadata),
        importTransactions no_transaction_table.
Step 3: 3,438 transactions, ~$85.6k in a month.
        P2P texts  $43.0k  code_on_a_message 0
        MS_SB      $15.9k  code_on_a_message 0
        Ads         $3.4k  code_on_a_message 0
        Email        $137  16 of 16 attributed
        The only message source loaded was the NGP email bot.
Step 5: 16 attributed rows, attributed_revenue 0 everywhere. No
        dgfg_transaction_metadata (account created 2026-12-04 without legacy
        tables) and no engine9 transaction table: no step writes the rollup.
Answer: email attribution works but its revenue never rolls up until the
        legacy tables are installed. Texts, ads and MS_SB can't be attributed
        until those platforms are loaded as messages.
```

## Related documentation

| Topic | Documentation |
| --- | --- |
| Last-click pipeline A–F, source codes, overrides | [e9-source-code](../e9-source-code/SKILL.md) |
| Attribution columns on message tables | [e9-global-message](../e9-global-message/SKILL.md) |
| First Touch vs last click | [e9-first-touch-vs-last-click](../e9-first-touch-vs-last-click/SKILL.md) |
| Reading task runs and logs | [e9-tasks-api](../e9-tasks-api/SKILL.md) |
