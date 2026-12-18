---
name: e9-global-message
description: "Read and consume engine9 global message warehouse views, including message identity, plugin context in legacy bot_* columns, platform engagement, native conversions, last-click attributed_* metrics, and primary-source-code dictionary fields. Use when querying message performance, attributed revenue, spend or impressions, building message grids and reports, interpreting inventory message statistics, or choosing publish_date versus by-date date. Email always uses global_message_summary on publish_date. Ads and other long-running types use global_message_summary_by_date.date (the day the statistic occurred). The tables are the @engine9/schemas/global_message plugin; to publish messages from a messaging plugin, follow that plugin's README instead. Do not use it to build the attribution pipeline."
---

# engine9 global message tables

Global message warehouse views put a message’s identity, platform engagement, last-click attribution, and primary-source-code dictionary or legacy origin fields on a single row. Most message performance reports and data grids read these views instead of joining the underlying tables by hand. Use this skill to select a view, choose the correct metric family, and avoid double counting or incorrect attribution.

## Quick reference

| View | Grain | Date column | Use for |
|------|--------|-------------|---------|
| `global_message_summary` | One row per `message_id` | `publish_date` — when the message went out | **Email always.** Also other one-shot sends whose platform totals are lifetime stats on the message (SMS blasts). |
| `global_message_summary_by_date` | One row per `message_id` + `date` | `date` — the day the platform reported the statistic (not `publish_date`) | **Ads and other long-running types**, where impressions, clicks, and spend are reported on the day they occurred. |

Both sit under the account `global_table_prefix` (often empty). They are views over `global_message`, `global_message_stats` / `_by_date`, `plugin`, and `source_code_dictionary`; they are not base tables you write to. The tables and the standard views are the [`@engine9/schemas/global_message`](../../schemas/global_message/README.md) schema plugin, which depends on `@engine9/schemas/source_code`. A host may replace a view with one that adds columns: Frakture's views join `source_code_summary` / `_by_date` for per-element and origin columns (category 5 below).

The tables hold **published** messages only, from every channel and plugin. Drafts live in each messaging plugin's own tables. The `attributed_*` columns are results; the attribution tables that produce them (`message_source_code`, `attribution`, `transaction_metadata`) are a separate pipeline.

## Rules

Rule: Say **transaction**, never donation.

Rule: Never read or join the `message` table. It is a deprecated fork and is being removed; its ids match nothing. Message identity is `global_message`: the transaction table's `final_message_id` / `recommended_message_id` (UUID) join `global_message.id`, and the integer `message_id` is the key the summary views and source-code tables use.

Rule: Email sends, opens, and clicks always come from `global_message_summary` on `publish_date`. Do not use `global_message_summary_by_date` or its `date` column for email.

Rule: `global_message_summary_by_date.date` is the day a statistic occurred. Use it for ads and other long-running message types. It is not a substitute for email `publish_date`.

Rule: Prefer `attributed_*` for cross-platform fundraising truth; platform `revenue` and `transactions` are native conversions only.

Rule: Do not add platform `revenue` to `attributed_revenue`; the metric families overlap and would double count.

Rule: Do not sum `origin_*` across messages that share a primary source code; those values are code-level totals repeated on each message.

## Concepts

### Column categories

Treat columns as separate categories. Mixing them (e.g. adding `revenue` + `attributed_revenue`, or treating `origin_*` as message-level last click) double-counts or misattributes.

### 1. Message identity — from `global_message`

| Typical columns | Meaning |
|-----------------|--------|
| `message_id`, `id` | Integer key that attribution and source-code tables use; UUID `id`, which is the message's `input.id` when it has per-person timeline entries |
| `label`, `subject`, `preview_url` | Platform-facing copy / preview |
| `channel`, `channel_label`, `type`, `status` | Channel and lifecycle |
| `publish_date` | When the message published |
| `campaign_id` / `campaign_name`, `adset_*`, `message_set_id` | Hierarchy on the platform |
| `from_address`, `from_name` | Sender (email) / from phone (SMS), etc. |
| `bot_id`, `submodule`, `remote_id` | Which plugin/submodule loaded it; remote key (`bot_id` is legacy naming — see below) |
| `primary_source_code`, `primary_source_code_override`, `final_primary_source_code` | Primary code used for dictionary join and reporting buckets |
| `do_not_attribute` | Message excluded from attribution when set |

### 2. Plugin context — legacy `bot_*` columns

These come from the `plugin` row whose `remote_plugin_id` is the message's `bot_id`. Column names still use the older **bot** vocabulary; treat them as **plugin** fields.

| Columns | Meaning |
|---------|--------|
| `bot_id` | `plugin.remote_plugin_id` of the plugin that published the message |
| `bot_path`, `bot_label`, `bot_nickname` | `plugin.path`, `plugin.name`, `plugin.nickname` (reports often break down by `bot_nickname`) |

Filter or group by `bot_nickname` / `bot_path` the same way you would by plugin. Do not invent a separate “bot” concept when explaining results to users — say **plugin**.

### 3. Platform engagement and native conversions — from `global_message_stats` / `_by_date`

**Platform-reported** metrics from the messaging or ad system — not engine9 last-click attribution.

| Typical columns | Meaning |
|-----------------|--------|
| `sent`, `delivered` | Sends / deliveries (email-style) |
| `impressions`, `machine_impressions` | Opens / impressions (email opens often land in `impressions`) |
| `clicks`, `engagements`, `actions`, `leads`, `total_actions`, `unique_actions` | Engagement |
| `unsubscribes`, `complaints`, `soft_bounces`, `hard_bounces`, `blocked` | List hygiene / deliverability |
| `spend`, `spend_override` | Ad spend from the platform; optional override |
| `revenue`, `transactions` | **Native** platform conversion counts/amounts. Prefer `attributed_*` for fundraising truth |

On `_by_date`, these numbers are for activity on that `date` as reported by the platform. That is the right grain for ads and other long-running types. Email platforms store lifetime sends, opens, and clicks on the message; report those from `global_message_summary` by `publish_date`, even if a by-date row also exists.

### 4. Last-click attribution — also on `global_message_stats` / `_by_date`

Rollups of transactions whose final message id is this message. Pipeline details: [e9-source-code](../e9-source-code/SKILL.md) (last-click A–F).

| Columns | Meaning |
|---------|--------|
| `attributed_revenue`, `attributed_transactions` | Sum/count of attributed transaction amounts (`amount > 0`) |
| `attributed_revenue_day_1` / `_day_6`, `attributed_transactions_day_*` | Windows relative to `publish_date` (+1 / +6 days). On the **lifetime** summary; not the main by-date rollup |
| `attributed_recurring_*`, `attributed_initial_recurring_*`, `attributed_subsequent_recurring_*` | Recurring vs first installment vs later installments |
| `attributed_refund_*` (and recurring refund variants) | Refund counts/amounts (not netted out of `attributed_revenue` unless a report does so) |
| `attributed_soft_credit_*` | Soft credits when present |
| `attributed_min_amount` / `max` / `avg` | Amount distribution |
| `attributed_transaction_unique_person` | Distinct people (legacy `person_id_int`) on attributed txs |
| `attributed_actions` | Attributed non-monetary actions when populated |

On `_by_date`, `attributed_*` are grouped by **transaction calendar day** (`ts`), not by `publish_date`. A day can have attributed revenue with zero impressions (or the reverse): engagement days and conversion days are independent.

### 5. Source code — from `source_code_dictionary`, and on Frakture `source_code_summary` / `_by_date`

The standard views join `source_code_dictionary` on the computed `final_primary_source_code = source_code_dictionary.source_code`. Every message row has these, null when its code is not in the dictionary (an empty code joins the dictionary's empty-code row, when there is one):

| Columns | Meaning |
|---------|--------|
| `source_code_id` | The dictionary id of the final primary source code; transactions and timeline entries carry the same id |
| `source_code_channel` | The channel the source code names; can differ from the message's `channel` |
| `source_code_format` | The format that parsed the code (dictionary `format`); empty when none matched |
| `source_code_parsing` | Parsed elements of the code as JSON (dictionary `parsing`) |

Frakture's views join `source_code_summary` / `_by_date` instead (on `final_primary_source_code = summary.source_code`, and matching `date` for the by-date view) and add one column per parsed element, plus legacy origin totals:

| Columns | Meaning |
|---------|--------|
| Parsed elements (`source_code_channel`, `goal`, `geo`, …) and `*_label` | Dictionary parse + labels for the **primary** source code |
| `source_code_date_parsed` / `source_code_parsed_date` | Date embedded in the code string (often ≠ `publish_date`) |
| `origin_person_count`, `origin_transaction_*`, `origin_initial_*`, `origin_subsequent_*`, `origin_refund_*` | Origin-model rollups for that **source code**, not message-scoped last click. Source depends on `summary_model_kind`: the current first touch model's stats (`current`) or legacy `source_code_stats` (`legacy` / no setting). In `current` mode, only people, transaction count, revenue, refunds, and unique person are mapped; `origin_initial_*` / `origin_subsequent_*` are `0` placeholders ([e9-source-code](../e9-source-code/SKILL.md#origin_-on-source_code_summary-legacy-or-current-model)) |

`origin_*` and element fields on a message row are properties of the primary source code, not of the message alone. If several messages share one primary code, they each show the same code-level origin totals.

## Workflow

### Choose a view and metrics

| Question | Use |
|----------|-----|
| How did this email perform (sends, opens, clicks, or last-click on that send)? | `global_message_summary` only. `channel='email'`. Filter and group by `publish_date`. |
| How did this one-shot send perform (SMS blast, same lifetime totals)? | `global_message_summary` on `publish_date`, same as email. |
| How did this ad or long-running message perform on the days stats were reported? | `global_message_summary_by_date`, filter on `date` (not `publish_date`). Sum engagement and `spend`. |
| Last-click revenue by the day the transaction happened? | `global_message_summary_by_date`, sum `attributed_revenue` on `date` (transaction day). Email fundraising tied to the send still uses the lifetime summary and `publish_date`. |
| Cross-channel fundraising truth? | `attributed_*`, not `revenue` / `transactions` |
| Acquisition / LTV by first touch or CRM origin? | Current model tables (`{prefix}_*`). `origin_*` here matches first touch only when the account's `summary_model_kind` is `current` |
| ROI for ads? | `sum(attributed_revenue) / sum(spend)` on the by-date view (reports usually do this) |

### Trace related objects

| Object | Role |
|--------|------|
| `global_message` | Message dimension only |
| `global_message_stats` / `_by_date` | Measures behind categories 3–4 |
| `source_code_summary` / `_by_date` | Per–source-code rollups; join key for category 5 |
| `transaction_summary` | Row-level last-click debug (`recommended_message_id`, `transaction_source_code`) |
| `union_global_message_summary*` | Account-union variants (multi-warehouse setups) |

Stale `attributed_*` with good `transaction_summary.recommended_message_id` usually means attribution stats have not run for that publish window. Automatic `updateAllAttributionStatistics` only covers `publish_date >= -270d`; for older sends (or after a history backfill), pass explicit `start`/`end`. Diagnose with [e9-source-code](../e9-source-code/SKILL.md) pipeline A–F (step F), not by rewriting these views.

## Examples

### Query lifetime and daily metrics

```sql
-- Email (and other one-shot sends): lifetime totals by publish month.
-- Do not switch this query to global_message_summary_by_date.
SELECT
  date_trunc('month', publish_date) AS month,
  sum(sent) AS sent,
  sum(impressions) AS impressions,
  sum(clicks) AS clicks,
  sum(attributed_revenue) AS attributed_revenue
FROM global_message_summary
WHERE channel = 'email'
  AND publish_date >= DATE '2026-01-01'
GROUP BY 1
ORDER BY 1;

-- Ads and long-running types: stats on the day they occurred (`date`),
-- not on publish_date. Also the axis for last-click revenue by transaction day.
SELECT date, sum(spend) AS spend, sum(attributed_revenue) AS attributed_revenue
FROM global_message_summary_by_date
WHERE date >= DATE '2026-01-01'
GROUP BY date
ORDER BY date;
```

### Interpret inventory statistics

[e9-inventory](../e9-inventory/SKILL.md) warehouse statistics read these views. Grain is **month** (`YYYY-MM`). `impressions` is platform opens.

These blocks are **aggregate** message stats (`kind: aggregate`) — the usual inventory audit. They are **not** per-person timeline entries. Per-person send/open/click rows live under **Timeline → Messages** (`statistics.inputs`, `subcategory: messages`). Audit this aggregate work more often than timeline entries.

| Inventory key | Source | Bucket |
|---------------|--------|--------|
| `statistics.messages` | `global_message_summary` | Plugin (`bot_*`) / submodule / **channel** / month of **`publish_date`**. `records` = message count; sums `sent`, `impressions`, `clicks`, `spend`, `attributed_*` when columns exist. Also `by_channel_month`. Inventory UI: **Messages**. **Home email** (sends, opens, clicks) uses this block only. |
| `statistics.message_summary_by_date` | `global_message_summary_by_date` | **Active ads** (`spend > 0`) by plugin / submodule / channel / month of **`date`** (`count(distinct message_id)`). Coverage only — no engagement sums. |
| `statistics.message_activity` | `global_message_summary_by_date` | Calendar-day engagement on **`date`**, no spend filter. Same metric sums as `messages`. For **ads and other long-running types** only. Do not use it for email. |

Rule: Home email and any other email sends/opens/clicks read `statistics.messages` (`publish_date`). A by-date series that only has recent `date` rows must not replace a year of publish-month email history.

Use `message_activity` when the question is “on which days did this ad or long-running message report stats?” Do not use `message_summary_by_date` for email — it drops rows without spend. Do not use `inputs.by_plugin_entry_type_month` as a substitute for these views.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| A transaction's `final_message_id` matches no message | The join used the deprecated `message` table, or the wrong key. Join `transaction.final_message_id` to `global_message.id` (UUID), never `message.id` |
| `attributed_*` is stale but `recommended_message_id` is correct | Attribution statistics may not have run for the publish window (default lookback `-270d`; run `updateAllAttributionStatistics` with `start`/`end`) |
| Revenue appears duplicated | Confirm native `revenue` was not added to `attributed_revenue` |
| `origin_*` totals repeat across rows | Check whether messages share `final_primary_source_code` |
| Email chart covers one recent month while Inventory Messages spans a year of publishes | Email was read from `message_activity` / `date`. Use `statistics.messages` on `publish_date`. |
| Email activity is missing from inventory | Read `statistics.messages` (`global_message_summary`, `publish_date`), not `message_activity` and not spend-filtered `message_summary_by_date` |

## Related documentation

- [Global message schema plugin: columns, keys, and how plugins publish](../../schemas/global_message/README.md)
- [Source codes and last-click attribution](../e9-source-code/SKILL.md)
- [Acquisition and LTV models](../e9-model/SKILL.md)
- [Inventory statistics and Home mapping](../e9-inventory/SKILL.md#using-statistics)
- [Timeline per-person message entries](../e9-timeline/SKILL.md)
