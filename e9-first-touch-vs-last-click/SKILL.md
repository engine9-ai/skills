---
name: e9-first-touch-vs-last-click
description: >-
  Troubleshoots why a source code's last-click revenue (transaction source
  code → `source_code_summary.revenue`) does not match its First Touch revenue
  or people (`model_first_touch_*`, or `origin_*` in current mode). Builds the
  cohort of people who gave last-click transactions on the codes, finds which
  code First Touch credited those people and transactions to, and profiles them
  (email only, phone only, both, earlier entries, override, CRM origin, model
  not yet run). Use when a client says "these codes should line up", "first
  touch is zero but the code raised money", "origin revenue is lower than
  revenue", or asks where a code's donors were credited.
---

# First touch vs last click on the same source codes

Last click and First Touch answer different questions, so a source code's two
numbers usually differ. Clients often expect them to match for acquisition-style
codes (P2P SMS, a new list, a launch email). They match only when every person
who gave on the code had **no earlier entry anywhere on their timeline**, under
any email, phone, or remote id that resolved to the same `person_id`. This skill
finds the people for whom that is not true and says why.

## Quick reference

| Need | Start here |
| --- | --- |
| Connect before querying | [Step 0 — Connect through MCP](#step-0--connect-through-mcp) |
| The person is new to engine9 | [Guide a beginner](#guide-a-beginner) |
| Why the numbers differ | [Concepts](#concepts) |
| Run the diagnosis | [Workflow](#workflow) |
| Name the reason per person | [Buckets](#buckets) |
| First Touch credited a blank code | [Why a blank source code is kept](#why-a-blank-source-code-is-kept) |
| Write up the answer | [What to tell the requester](#what-to-tell-the-requester) |

## Step 0 — Connect through MCP

Rule: Run every query in this skill through the engine9 MCP server (`sql`,
`timelinePerson`). Call `whoami`; if it fails and the client has `mcp_auth`, log in
with that and call `whoami` again. Then confirm the account with `account` search ([e9-mcp](../e9-mcp/SKILL.md#step-0--log-in-always-first)).

Rule: If engine9 MCP is not connected in this session, `mcp_auth` fails, or the
account is not found, **stop and ask the user** how to proceed. Do not fall back
to the `e9` CLI (`e9 sqlworker query`), `accounts.d`, `accounts.compiled.json5`,
or any other local config or shell route to find the account or run SQL.

## Concepts

| | Last click (attribution) | First Touch (model) |
| --- | --- | --- |
| Unit | one transaction | one person, then all their transactions |
| Picks | the code on the transaction | the code on the person's **earliest** timeline entry |
| Column on the source code grid | `Revenue`, `Initial Rev.` | `First Touch – person count / revenue`; `Origin People / Origin Revenue` only when `summary_model_kind = current` |
| Tables | `transaction.final_source_code_id` (the code on `source_code_dictionary`), `source_code_summary.revenue` | `model_first_touch_person`, `model_first_touch_transaction`, `model_first_touch_*_stats` |

So a code's First Touch revenue drops below its last-click revenue whenever a
donor on that code was already on the file, and rises above it whenever people
it acquired later gave on other codes. Both directions are correct behavior.
Background: [e9-model — Rules](../e9-model/SKILL.md#rules),
[e9-source-code — Concepts](../e9-source-code/SKILL.md#concepts).

Identity is what usually surprises clients. One `person_id` can hold many
emails, phones, and remote ids ([e9-person-id](../e9-person-id/SKILL.md)). A
P2P SMS donor who gives with an email the file already had is the **same
person** as that earlier subscriber, so the earlier email entry is their first
touch, not the SMS transaction.

Rule: Say transaction, never donation, in field and schema talk. Never add
last-click revenue and First Touch revenue together.

## Guide a beginner

Use this when the person knows their campaigns but not engine9 tables
([e9-getting-started](../e9-getting-started/SKILL.md)). You run every query in
[Workflow](#workflow); they see plain words and a few numbers.

**Before the first query, ask for:**

- The organization, and the exact source code or codes. If they know only part
  of a code, search `source_code_dictionary.source_code` and let them pick.
- The two numbers they are comparing, and where they saw each one.

**Then take one step at a time:**

| Step | Say you are | Tell them afterwards | Stop and talk if |
| --- | --- | --- | --- |
| 1 | "Checking that First Touch is up to date, and which version your report uses." | Whether the numbers they see are First Touch at all | The report is in legacy mode, the model tables are missing, or the model is older than the gifts. That is the answer, or most of it |
| 2 | "Finding everyone who gave through this code." | How many people and how much | The total does not match the revenue they see. Settle that first |
| 3 | "Looking up where First Touch credited those people." | The top few codes that got the credit, with people and dollars | They recognize a code as wrong or mislabeled |
| 4 | "Looking at what those people did before this gift." | The usual story, for example "most were on your email list for a year" | They want to see one person's history as an example |
| 5 | "Sorting them by reason." | People and dollars per reason, in the words below | |

**The reasons in plain words** (the numbers are the [Buckets](#buckets)):

| Bucket | Say |
| --- | --- |
| 1 | "First Touch hasn't been run since these gifts came in." |
| 2 | "Someone assigned these people to a different code on purpose." |
| 3 | "Your CRM has a record for them from about the same day as the gift, with no source code. We can't tell from the dates whether they were added first and then gave, or gave first and were then added. If they were added first, blank is the right answer. If the gift came first, this code is, and you can assign it with an override." |
| 4 | "Your CRM already had them, with an earlier source." |
| 5 | "They had already heard from you, or given, on the same channel." |
| 6 | "You already knew them by their email (or phone), so they weren't new." |
| 7 | "Two different codes on the same day. Check that the message and its donation link use the same code." |
| 8 | "Brand new people. These are credited to this code, as you expected." |

Rule: Do not call the difference an error until a bucket shows one. Buckets 1
and 7 are worth raising with their engine9 contact. Buckets 4, 5, and 6 are First
Touch working as intended. Bucket 3 is also working as intended, but it leaves
the client a question only they can answer: how did these people get into the
CRM? See [Why a blank source code is kept](#why-a-blank-source-code-is-kept).

Rule: Do not rerun a model or change an override for a beginner on your own
initiative. Say what it would change and offer it, or suggest they ask their
engine9 contact.

## Workflow

Walk the steps in order. Filter to the requester's exact code strings.
`DESCRIBE` a table first if a column name differs on the account.

```text
First touch vs last click:
- [ ] 1: Which surface is the requester reading? (mode + model freshness)
- [ ] 2: Cohort — people with last-click transactions on the codes
- [ ] 3: Where First Touch credited those transactions and people
- [ ] 4: Profile the people (identifiers, earlier entries, entry type, reason)
- [ ] 5: Bucket each person and write it up
```

### 1. Surface and freshness

- Run the mode check in
  [e9-source-code — `origin_*` on `source_code_summary`](../e9-source-code/SKILL.md#origin_-on-source_code_summary-legacy-or-current-model).
  In legacy mode, `Origin People / Origin Revenue` is old-identity
  `source_code_stats` and is not First Touch at all. Say so before anything
  else.
- Confirm First Touch ran after the transactions loaded. If the model is older
  than the transactions, the cohort is simply not credited yet.

```sql
SELECT MAX(date_of_source) AS latest_credit FROM model_first_touch_person;

SELECT COUNT(*) AS cohort_transactions,
       SUM(mt.transaction_id IS NULL) AS not_in_model
FROM transaction t
JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
LEFT JOIN model_first_touch_transaction mt ON mt.transaction_id = t.id
WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>');
```

### 2. Cohort

```sql
SELECT t.person_id,
       lc.source_code AS last_click_code,
       COUNT(*)    AS transactions,
       SUM(t.amount) AS amount,
       MIN(t.ts)   AS first_ts
FROM transaction t
JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>')
GROUP BY t.person_id, lc.source_code;
```

Rule: Use `transaction` joined to `source_code_dictionary` here, not
`transaction_summary`. On many accounts `transaction_summary` is an older view
with `person_id_int`, which is not the `person_id` the models use, and it has no
`person_id` column. `final_source_code_id` is the last-click code after any
override.

Totals should match the grid's last-click `Revenue`. If they do not, the
question is last click, not First Touch: go to
[e9-source-code — Last-click pipeline](../e9-source-code/SKILL.md#last-click-pipeline-debug-af).

### 3. Where First Touch put them

Transaction credit (the dollars) and person credit (the people) are separate
rows. Read both.

```sql
-- Where the cohort's own last-click transactions were credited
SELECT lc.source_code            AS last_click_code,
       d.source_code             AS first_touch_code,
       mt.reason,
       COUNT(*)                  AS transactions,
       SUM(t.amount)             AS amount
FROM transaction t
JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
LEFT JOIN model_first_touch_transaction mt ON mt.transaction_id = t.id
LEFT JOIN source_code_dictionary d ON d.source_code_id = mt.source_code_id
WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>')
GROUP BY 1, 2, 3
ORDER BY amount DESC;

-- Where the cohort's people were credited
SELECT d.source_code AS first_touch_code, mp.reason,
       MIN(mp.date_of_source) AS min_date, MAX(mp.date_of_source) AS max_date,
       COUNT(DISTINCT mp.person_id) AS people
FROM (SELECT DISTINCT t.person_id
      FROM transaction t
      JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
      WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>')) c
LEFT JOIN model_first_touch_person mp ON mp.person_id = c.person_id
LEFT JOIN source_code_dictionary d ON d.source_code_id = mp.source_code_id
GROUP BY 1, 2
ORDER BY people DESC;
```

MCP `timelinePerson` with `source_codes` returns the same credit rollup as
`source_code_model_credit`, plus `source_code_inputs` (entry type × input per
code). Use it to cross-check; SQL gives the per-person detail.

### 4. Profile the people

One row per cohort person: identifiers, what came before the transaction, and
what First Touch picked.

```sql
WITH c AS (
  SELECT t.person_id, MIN(t.ts) AS gift_ts
  FROM transaction t
  JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
  WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>')
  GROUP BY t.person_id
)
SELECT c.person_id,
       c.gift_ts,
       (SELECT COUNT(*) FROM person_email e WHERE e.person_id = c.person_id) AS emails,
       (SELECT COUNT(*) FROM person_phone p WHERE p.person_id = c.person_id) AS phones,
       (SELECT COUNT(*) FROM person_remote r WHERE r.person_id = c.person_id) AS remotes,
       (SELECT COUNT(*) FROM timeline tl
         WHERE tl.person_id = c.person_id AND tl.ts < c.gift_ts) AS entries_before_gift,
       (SELECT MIN(tl.ts) FROM timeline tl WHERE tl.person_id = c.person_id) AS earliest_entry_ts,
       d.source_code AS first_touch_code,
       mp.date_of_source,
       mp.reason
FROM c
LEFT JOIN model_first_touch_person mp ON mp.person_id = c.person_id
LEFT JOIN source_code_dictionary d ON d.source_code_id = mp.source_code_id
ORDER BY c.gift_ts;
```

Then group the earlier entries by entry type and code, to see what got there
first:

```sql
WITH c AS (
  SELECT t.person_id, MIN(t.ts) AS gift_ts
  FROM transaction t
  JOIN source_code_dictionary lc ON lc.source_code_id = t.final_source_code_id
  WHERE lc.source_code IN ('<CODE_1>', '<CODE_2>')
  GROUP BY t.person_id
)
SELECT tl.entry_type_id, d.source_code, i.input_type, i.remote_input_name AS input_name,
       COUNT(*) AS entries, COUNT(DISTINCT tl.person_id) AS people,
       MIN(tl.ts) AS min_ts, MAX(tl.ts) AS max_ts
FROM c
JOIN timeline tl ON tl.person_id = c.person_id AND tl.ts < c.gift_ts
LEFT JOIN source_code_dictionary d ON d.source_code_id = tl.source_code_id
LEFT JOIN input i ON i.id = tl.input_id
GROUP BY 1, 2, 3, 4
ORDER BY people DESC
LIMIT 50;
```

Translate `entry_type_id` with the table in
[e9-timeline](../e9-timeline/SKILL.md). For one surprising person, call
`timelinePerson` with `person_ids` and read the entries next to the model row.

Rule: Do not show emails or phone numbers in the write-up. Report counts and
`person_id`s.

## Buckets

Assign every cohort person to exactly one bucket, first match wins.

| # | Bucket | Signal | Meaning |
| --- | --- | --- | --- |
| 1 | Not in model | no `model_first_touch_person` row, or transaction missing from `model_first_touch_transaction` | Model has not run since the load. Rerun First Touch. |
| 2 | Source code override | `reason` = `Source Code Override` | Someone put this person on an override file. Overrides beat the rule. |
| 3 | Blank CRM record dated with the gift | credited code is blank, credited entry is `CRM_ORIGIN` (`entry_type_id` 1) at midnight on the gift's day or the day before, and nothing else came earlier | The CRM record has a date but no time and no source code, so it sorts before the gift. Whether it really came first is unknown. Blank may be correct: [Why a blank source code is kept](#why-a-blank-source-code-is-kept). |
| 4 | CRM origin first | credited entry is `CRM_ORIGIN` (`entry_type_id` 1) dated before the gift | The CRM already had them, with an earlier origin, whose code can be blank. |
| 5 | Already on file, same channel | earlier entries on the same channel (an earlier SMS send or transaction on another code) | Not new to the program. First Touch is that earlier code. |
| 6 | Already on file, other identifier | earlier entries came from an email or phone the person also holds (`emails` > 0 and `phones` > 0, earliest entry is on the other channel) | Identity merged an existing subscriber or donor with the SMS donor. |
| 7 | Same-day tie | earliest entry is the same day as the gift, with a different code (e.g. the send carries a different code than the transaction) | Entry ordering or coding mismatch, not prior history. Check codes on the send vs the payment link. |
| 8 | Genuinely new | no earlier entries, credited to this code | Matches. These are the people the requester expected. |

Rule: Check bucket 3 before bucket 4. Both are credited to a CRM entry that sorts
before the gift, but in bucket 4 the CRM clearly had the person first, and in
bucket 3 the dates are too close to tell. Gift
times are stored in UTC, so an evening gift in the US can be one day later than
the CRM's date.

Rule: Read `reason` from `model_first_touch_person`. On
`model_first_touch_transaction` it can be null.

Then add the other direction: First Touch revenue on a code can include
**later** transactions by people it acquired, on other codes. Those raise First
Touch above last click and are not an error.

### Why a blank source code is kept

First Touch credits the earliest entry even when its source code is blank. This
is intentional. Skipping to the next entry that has a code would hide the gap:
the report would look complete, and nobody would see that people are entering
the CRM without a source code. A blank row keeps that visible, so someone can
decide what to do about it.

A blank CRM entry dated with the gift (bucket 3) fits two different histories:

| | What happened | Correct First Touch |
| --- | --- | --- |
| A | Person uploaded to the email tool or CRM, with a source code or none → email sent → gift received | The upload's code. If the upload had none, **blank is correct**: the gift's code produced the gift, but it did not bring the person in |
| B | Gift received with source code `<XYZ>` → exported from the donation platform → uploaded to the CRM | `<XYZ>`. The CRM record exists only because of the gift |

Both can leave the same timeline: a CRM entry with a date, no time, and no code,
next to a gift with a code. engine9 cannot tell A from B on that alone, so it
does not guess. Crediting `<XYZ>` every time would be wrong for everyone in A.

Evidence that can settle it:

- A send to the person before the gift points to A. No send on the timeline does
  not prove B, because sends may not be loaded.
- The client knows how records get in: a list upload that day points to A, a
  routine sync from the donation platform points to B.
- The CRM itself may hold a creation time or a record source that engine9 did
  not load.

**To change the credit, use a source code override.** When the client confirms B,
list those people with `<XYZ>` on a source code override file. The
`SOURCE_CODE_OVERRIDE` entry beats the rule in every shipped model, and `reason`
then reads `Source Code Override`
([e9-model](../e9-model/SKILL.md#models-engine9-ships)). It applies to the person,
so all their transactions follow. Overriding the code on the transaction changes
last click only; the blank CRM entry still comes first.

Rule: Do not call a blank First Touch code a bug, and do not propose changing the
model to skip blanks. Report the people and dollars, explain A and B, and offer
the override. For future records, suggest the client put a source code on every
upload to the CRM.

## What to tell the requester

Lead with the counts per bucket and the dollars they move, for example: "Of 24
people who gave on these codes, 3 were new to the file and are credited here.
17 were already email subscribers before the text went out, so First Touch
credits the code that first brought them in. 4 had given to an earlier SMS
code." Then:

- The two columns answer different questions. Last click credits the text that
  produced this gift. First Touch credits whatever first brought the person to
  the file.
- They line up only for donors who were new to the whole file, across every
  email and phone on record.
- If the requester wants these codes to own their donors, that is a Source Code
  Override decision, not a fix. Point them to
  [e9-source-code — Origin revenue debug](../e9-source-code/SKILL.md#origin-first-touch-revenue-differs-between-source-codes-or-surfaces).

## Related documentation

| Topic | Documentation |
| --- | --- |
| Last click pipeline, `origin_*` mode, overrides | [e9-source-code](../e9-source-code/SKILL.md) |
| First Touch rules, tables, `reason` | [e9-model](../e9-model/SKILL.md) |
| Entry types and timeline queries | [e9-timeline](../e9-timeline/SKILL.md) |
| Why one person holds many emails and phones | [e9-person-id](../e9-person-id/SKILL.md) |
| MCP login, `sql`, `timelinePerson` | [e9-mcp](../e9-mcp/SKILL.md) |
