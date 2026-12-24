---
name: e9-mcp
description: Use the engine9 MCP server — log in first via mcp_auth, MCP-only discovery (never local code), prefer native tools over task. Plugin install/settings are first-class MCP `plugin` (see e9-plugin), not task. Use @engine9/plugins/e9workers:EchoWorker + echo for on-demand smoke tests (no plugin lookup), discover other plugin methods via account, and invoke task as the catch-all for worker execution. Publish a flow file (on the server or in any outside repo) as a scheduled Frakture dataflow with task publishFlow.
---

# engine9 MCP

The engine9 MCP server exposes authenticated, account-scoped tools for discovery, queries, reporting, API-key management, and asynchronous work. Use this skill when selecting and calling engine9 MCP tools from Cursor or another MCP client. **Plugins are first-class:** install, catalog, and settings use native MCP `plugin` — never `task`. Fleet install steps: [e9-plugin](../e9-plugin/SKILL.md).

## Quick reference

| Need | Use |
|------|-----|
| Help someone new to engine9 | [e9-getting-started](../e9-getting-started/SKILL.md) |
| Read these skills through MCP | `skill` with `name` (and `section` for a long file); no `name` lists them |
| Authenticate | `mcp_auth` with `{}`, then verify with `ok` and `whoami` |
| Install a plugin / list installable paths | `plugin` `install` / `listAvailable` — [e9-plugin](../e9-plugin/SKILL.md) |
| Discover accounts or installed plugins | `account` |
| Child-account history for billing (signup, disabled, active months) | `account` search with `history: true` |
| Set an account's default warehouse | `account` `command: setDefaultWarehouse` with `remote_plugin_id` |
| List, add, or remove an account's admins | `account` `command: listAdmins` / `addAdmin` / `removeAdmin` with `account_id` and `email` / `emails` |
| "Sync admins" for an agency's clients (copy Frakture access into engine9 admins) | `account` `command: syncAdmins` with `parents` + `recursive: true`, `dry_run: true` first. Superadmin. [Sync admins from Frakture](#sync-admins-from-frakture) |
| Use a purpose-built operation | The matching native MCP tool |
| Run an on-demand worker method | `task` with `path` + `method` |
| Run a predefined flow | `task` with `flow_id` |
| Enable or disable a remote dataflow | `task` `action: "setDisabled"` with `flow_id` and `disabled` (admin) |
| Set a remote dataflow cron | `task` `action: "setSchedule"` with `flow_id` and `cron` (admin). Empty `cron` clears it |
| Put a flow file on the Frakture scheduler (create or update its dataflow) | `task` `action: "publishFlow"` with `flow_path` (engine9-accounts/ on the server) or `definition` + `source` (file anywhere). Admin, on demand. [Publish a flow file](#publish-a-flow-file-as-a-remote-dataflow) |
| "Warehouse … (sqlserver) is not supported by engine9", "bot_id is required to schedule", or "Cannot connect" on an account whose warehouse id starts with `sqlserver_` | Not an outage. [Accounts on SQL Server](../e9-tasks-api/sql-server.md) |
| Diagnose generated queries | The response's top-level `sql` field |
| Give one s3:// or r2:// file to someone outside the account (time-limited, limited downloads) | `file` `command: "share"` — [e9-share-link](../e9-share-link/SKILL.md). Confirm with the user first |
| Debug an input (table, store files, download, record count and sample) | `input` — [Input](#input). Caller supplies `input_type`. Third parties: `files` then `download` by `input_id` (no AWS) |
| Legacy report folders | Do not call unless the user explicitly asked. Never code reports against them. [Legacy report folders](../e9-reports/legacy-folders.md) |

**Rule:** Discover accounts, plugins, methods, and options from the connected MCP server only; never infer them from local workspace code.

**Rule:** If an account or parent cannot be found, stop. Do not resolve it by any other mechanism. A miss is MCP `account` search `count: 0`, an empty `user.accounts`, or plugins reporting the account unknown or unauthorized. Tell the user MCP did not find it, and end the turn. Do not call `user` or `account` again with a different filter, a guessed id, or `include_disabled`. Do not read `accounts.d`, `accounts.compiled.json5`, `account-config.json`, `frakture-account-config.json`, `.e9_parameters`, or any other file. Do not run the `e9` CLI, a shell search, or a worker to discover the id. Another skill that says `-a` comes from `accounts.d` does not apply after this miss.

**Roles:** Two tiers. A **superadmin** (a verified email on the server's superadmins file) can open every account. An **admin** is a member of an account's `admin` role segment in that account's own database and can open that account only. `user.accounts[id].level` is `superadmin` or `admin`. Either may do everything in an account they can open: SQL, on-demand `path`+`method` tasks, API keys, plugin install/settings, remote dataflow changes, and legacy report-folder writes. There is no read-only operator role. For a non-superadmin, `user` and `account` search check each enabled account's admin role, so the first call can be slow.

## Step 0 — Log in (always first)

**Rule:** Every `/e9` or MCP request starts by logging in. Do not grep, curl, read config files, start servers, or run CLI commands to "figure out" auth.

1. Call **`mcp_auth`** on the engine9 MCP server with **`{}`**.
2. Cursor opens a **sign-in prompt for the user** — wait for them to complete it.
3. Call **`ok`**, then **`whoami`**, to confirm who is signed in.
4. Proceed with the user's request.

If `whoami` already succeeds this session, skip to step 4.

**Login is only `mcp_auth` → user completes prompt → verify with `whoami`.** Nothing else.

| Do not use for login | Why |
|---------------------|-----|
| Shell commands (`curl`, `grep`, `npm run mcp`, …) | Not login; wastes time |
| Reading `mcp.json`, `STATUS.md`, `.env`, local config | Not login |
| `e9 oauth token`, local CLI, repo worker code | Wrong path for Cursor MCP |
| Reporting "MCP unavailable" before `mcp_auth` | Always try `mcp_auth` first |

After login, if MCP tools still fail, see [e9-cli — troubleshooting](../e9-cli/SKILL.md#troubleshooting-after-login).

## MCP tool errors — stop immediately

engine9 MCP tools return failures with **`isError: true`** (MCP standard) plus optional **`structuredContent`**:

**Rule:** Stop the current workflow on an MCP error unless the response explicitly marks it safe to retry automatically.

| Field | Meaning |
|-------|---------|
| `status` | `timeout`, `unauthorized`, `validation`, or `error` |
| `requiresUserNotification` | User should be told about this failure |
| `safeToRetryAutomatically` | When `false`, do not retry or route around the error |

Success responses use JSON text in `content` with `{ ok: true, ... }`. Failures use **plain text** in `content` (not `{ ok: false }` JSON).

### Executed SQL (`sql`)

Tools that run warehouse SQL include a top-level **`sql`** field so you can debug without reconstructing statements. Prefer this over guessing SQL.

**Array form** (`timelinePerson` and any multi-query tool):

```json
{
  "ok": true,
  "sql": [
    { "id": "person_email", "table": "person_email", "sql": "SELECT …", "error": null },
    { "id": "timeline", "table": "timeline", "sql": "SELECT …", "error": null }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `id` | Label for the statement |
| `sql` | Statement text, or `null` if it was not generated |
| `error` | `null` on success, `"skipped"` if not run, or the failure message |
| `table` | Optional primary table |

Omit `sql` only when the tool did not execute SQL. Empty `[]` means the tool could have queried but did not.

**String form** (`eql`, `sql` `command: query`): `sql` is the single statement string — equivalent to `[{ "id": "query", "sql": "<statement>", "error": null }]`. SELECT/WITH queries are hard-capped at **10000** rows (`LIMIT` rewritten before execution). Responses include `max_rows` and `truncated`.

When diagnosing timeline or model results, read `sql` first. Do not re-invent those SELECTs via the `sql` tool unless you need a variant.

### Hard stop — do not continue

When **any** of these is true, **stop the current workflow immediately** and report the error to the user. Do **not** call further account-scoped tools (`task`, `lookup`, `eql`, `sql`, `analyze`, `segment`, `inventory`, `timelinePerson`, `timelinePersonLegacy`, `chat`, `file`, `apiKey`, `report`, `legacyReportFolder`, `plugin`, etc.).

**Exception — SQL Server accounts:** `Warehouse sqlserver_… (sqlserver) is not supported by engine9` and `bot_id is required to schedule …` are not outages and not a refusal to run the job. engine9 cannot read that account's warehouse, so it cannot look up the plugin or bot. Do not try the same job through another route: read [Accounts on SQL Server](../e9-tasks-api/sql-server.md), which says what works and how to send `bot_id`.

**Exception — fleet plugin install:** a per-account MCP `plugin` `install` failure (`Cannot connect to the … database`, `Not authorized for account`, unmet dependencies) is a **skip** for that `account_id` only. Continue remaining accounts and report successes and failures. Session-level auth failure and `getPluginMetadata` still stop the whole job. See [e9-plugin](../e9-plugin/SKILL.md).

1. Tool result has **`isError: true`**
2. Response text matches a fatal pattern (even when only plain text is visible):
   - `Cannot connect to the <account_id> database`
   - `Not authorized for account`
   - `Authentication required`
   - `getPluginMetadata` (e.g. `worker.getPluginMetadata is not a function`)
3. MCP **`account`** did not return parseable `{ ok: true, plugins: [...] }`
4. **`structuredContent.safeToRetryAutomatically`** is `false`
5. An **account or parent is not found** in MCP: `user.accounts` is empty, `account` search `count` is `0` for that id, parent, prefix, or name, or plugins says the account is unknown or unauthorized. **Stop.** That search is the answer. Do not resolve the account by any other mechanism.

### What to do on stop

1. Report the MCP error message verbatim to the user (or that MCP `user` / `account` search did not find the account or parent).
2. Do **not** retry automatically or call downstream tools as a workaround.
3. Do **not** guess plugin paths or methods when `account` failed — plugin discovery did not succeed.
4. Do **not** resolve a missing account another way. Do not open `accounts.d/`, `accounts.compiled.json5`, `account-config.json`, `frakture-account-config.json`, `account.<id>.json5`, `.e9_parameters`, or any other file. Do not run the `e9` CLI or a shell search. Do not call `user` or `account` again with a different filter, a guessed id, or `include_disabled`. Another skill that says `-a` comes from `accounts.d` does not apply after this miss.
5. For **`Cannot connect to the <account_id> database`**: first rule out a SQL Server account (a warehouse id that starts with `sqlserver_`), where this message is permanent and is not an outage: [Accounts on SQL Server](../e9-tasks-api/sql-server.md). Otherwise the account database is unreachable; every account-scoped operation **on that id** will fail the same way until connectivity is restored. Fleet `plugin` `install` skips that id and continues ([e9-plugin](../e9-plugin/SKILL.md)).
6. For **`getPluginMetadata`**: plugin metadata loading is broken on this server. **Abort.** That must be fixed before continuing — do not schedule via local `TaskWorker`, SQL `plugin` / `bot_metadata` lookups, guessed `plugin_id`/`submodule` paths, or the REST Task API as a workaround. `account` plugins and `task` schedule both depend on it.

### Examples

Database unreachable (`status: timeout`):

```
Cannot connect to the <account_id> database
```

Unauthorized account (`status: unauthorized`):

```
Not authorized for account <account_id>
```

Plugin metadata missing (`account` plugins or `task` schedule):

```
worker.getPluginMetadata is not a function
```

In all cases: stop. Do not call `task` or other account tools afterward. For `getPluginMetadata`, tell the user it must be fixed before any plugin discovery or scheduling can continue.

## MCP-only discovery — do not use local code

When interacting with an engine9 MCP server, **discover capabilities and accounts exclusively from the MCP server**. Do not search, read, or infer behavior from local workspace code (`server/workers/`, `plugins/`, `schemas/`, etc.).

**Rule:** If MCP does not return an account, plugin path, method, or option, report that result and do not guess or search local catalogs.

Local code is an **unreliable** source for MCP work because:

- The connected MCP server may be a different deployment, version, or branch than the workspace on disk.
- Plugin installs and metadata are **account-specific** — only MCP `account` reflects what is installed for the target account.
- Worker allowlists, tool schemas, and routing (`remote`, `workers/...` vs plugin paths) are enforced by the **running server**, not by files in the repo.
- Method names, option keys, and paths in local source may be deprecated, renamed, or not exposed via MCP at all.

### Accounts and parents — MCP only

Account discovery when using MCP should only be through that MCP, not through any other mechanisms.

| Need | MCP source |
|------|------------|
| Who am I signed in as, and in what role? | `whoami` (with `account_id`, the level on that account) |
| Which accounts can I use? | `user` (`accounts` flat map with `parent_ids`) |
| Find accounts by prefix, parent, name, type, tags, plugin | `account` `command: "search"` (one call; flat rows with same listing fields) |
| One account’s plugins / methods | `account` `command: "plugins"` |

**Rule:** When an account or parent is not found, stop. Report that MCP did not return it. Do not resolve it by any other mechanism: no second search, no `user` scan, no `accounts.d`, `accounts.compiled.json5`, `account-config.json`, `frakture-account-config.json`, `.e9_parameters`, `e9` CLI, or shell search.

**Use these sources instead:**

| Need | Source |
|------|--------|
| Available MCP tools and parameters | MCP tool schemas (client tool descriptors for the connected server) |
| Account ids, names, parents | MCP `user` / MCP `account` search only |
| Installed plugins, submodules, methods | MCP `account` → `plugins[].metadata` |
| Installable package paths on this server | MCP `plugin` `command: "listAvailable"` |
| Install a package on an account | MCP `plugin` `command: "install"` — [e9-plugin](../e9-plugin/SKILL.md) |
| Plugin settings (types, descriptions, current values), grouped by plugin | MCP `plugin` `command: "settings"` (`PluginWorker.listSettings`) |
| Schema / tables / indexes / raw SQL | MCP `sql` (`command`: query, describe, indexes, tables, info, histo, compile_eql) |
| Schedule or check async work | MCP `task`: on-demand = `path`+`method` (`@engine9/plugins/e9workers:EchoWorker` needs no `account` lookup); predefined flow = `flow_id` (built-in slug, or Frakture dataflow id with remote default) |
| Analyze / summarize table contents (min, max, distinct, samples) | MCP `analyze` (uses `tables` then `analyze`; optional `target_buckets`) |
| Person / source-filtered current timeline + models | MCP `timelinePerson` (`command: inspect`) |
| Account / person **legacy** `timeline_v3*` inspect | MCP `timelinePersonLegacy` (separate tool; not `inspect` + `legacy`) |
| Compare current `model_*_stats` by source code | MCP `timelinePerson` (`command: compareSourceCodes`). Legacy pivot: [e9-model/legacy.md](../e9-model/legacy.md), only when the user explicitly asked for legacy |
| Date histogram on a datetime column (index optional) | MCP `sql` with `command: "histo"` |
| List flow definitions (REST) | Task API `GET /flows` — see [e9-tasks-api](../e9-tasks-api/SKILL.md) |
| Read one flow definition | MCP `task` `action: "getFlow"` — built-in slug or JSON5 file. `remote: true` loads a Frakture dataflow via `GET /flows/:id` |
| Enable or disable a remote dataflow | MCP `task` `action: "setDisabled"` with `flow_id` and `disabled` (`true` disables, `false` enables). Admin. Frakture `PUT /flows/:id` `{ labels: { disabled } }` |
| Set a remote dataflow cron | MCP `task` `action: "setSchedule"` with `flow_id` and `cron` (getFlow `schedule.cron`). Admin. Frakture `PUT /flows/:id` `{ schedule: { cron } }` |
| Publish a flow file as a Frakture dataflow | MCP `task` `action: "publishFlow"`. Found again by `labels.source`; Frakture `POST /flows` or `PUT /flows/:id`. Admin |
| Run an existing Frakture dataflow (console Run) | MCP `task` `action: "schedule"` with `flow_id` set to the dataflow id (remote default). No `getFlow` first |

If a path, method, or option is not present in MCP responses, report that to the user — do not guess from local code.

## Tool selection strategy

**Rule:** First Touch is the standard model and should be installed and running on every account. Install or run CRM Origin or Last Acquisition only when the user explicitly asks for one. See [e9-model — Default: First Touch](../e9-model/SKILL.md#default-first-touch).

**Prefer explicit native MCP tools when there is a quality match.** Only fall back to `task` when no native tool covers the request.

**Rule:** Use a native MCP tool whenever it covers the request with equal or better fidelity; treat `task` as the catch-all.

| User intent | Prefer |
|-------------|--------|
| Am I connected / signed in? | `ok`, then `whoami` |
| Who am I signed in as, and in what role? | `whoami` |
| Which accounts do I have? | `user` (flat `accounts` map with `parent_ids`) |
| Find accounts by prefix, parent, type, tags, or installed plugin | `account` with `command: "search"` (one call — do not fan out; flat rows) |
| Child accounts with signup and disabled dates, including disabled accounts | `account` search with `parents`, `history: true`, and `limit: 500`. See [Account history](#account-history) |
| List plugins / methods on one account | `account` with `account_id` (or `command: "plugins"`) |
| Set an account's default warehouse | `account` `command: "setDefaultWarehouse"` with `remote_plugin_id` (`plugin.remote_plugin_id`). The JSON API body is `bot_id`; the account stores `default_warehouse_bot_id`. Do not send `bot_id` or `default_warehouse_bot_id` |
| List plugin settings (types, descriptions, current values) grouped by plugin | `plugin` with `command: "settings"` |
| Install a plugin on one account or a parent’s children | `plugin` `install` — [e9-plugin](../e9-plugin/SKILL.md). Do not use `task` |
| Look up people by email, phone, name, or id | `lookup` |
| People in or out of a current model by source code | A segment definition with the model's clauses, previewed with `segment` `command: "preview"` — [e9-model — Model segment definition clauses](../e9-model/SKILL.md#model-segment-definition-clauses) |
| People in a legacy model and out of the current model | [e9-model/legacy.md](../e9-model/legacy.md) — only when the user explicitly asked for legacy |
| List the lookups available on an account | `lookup` with `command: "list"` |
| Author a segment definition | `segmentDefinitionClauses`, then `segment` `command: "preview"` |
| Person / source-filtered current timeline + models | `timelinePerson` (`command: inspect`) |
| Account / person **legacy** `timeline_v3*` inspect | `timelinePersonLegacy` |
| Compare current `model_*_stats` by source code | `timelinePerson` with `command: "compareSourceCodes"`. Legacy pivot: [e9-model/legacy.md](../e9-model/legacy.md), only when the user explicitly asked for legacy |
| List segments, load segment detail, or schedule segment builds | `segment` |
| List or run reports (plugin `path` or portable JSON `definition`; filters, date range) | `report` (`list` first for plugins; `run` with `path` or `definition`). This is the only report system to code against |
| Legacy stored report folders | Do not use unless the user explicitly asked. `legacyReportFolder` is not a report to code against. [Legacy report folders](../e9-reports/legacy-folders.md) |
| Read or schedule account warehouse inventory | `inventory` (`get` first; `build` only if not ready) |
| Debug an input: list the `input` table, store files, download a file, record count and sample | `input` (`list`, `files`, `download`, `summary`). Caller supplies `input_type`; the tool does not catalog types |
| Create accounts / manage domains or domain secrets | e9-account Worker (`cloud-services/e9-account`) — not MCP |
| Run a SQL/EQL query | `eql` / `sql` (`command: "query"` or omit when `sql` is set) |
| Analyze / summarize a table | `analyze` |
| Describe tables, indexes, list tables, histo | `sql` with `command: "describe"` / `"indexes"` / `"tables"` / `"histo"` |
| Compute plugin or input UUIDs | `plugin_id`, `input_id` |
| Chat / conversation history | `chat` |
| Read a small slice of an account file (S3 / local) by path | `file` |
| List or download input-store files by `input_id` only (no AWS) | `input` (`files` then `download`). Use `path` for subdirs (e.g. `batched`); download store-relative `name`. Never local `aws s3` |
| List inputs, store files, download, or a file sample | `input` (`list` / `files` / `download` / `summary`). `input_type` is an exact filter the caller supplies |
| People funnel (exported vs batched vs remote outcome) | [e9-funnel](../e9-funnel/SKILL.md) (tentative) — MCP-only; use `files` + `path` for `batched/` |
| Create / list / update / rotate / revoke API keys and scopes | `apiKey` — see [e9-api-key](../e9-api-key/SKILL.md). Never via `task` |
| Run an on-demand plugin method | `task` with `path` + `method`. Built-in: `@engine9/plugins/e9workers:EchoWorker` + `echo` (no `account` lookup). Other plugins: discover via `account` first |
| Run a published flow (predefined) | `task` with `flow_id` (slug from REST `GET /flows`) — no `path`/`method` |
| Archive or retry flow runs / job lists | `task` with `action: "archive"` or bulk `"retry"` (`flow_run_ids`). One call for all ids. After a parent/all list, pass the same `parent_account_id` — [bulk archive](#bulk-archive--retry-of-flow-runs) |
| Pause / resume / retry a task run, edit options, fetch log/output/checkpoints | `task` with `action: "pause"` / `"resume"` / `"retry"` (`task_run_id`) / `"updateOptions"` / `"log"` / `"output"` / `"get"` (`checkpoints` only on `get`). To walk back checkpoints: `action: "resetCheckpoints"` with `start_index` (0 / omitted clears all; N keeps the first N — cannot yank from the middle) |
| Enable or disable a remote Frakture dataflow | `task` `action: "setDisabled"` with `flow_id` and `disabled` (admin). Cron schedule only |
| Set or clear a remote dataflow cron | `task` `action: "setSchedule"` with `flow_id` and `cron` (admin). Empty string clears |
| Create or update a remote dataflow from a flow file | `task` `action: "publishFlow"` (admin). Never hand-build dataflows |
| Method option schema for a plugin path (Options form) | `task` with `action: "describe"` and `path` (same naming as schedule; `method` optional) |
| Test a flow task by task, checking or replacing the files between tasks | `task` `action: "schedule"` (first task held PAUSED by default, `pause_first`), then on a held task: `taskData` `command: "io"` (input/output files, `samples: true` for rows), optional `makeSample` / `setInput`, then `task` `action: "resume"`; `pause` a later task to hold it too. [Paused runs](#paused-runs) |

`task` is the **catch-all** for behaviors that do not have a native MCP call. Do not reach for `task` when a native tool already covers the request with equal or better fidelity.

## Available MCP tools

These are the native tools registered on the engine9 MCP server (excluding `task`):

### `ok`

Returns server status, current time, and whether the request is authenticated. No sign-in required.

### `whoami`

Who is signed in, and their role: `email`, `uid`, `kind`, `client` (the MCP client's name), `scopes` (null: engine9 sign-ins have none) and `role` (`superadmin`, or `account_admin`: only the accounts whose admin role they hold). With `account_id`, also `account: { account_id, level }`; `level: null` means no access. It never scans accounts, so it is quick.

Call it when access is refused or an account is missing, and tell the person which email they are signed in as: people often have several. The Folio and Secrets MCP servers have the same operation (`folio_read` / `secrets_read` with `{ "op": "whoami" }`), and each server has its own sign-in, so they can differ.

### `user`

**Deprecated for checking who is signed in or their role: use [`whoami`](#whoami).** Use `user` for the account list only. Its output carries a `notice` saying so.

Returns uid, email, `isSuperadmin`, and a **flat** account access map. Each `accounts[account_id]` entry shares listing fields with `account` search: `name`, `type`, `parent_ids`, `disabled`, `tags`, plus auth `level`. **No nested children** — rebuild hierarchy from `parent_ids` on the client. **Prefer this** over `task` for full account-list questions. See [How MCP lists accounts](../../server/api/mcp/accounts.md).

### `account`

Three commands:

**`command: setDefaultWarehouse`** — set the account's default warehouse. Send `remote_plugin_id` (`plugin.remote_plugin_id` for the warehouse plugin). The tool posts `{ "bot_id": "<remote_plugin_id>" }` to `POST /jsonapi/account/:id/default_warehouse` on the data layer (same host and auth as the Task API). The account stores that value as `default_warehouse_bot_id`. Sending `bot_id` or `default_warehouse_bot_id` is rejected.

- Required: `account_id`, `remote_plugin_id`
- Returns: `{ ok: true, command: "setDefaultWarehouse", data: { id, bot_id, default_warehouse_bot_id } }` — `data.bot_id` is the JSON API echo of `remote_plugin_id`

```json
{ "command": "setDefaultWarehouse", "account_id": "<account_id>", "remote_plugin_id": "frakturedb_hxq" }
```

**`command: listAdmins` / `addAdmin` / `removeAdmin`** — read or change who holds the account's `admin` role (a segment in the account database). `listAdmins` returns `{ ok, command, account_id, admins: [{ person_id, emails }] }`. `addAdmin` and `removeAdmin` take `email` or `emails`. `addAdmin` returns `{ added, already, unknown }` and `removeAdmin` returns `{ removed, notAdmin }`. You cannot remove yourself unless you are a superadmin. Superadmins are not changed here; they are a file on the server.

```json
{ "command": "addAdmin", "account_id": "<account_id>", "email": "owner@example.org" }
```

An address the account has never seen is returned in `unknown` and not added, unless you send `allow_new: true` (check the spelling first). For several accounts send `parents` (every enabled child, not the parent itself) and/or `ids` in place of `account_id`; the reply is `{ ok, count, failed, results: [{ account_id, ok, … | error }] }`. Run it with `dry_run: true` first and show the person the accounts: an admin can do everything in them.

```json
{ "command": "addAdmin", "parents": ["<agency_account_id>"], "email": "new.hire@example.org", "allow_new": true, "dry_run": true }
```

#### Sync admins from Frakture

"Sync admins for all liftoff clients" (or mrss, new_blue, any agency) means **`command: syncAdmins`**: everyone who can open a client account in Frakture becomes an admin of that account's engine9 database. Superadmin only.

- **Who counts.** Frakture access, by the same rule as Frakture sign-in: a direct user–account link, or membership of a user group that lists the account. Any access is enough for engine9 admin. Access to the agency (parent) account is not passed to its clients in Frakture, so it is not here either.
- **Who is left out.** Frakture staff (`is_frakture_admin`, listed per account in `frakture_staff_left_out`): they are superadmins on engine9. Links that cannot sign in (no user, or an invite never accepted) are in `frakture_skipped`.
- **It only adds.** An engine9 admin with no Frakture access is kept and listed in `not_in_frakture`. Remove them with `removeAdmin` only if the person asks.
- **New people are added anyway** (it grants with `allow_new`): agency staff are not normally people in their clients' data, so each grant creates a person with a sign-in in that client database.
- **Targets** are the enabled accounts, as for the other admin commands. `parents` without `recursive` is direct children only, so send `recursive: true` for "all clients". Disabled clients are skipped. A client with no database configured comes back `status: "no_database"` and is skipped (an engine9 admin is a row in that database).
- **Steps.** Run it with `dry_run: true`. Show the person `summary` (accounts, `would_add`, `no_database`, failures) and the `would_add` emails per account. Run it again without `dry_run` only after they say yes. It is safe to repeat; run it again after Frakture access changes or new clients are added.

```json
{ "command": "syncAdmins", "parents": ["liftoff"], "recursive": true, "dry_run": true }
```

Several agencies at once: `"parents": ["mrss", "liftoff", "new_blue"]`. One account: `"account_id": "<id>"`. Each `results` row is `{ account_id, ok, status, frakture_users, would_add | added, already, unknown, not_in_frakture, frakture_staff_left_out, frakture_skipped }`, or `{ account_id, ok: false, error }`. The Frakture side is `GET /jsonapi/account_access` (frakture-service `data-layer/server/jsonapi/ACCOUNT-ACCESS.md`).

**`command: plugins`** (default when `account_id` is set) — list plugins installed on one account with marketplace metadata merged onto each plugin.

- Required: `account_id`
- Returns: `{ ok: true, command: "plugins", plugins: [...], default_warehouse_bot_id }` — each plugin includes `path`, DB fields, and `metadata` (alias, submodules, methods, auth_fields, …). `default_warehouse_bot_id` is the catalog default warehouse (`plugin.remote_plugin_id`, or null). It is read-only on this command; change it with `setDefaultWarehouse`
- Backward compatible: `{ "account_id": "<id>" }` still means plugins.

**`command: search`** — find accessible accounts in **one call** using config filters and optional installed-plugin probes. Prefer this over `user` + many per-account plugin loads when the question is “which accounts match …?”.

- Requires at least one filter: `prefix` / `prefixes`, `parents`, `ids`, `name`, `type`, `tags`, or `plugins`
- Optional: `recursive` (with `parents`), `include_disabled`, `history`, `include_plugins`, `include_plugin_metadata`, `limit` (default 50), `max_scan` (default 100 for plugin probes), `concurrency`
- Returns: `{ ok: true, command: "search", count, accounts: [...], warnings, filters, truncated* }`
- Each `accounts[]` row is **flat** with the same core fields as `user.accounts` (`name`, `type`, `parent_ids`, `disabled`, `tags`) plus `account_id`. `parents` / `recursive` only filter which rows appear; they do not nest children.
- `include_plugins` attaches lite plugin rows (`id` / `name` / `path` / `table_prefix`) per account. `include_plugin_metadata` adds one marketplace metadata map keyed by plugin path — do not fan out `command: plugins` per account to build a method catalog.
- `plugins` filter matches installed plugin `path` / `name` / `table_prefix` substrings (e.g. `["acoustic"]`). Apply `prefix`/`parents` first so DB probes stay bounded.
- Per-account DB failures go into `warnings` (do not fail the whole search).
- `count: 0` is the answer. Stop. Do not resolve the account by any other mechanism.

Example — accounts matching a prefix with a plugin installed:

```json
{ "command": "search", "prefixes": ["<prefix>"], "plugins": ["acoustic"] }
```

Example — direct children of a parent (flat list):

```json
{ "command": "search", "parents": ["<parent_account_id>"] }
```

Example — those children with enable/disable history, including disabled accounts:

```json
{ "command": "search", "parents": ["<parent_account_id>"], "history": true, "limit": 500 }
```

`history` is honored on `command: "search"` only. Plugins and `setDefaultWarehouse` ignore it.

Plugins command is also the **discovery step** before calling `task` when no native tool matches (see fallback workflow below).

### Account history

Rule: Leave `history` off unless the caller needs enable/disable dates. `history: true` includes disabled accounts and calls the Frakture account export for every matched account.

Use this when a screen needs signup, disabled date, and which months an account was active. Ordinary search does not call the Frakture export.

`history: true` forces `include_disabled: true`. Each row then includes:

| Field | Meaning |
| --- | --- |
| `disabled` | Current Frakture flag when `history_status` is `ok`. Otherwise the catalog flag |
| `date_created` | ISO-8601 signup date. From `account.date_created`, or the earliest Frakture history row marked created when that field is missing. `null` when neither exists |
| `last_disabled` | ISO-8601. `null` when the account has never been disabled |
| `last_enabled` | ISO-8601. `null` when the account has never been enabled |
| `enable_disable_history` | Oldest first. `{ date, disabled, created?, last_disabled?, last_enabled?, user_id? }`. When `date_created` is set, the first event is `{ date: date_created, disabled: false, created: true }`. The rest are enable/disable updates only; renames and settings changes are omitted |
| `history_status` | `ok`, `missing` (no export row), or `error` (the export call failed) |

`filters.history` is `true`. `warnings` lists export failures. A failure does not fail the search. `limit` still caps the catalog page at 500; check `truncated` and `total_matched`.

Direct `parents` with no other filters uses `GET /jsonapi/account?parent_id=&disabled=all` (no `X-Account-Id`). That list is direct children only and includes disabled accounts. A disabled account on that export that is not in the catalog is still returned. Other searches use `GET /jsonapi/account/:id` per returned account.

Rule: Signup is `date_created` when it is set. The matching `created: true` event starts the history, so the first row below applies. Use the other rows only when `date_created` is `null`.

| Situation | Signup | Disabled date | Active in a month |
| --- | --- | --- | --- |
| Earliest history event has `disabled: false` (including the `created: true` event) | That event’s `date` | `last_disabled` when `disabled` is true, otherwise blank | From that enable until the next disable. A later enable starts again. An open interval runs through now |
| Earliest event has `disabled: true` | Before that `date` (already enabled; creation was not returned) | That disable, and `last_disabled` if still disabled | From the start of the chart through the month before the disable, then any later enable/disable pairs |
| No history events, `last_enabled` set, account enabled | `last_enabled` | blank | From `last_enabled` through now |
| No history events, `last_disabled` set, account disabled | Before `last_disabled` | `last_disabled` | Through the month that contains `last_disabled` when the disable is after the first instant of the month. A disable at `YYYY-MM-01T00:00:00.000Z` does not count that month |
| No dates, account enabled | Unknown | blank | Current month only |
| `history_status` is `missing` or `error` | Unavailable | Catalog `disabled` only | Leave the account out of monthly counts |

A month counts when any active interval overlaps it. Interval end is exclusive: disabled at the first instant of a month means that month is not billable.

Conductor artifact `billing` (`/billing`) renders this for direct children of the current parent. All-accounts scope asks for a parent first. The screen charts active accounts by month and lists signup, disabled date, and billable months in the chart window.

### `plugin`

**Fast path:** [e9-plugin](../e9-plugin/SKILL.md) — install is native MCP `plugin`, not `task`.

Install plugins and catalog **declared settings** for an account via `PluginWorker`. Settings are warehouse configuration on a plugin row (`setting` table), declared in the plugin catalog entry and/or the package. They are **not** authorization (`auth_fields` on `account` plugin metadata).

- Required: `account_id`, `command`
- **listAvailable** — installable package paths on this server (server-wide catalog; any accessible `account_id` works)
- **install** — install `path` (full package path or shorthand from listAvailable). One call per account. Unique packages reuse the existing row
- **settings** — catalog grouped by plugin path: `path`, `name`, `plugin.instances`, JSON Schema `form`, `settings[]` (`type`, `description`, `values`, `default`, current `value`). Optional `path` / `plugin_id`. Hidden settings omitted unless `include_hidden: true`. Submodule settings carry `section: "<Submodule>"`. A plugin goes in `errors` only when its package fails to load and the plugin catalog has no entry for its path (call still succeeds)
- **setSetting** — update one warehouse value. Required: `plugin_id`, `name`. Validates `values` / type when the catalog entry or package declares that name

Example — install:

```json
{
  "command": "install",
  "account_id": "<account_id>",
  "path": "@engine9/plugins/models/deployment/v2026_09_16"
}
```

Example — settings UI catalog:

```json
{ "command": "settings", "account_id": "test" }
```

Example — update a declared setting:

```json
{
  "command": "setSetting",
  "account_id": "test",
  "plugin_id": "<plugin uuid>",
  "name": "summary_model_kind",
  "value": "current"
}
```

HTTP: `GET /data/settings`, `POST /data/settings`. Fleet install: [e9-plugin](../e9-plugin/SKILL.md). Authoring: [create-engine9-plugin](../create-engine9-plugin/SKILL.md#settings).

### `lookup`

Look up people you can already identify. `command` defaults to `people`: match by email, phone, name, or person id. Prefer this over ad-hoc SQL or `task` when looking up people. Returns person summaries with related records; each related subsection (`emails`, `phones`, `addresses`, `person_remote`, `transactions`) includes a total count and up to 100 sample records. `command: "list"` returns the available lookups. Any other command throws.

Rule: A set of people built from segment definition clauses is a segment definition, not a lookup. Preview it with [`segment`](#segment) `command: "preview"`. `lookup` rejects `segmentDefinitionClauses`, `definition`, and definition trees.

- Required: `account_id`
- Optional: `command` — `people` (default) or `list`
- For `people`, filters (string or array each): `emails`, `person_ids`, `phones`, `given_names`, `last_names`
- Optional: `limit` (max 1000, default 10)
- Returns: `{ ok: true, result }` where `result` is the `PersonWorker.lookup` payload

Example — email lookup:

```json
{ "account_id": "test", "emails": ["foo@bar.com"], "limit": 10 }
```

Example — list lookups:

```json
{ "account_id": "test", "command": "list" }
```

`result.lookups.people.standard` is the people lookup form.

For `/e9 lookup …` token parsing (emails vs person_ids vs names), see [e9-cli — `/e9 lookup` parsing rules](../e9-cli/SKILL.md#e9-lookup-parsing-rules).

### Model source-code membership

People in or out of a **current** model for a source code use the installed model's segment definition clauses, not ad-hoc SQL. Full paths, forms, and include/exclude: [e9-model — Model segment definition clauses](../e9-model/SKILL.md#model-segment-definition-clauses). Put the clauses in a segment definition and preview it with `segment` `command: "preview"`.

| Intent | Clause |
| --- | --- |
| In the model's person credit for a code | `{ path: "@engine9/plugins/models/<model>:segment_definition_clause:personSourceCode", options: { sourceCode } }` |
| Out of that credit | Same clause with `exclude: true` |
| In person credit vs has a credited transaction | `personSourceCode` vs `transactionSourceCode` — different handlers |

`<model>` is `first_touch`, `crm_origin`, or `last_acquisition`. `sourceCode` containing `%` is `LIKE`. `exclude` is set on the clause; it is not a form property.

Rule: People in a **legacy** model for a source code, and out of the matching current model, are [e9-model/legacy.md](../e9-model/legacy.md). Read that file only when the user explicitly asked for legacy models. Do not add `@engine9/plugins/models/legacy:segment_definition_clause:personSourceCode` otherwise, even if `segmentDefinitionClauses` lists it.

### `segmentDefinitionClauses`

Every segment definition clause installed plugins publish. Use this to author a segment definition, then preview it with `segment` `command: "preview"`.

- Required: `account_id`
- Returns: `{ ok: true, account_id, segmentDefinitionClauses, errors }`
- HTTP: `GET /data/segment-definition/clauses`
- Preview a tree: MCP `segment` `command: "preview"` with `definition`, or `POST /data/segment-definition/preview`

### `report`

List, load, or run reports for an account. This is the only report system to code against. Plugin reports come from installed plugins (`<package>:reports:<key>`). `command: run` also accepts a portable JSON `definition` (hosted or inline). SQL is generated by `ReportWorker`. Full authoring + UI widget contract: [e9-reports](../e9-reports/SKILL.md). Legacy stored folders are a different tool and are not a schema: [legacy report folders](../e9-reports/legacy-folders.md).

- Required: `account_id`
- **command: list** (default) — catalog of **installed plugin** reports: `path`, `name`, `description`, `tags`, `plugin.instances`, **`filters`** (JSON Schema), component summaries
- **command: get** — definition without running. Requires `path`
- **command: run** — execute `path` **or** `definition` with `options` / `start` / `end` / `limit` / `offset`. Returns component `data` plus top-level `sql`. Mutually exclusive locators.

Example list:

```json
{ "account_id": "<account_id>" }
```

Example run (plugin path):

```json
{
  "command": "run",
  "account_id": "<account_id>",
  "path": "@engine9/plugins/reports/people:reports:subscription_status",
  "limit": 1000
}
```

Example run (inline definition):

```json
{
  "command": "run",
  "account_id": "<account_id>",
  "definition": {
    "name": "People count",
    "data_sources": { "default": { "table": "person" } },
    "sections": [
      {
        "components": [
          { "id": "people", "component": "StatCard", "name": "People", "metric": { "eql": "count(*)" } }
        ]
      }
    ]
  }
}
```

HTTP: `GET /data/reports`, `GET /data/reports/get?path=`, `GET|POST /data/reports/run` (`path` or POST `definition`).

### `legacyReportFolder`

Legacy stored report folders. Not plugins. Not the `report` tool. Do not call unless the user explicitly asked to list, read, or change visibility of a legacy report folder. Do not author, query, or code reports against the response. A small number of legacy accounts still open these folders; that is the only reason the tool exists.

Full contract, folder fields, and examples: [legacy report folders](../e9-reports/legacy-folders.md). Open that file only for an explicit request.

- Required: `command`, `account_id`
- **command: list** — stored folders. `include_standard: true` also returns compiled standard slug parents
- **command: get** — one stored folder by `id` (stored id or short). A standard slug is rejected
- **command: ensureChild** — create or flip the one child of `folder_id` (stored id, short, or standard slug) with `visibility` `public` or `private`. Admin role. `target_account_id`, when sent, must equal `account_id`
- **command: setVisibility** — set `public` or `private` on a stored `id`. Admin role

A public folder makes every report in it available without a per-report sign-in. A private folder does not. Success always includes `legacy: true` and a warning. Do not code against `data`.

### `timelinePerson`

Person- or source-filtered **current-identity** timeline + model inspect (`ModelWorker.inspectPerson`) and source-code model compare (`compareSourceCodes`). SQL lives on the server; prefer this over ad-hoc SQL. The conductor Timeline artifact is a shell over `command: inspect`; `/model` is a shell over `command: compareSourceCodes`.

Rule: `inspect` never loads `timeline_v3*`. Call **`timelinePersonLegacy`** for legacy tables. Current vs legacy contract: [e9-timeline — MCP: current vs legacy](../e9-timeline/SKILL.md#mcp-current-timeline-vs-legacy-timeline).

Rule: `inspect` requires `emails`, `person_ids`, `source_codes`, or `segment_id`. Unfiltered account-wide inspect is rejected.

- Required: `account_id`
- **command: inspect** (default) — requires `emails`, `person_ids`, `source_codes`, or `segment_id`. Returns entry-type min/max/count plus capped timeline detail and `model_*_person` when people resolve. `person_ids` is a number, string, or array of either (warehouse `person.id` is an integer — do not stringify). `source_codes` (comma-delimited; `%` is LIKE) scopes timeline queries. With `source_codes` it also returns `source_code_inputs` (code × entry type × input / plugin), `source_code_overlap` (people on two codes), and `source_code_model_credit` (credited code + `reason` per `model_*_person`), uncapped. Overlap and credit are skipped above 2,000,000 matched entries. Rows appear once, in `tables[]`. Missing tables are skipped. Do not join `person.id` to `person_id_int`.
- **command: compareSourceCodes** — all current `model_*_stats` by source code (`person_count`, `revenue`, `transactions`). Omit `source_codes` to union each model's top 10 by people and by revenue. Optional `models` subset. Returns `sql` for top-N selection and per-model stats. Pivot stems and `legacy: true` are in [e9-model/legacy.md](../e9-model/legacy.md); use them only when the user explicitly asked for legacy.
- **command: compareSourceCodesLegacy** — legacy pivot vs current. [e9-model/legacy.md](../e9-model/legacy.md). Only when the user explicitly asked for legacy.
- **command: summarizeSourceCodesLegacy** — pivot rows only. [e9-model/legacy.md](../e9-model/legacy.md). Only when the user explicitly asked for legacy.

All commands include top-level **`sql`**: `[{ id, sql, error, table? }]` — the statements executed for this request. Use that log when debugging inspect/compare results.

Example — person inspect (current only):

```json
{ "account_id": "test", "emails": "user@example.com" }
```

Example — person inspect by numeric `person.id`:

```json
{ "account_id": "test", "person_ids": 1517 }
```

Example — source-code scoped timeline:

```json
{ "account_id": "test", "source_codes": "EM_%" }
```

Example — why two codes for the same list get different model credit (read `source_code_inputs`, then `source_code_model_credit`):

```json
{ "account_id": "test", "source_codes": "ACQ_LIST_20260323_%,ACQ_LIST_20260324_%" }
```

Example — auto top source codes across current models:

```json
{ "account_id": "test", "command": "compareSourceCodes" }
```

Example — specified source codes:

```json
{ "account_id": "test", "command": "compareSourceCodes", "source_codes": "EM_%,MAIL" }
```

### `timelinePersonLegacy`

Legacy-identity timeline inspect (`ModelWorker.inspectPersonLegacy`). **Separate tool** from `timelinePerson` so the UI can load it independently (or not at all) and so it can be unregistered later.

- Required: `account_id`
- Optional: `emails`, `person_ids` (current `person.id` — email lookup only), `source_codes`, `row_limit`, `people_limit`
- Account-wide: `timeline_v3` min/max/count, `transaction_model_source_code`. `person_model_source_code` totals are skipped (no account-wide COUNT)
- With email / person_ids / source_codes: `person_model_source_code` totals by model; with email also person-level `timeline_v3_summary` / `person_model_source_code`. Type column is **`entry_type_label`**
- Do not join `person.id` to `person_id_int`. Future deployments will drop this tool.

Example — person legacy timeline:

```json
{ "account_id": "test", "emails": "user@example.com" }
```

Example — account-wide legacy aggregations:

```json
{ "account_id": "test" }
```

### `segment`

List or load rows from the account **`segment` table**, or schedule `SegmentWorker.buildSegmentPersonFile`. Do not use legacy `global_segment`. There is no free-text filter — **list → match in the agent → detail**.

- Required: `account_id`, `command` (`list`, `detail`, or `build`)
- **list** — summary rows from `segment` joined to `plugin` (`plugin_name`, `plugin_path`). Structured filters only: `plugin_id`, `plugin_path`, `segment_id` / `segment_ids`, `remote_segment_ids`, `build_type`, `submodule`, `fields`. Optional `fields: '*'` for all columns. Returns `sql`.
- **detail** — full `segment` row(s) plus plugin_name / plugin_path. Requires `segment_id` or `segment_ids`. Returns `sql`.
- **build** — enqueue a segment person-file build. Requires `segment_id` or `definition_path`. Optional: `plugin_id`, `filename`, `engine`, `duckdb_file`, `input_id`, `label`, `remote`.

Example list:

```json
{ "command": "list", "account_id": "test" }
```

Example list by plugin path:

```json
{ "command": "list", "account_id": "test", "plugin_path": "@engine9/schemas/channels/email" }
```

Example detail after matching a listed row:

```json
{ "command": "detail", "account_id": "test", "segment_id": "<uuid>" }
```

Example build by definition path:

```json
{
  "command": "build",
  "account_id": "test",
  "definition_path": "@engine9/schemas/channels/email:segments:email_openers_30d"
}
```

### `inventory`

Account warehouse inventory cache at `{account root}/cache/inventory.json.gz`. Prefer this over `task` for inventory. Reports take a long time to build — **always `get` first**.

- Required: `account_id`
- **command: get** (default) — `InventoryWorker.inventory`. Status only: if the gzip cache exists, `ready: true` plus path / size / modified_at. Does not parse the file. If not: `ready: false` (do not retry get as a workaround — offer `build`). Full report: `GET /data/inventory/report` (gzip bytes, `204` if missing) or MCP `file` with `filename: cache/inventory.json.gz`.
- **command: build** — schedule `InventoryWorker.buildInventorySummaryFile` via TaskWorker. Optional: `definition_path`, `tables`, `extra_tables`, `exclude_tables`, `input_directories`, `include_files`, `statistics`, `label`, `remote`. Standard builds omit input-store files. Does not wait for the report.

Example get:

```json
{ "account_id": "test" }
```

Example build:

```json
{ "command": "build", "account_id": "test" }
```

### Account / domain management (e9-account)

Account creation and domain secrets are **not** MCP tools. Use the **e9-account** Cloudflare Worker (`cloud-services/e9-account`):

1. Auth with Delegate (`GET /auth/login` → `/auth/delegate`)
2. `POST /v1/accounts/create` — optional `{ slug, name, backend }`; returns endpoints + `public_api_key` (not shared secret)
3. `GET /v1/accounts/:slug/shared-secret` — same owner only

Canonical store: ACCOUNT_REGISTRY D1. KV: `DOMAINS_KV` + `DOMAIN_API_KEYS`.

### `eql`

Runs a SELECT built from an EQL object and returns generated SQL plus query rows. Hard-capped at **10000** rows: a missing or larger `eql.limit` is rewritten before execution. Responses include `max_rows` and `truncated`.

- Required: `account_id`, `eql` (query object with `table`, `columns`, `conditions`, etc.)

For EQL **expression fragments** (not a full query), use `sql` with `command: "compile_eql"` instead.

Full EQL syntax, query-object shape, and samples: [e9-eql](../e9-eql/SKILL.md).

### `sql`

Realtime SQL and schema introspection via `SQLWorker` (replaces the former `worker_invoke` allowlist).

| command | Purpose |
|---------|---------|
| `query` (default when `sql` is set) | Execute a single SQL statement. SELECT/WITH are hard-capped at **10000** rows (`LIMIT` rewritten before execution); `truncated` when the cap is hit |
| `describe` | Column schema for `table` |
| `indexes` | Indexes for `table` |
| `tables` (default when `sql` omitted) | List/filter table names (`filter`, `includeTemp`, …) |
| `info` | Driver/dialect info |
| `histo` | Date histogram on a datetime column (index not required; default prefers indexed) |
| `compile_eql` | EQL expression → SQL fragment (`eql` + `table`) |

Examples:

```json
{ "account_id": "test", "sql": "select 1" }
{ "account_id": "test", "command": "describe", "table": "person" }
{ "account_id": "test", "command": "tables", "filter": "person" }
{ "account_id": "test", "command": "histo", "table": "transaction", "column": "ts" }
```

There is **no** `worker_invoke` tool. Plugin methods still use `task` (async).

### `analyze`

Analyzes table contents via `SQLWorker.analyze`. Prefer this over hand-written `MIN` / `MAX` / `COUNT(DISTINCT)` when the user wants a summary of a SQL table. Column-stat contract, sample limits, and the date-histogram overwrite rules: [e9-eql — Analyzing a table](../e9-eql/SKILL.md#analyzing-a-table).

- Required: `account_id`, `table` (passed to `SQLWorker.tables({ filter })`)
- Optional: `max_tables` (default 3, max 10), `target_buckets` (default 10; date histogram only)
- Workflow:
  1. `tables({ filter })` — regex first; if no matches, language-token fallback on `filter`
  2. `analyze` on each matched table (sample + optional histo in parallel)

Response: `{ ok, filter, matched_tables, analyzed_tables, truncated, analyses }`. Each analysis is `{ table, records, table_records, columns }`. `table_records` is `count(*)`. Column stats live on `columns`; histogram buckets are merged onto those same objects.

| Column field | Meaning |
|--------------|---------|
| `name`, `type` | Column name and inferred type (`string`, `int`, `bigint`, `double`, `decimal`, `date`, `datetime`, `uuid`) |
| `min`, `max` | Sample range. When a histogram runs, every datetime column is replaced with full-table SQL min/max |
| `empty` | Null or missing values in the sample |
| `distinct` | Distinct values seen in the sample |
| `sample` | Up to 32 most frequent sample values (stringified) |
| `min_length`, `max_length` | Present on string columns |
| `buckets` | On datetime columns when a histogram runs: `{ range, start, end, records, min, max }` |
| `bucket_column` | `true` on the histogram column (`ts`, then `created_at`, then `modified_at`, else the first indexed datetime leading column) |
| `bucket_unit` | `day`, `week`, `month`, `quarter`, or `year` |

Rule: `table_records` is `count(*)`. Sample `min` / `max` / `distinct` / `empty` / `sample` / `records` cover up to 10000 rows (5000 from the start plus 5000 highest primary-key rows when a primary key exists). They are not full-table aggregates. Histogram `MIN` / `MAX` and `buckets[].records` on datetime columns are full-table. `analyze` only auto-runs the histogram when an indexed datetime column exists; for unindexed dates use `sql` `command: "histo"` with an explicit `column`.

Standalone date histograms: `sql` with `command: "histo"`. Schema-only: `sql` `describe` / `indexes` / `tables`.

Example — user says "Summarize the ROI transaction table" → call `analyze`:

```json
{ "account_id": "test", "table": "ROI transaction", "target_buckets": 10 }
```

### `plugin_id`

Computes `plugin_id` from `account_id` and `remote_plugin_id`.

### `input_id`

Computes `input_id` from `plugin_id` and `remote_input_id`.

### `chat`

Store and replay account-scoped conversations.

- Required: `account_id`
- Actions: `send` (default), `history`, `list`, `sample`, `list_samples`

### `input`

Debug any account input, and retrieve store files by `input_id` without AWS/S3 credentials. Generic over `input_type`: the tool does not special-case messages, transactions, plugins, or other types. Conductor `/input` is a shell over this tool. Type chips on that screen come from the distinct types this tool returns, with a client-side preferred order. The server does not ship that list.

**Third-party retrieval:** with only an `input_id`, list then download. Subdirectories use a second `files` call with `path`. `download` defaults to **100MB**; when still `truncated`, call again with `start: end + 1`. MCP `file` stays at a 300KB sample cap.

```json
{ "command": "files", "account_id": "<account_id>", "input_id": "<uuid>" }
{ "command": "files", "account_id": "<account_id>", "input_id": "<uuid>", "path": "batched" }
{ "command": "download", "account_id": "<account_id>", "input_id": "<uuid>", "filename": "batched/foo.batch.csv" }
```

Rule: Do **not** use local `aws s3`, client AWS credentials, shell S3 sync, or `e9 fileworker` against `s3://…` to fetch input-store files. Use MCP `input` `files` → `download` (or `summary`).

Rule: Listed `name` values are **relative to the input store root** (e.g. `batched/seen_records.txt`, not bare `seen_records.txt`). Pass that same string as `filename` to `download` / `summary`.

Rule: `path` on `files` is a directory `name` from a prior listing (or omit / `""` for the store root). Response includes `path` and `directory` (resolved listing path). `path` is on the MCP tool schema for discovery.

Rule: Reject `..`, absolute paths, and `s3://` (or other object-store) URIs for `path` / `filename`.

Rule: If the data required for the user’s question is not available through MCP, note that and stop. Do not work around with local object-store tooling.

- Required: `account_id`
- **command: list** (default) — rows from the warehouse `input` table, joined to `plugin` for `plugin_name` / `plugin_path`, newest `modified_at` first. Optional exact `input_type` (string, comma-separated, or array), `plugin_id`, and `q` (substring on remote id, remote name, input id, plugin name, plugin path). Also returns `input_types` (`{ input_type, inputs }`) so a client can build filters. Includes `sql`. Default limit 200 (max 500).
- **command: files** — one level of that input’s store (`FileWorker.list`). Requires `input_id`. Optional `path` (directory `name` from a prior listing, e.g. `"batched"`; omit or `""` for root). Each entry `name` is store-relative. Response includes `path` and `directory` (resolved listing path). Rejects `..`, absolute paths, and `s3://` URIs. Default limit 40 (max 200); page with `offset` when `truncated`.
- **command: download** — read one file returned by `files` through the server (local / `s3://` / `r2://` / `gs://`). Requires `input_id` and `filename` set to the listed store-relative `name` (e.g. `batched/foo.batch.csv`). Default/max **100MB** (`max_bytes`). Text → `encoding: "utf8"`; binary → `encoding: "base64"`. Parquet returns a small JSON record sample (`encoding: "object"`). No client AWS credentials.
- **command: summary** — record count and a row sample for one store-relative `filename` returned by `files`. Requires `input_id` and `filename`. `.json` and `.json5` (optional `.gz`) use `FileWorker.json` and return `format: "json"` plus the parsed `json` value. A JSON array’s length is `records`; a JSON object has no record count. Other files use `FileWorker.sample` (default 8 rows, max 25). Their record count prefers that file’s `records` on `metadata.json` when present (`records_source: "metadata"`). Otherwise `FileWorker.count` reads the whole file (`records_source: "scan"`). Summary does not pass `limit` to `count`: that option is forwarded to the parser, and `limit: 1` stops on the header and returns 0 records.
- **command: deleteFiles** — delete every file in that input’s store directory, including files inside subdirectories, then remove those subdirectories. Requires `input_id` and the admin role. The directory comes from the input id; do not pass a path. Files go through one `FileWorker.removeFiles` call. Does not delete the warehouse `input` row, timeline rows, or anything outside that folder. Call it only after `files` has been shown and the user has confirmed that folder. Do not call it in the same turn that lists the files.

Example list:

```json
{ "command": "list", "account_id": "<account_id>", "input_type": "message" }
```

Example files (root, then subdirectory):

```json
{ "command": "files", "account_id": "<account_id>", "input_id": "<uuid>" }
```

```json
{ "command": "files", "account_id": "<account_id>", "input_id": "<uuid>", "path": "batched" }
```

Example download (store-relative name; whole file up to 100MB):

```json
{
  "command": "download",
  "account_id": "<account_id>",
  "input_id": "<uuid>",
  "filename": "batched/foo.batch.csv"
}
```

Example download next window when still `truncated` (>100MB):

```json
{
  "command": "download",
  "account_id": "<account_id>",
  "input_id": "<uuid>",
  "filename": "batched/foo.batch.csv",
  "start": 100000001
}
```

Example summary:

```json
{
  "command": "summary",
  "account_id": "<account_id>",
  "input_id": "<uuid>",
  "filename": "batched/foo.batch.csv"
}
```

Example deleteFiles (only after the user confirms that store folder):

```json
{ "command": "deleteFiles", "account_id": "<account_id>", "input_id": "<uuid>" }
```

### `file`

Read a small slice of an account file via `FileWorker.stream` (local, `s3://`, `r2://`, `gs://`). Hard-locked to the scoped `account_id`.

- Required: `account_id`, `filename` (or `path`)
- `filename` may be relative (`export/inventory.json5`) or rooted (`s3://engine9-accounts/<account_id>/…`). Relative paths resolve under `ENGINE9_STORED_INPUT_PATH/<account_id>`. Paths outside the account, other accounts, or `..` escapes are rejected.
- Optional: `start` / `end` (inclusive byte offsets, same idea as `GET /log`). Default is the first 300KB. Window is capped at 300KB. Negative `start` tails from the end.
- Returns `{ ok, filename, content, start, end, bytes, size, truncated }`

Example:

```json
{ "account_id": "test", "filename": "export/inventory.json5" }
```

### `apiKey`

Create and manage engine9 API keys (`e9key_` / `e9publickey_`) and their scopes. Keys are **generic non-session auth** for HTTP APIs (public signup/payment forms, inbound, Task API, and other scoped routes); the scope list is what a key can do. MCP itself stays on a user session and does not accept `e9key_`. Storage is `@engine9/core` `SqlApiKeyStore` (account `api_key` table, hash only). Prefer this over CLI or MCP `task`. Full contract: [e9-api-key](../e9-api-key/SKILL.md).

- **catalog** (default when `account_id` omitted) — known scopes and form fields. No database.
- **list** (default when `account_id` set) — keys for the account (no plaintext)
- **get** — one key by `id` (no plaintext)
- **create** — plaintext returned once (`shown_once: true`). Required: `scopes`
- **update** — name / scopes / `default_role_id` / `expires_at` / `active` without rotating
- **revoke** — deactivate
- **rotate** — new plaintext once; old id revoked

Do not schedule `createApiKey` via `task`. Do not send `e9key_` credentials to MCP.

Example catalog:

```json
{ "command": "catalog" }
```

Example create:

```json
{
  "command": "create",
  "account_id": "test",
  "name": "partner-tasks",
  "scopes": ["tasks:read", "tasks:schedule"]
}
```

## On-demand tasks

MCP `task` (default `action: "schedule"`) and REST `POST /tasks/schedule` use the same **on-demand** names: **`path` + `method`** (no `flow_id`).

For **multi-step flows** (identity rebuild, etc.), prefer `flow_id` / `flow_path` — see [e9-tasks-api/deploy-flow.md](../e9-tasks-api/deploy-flow.md). Do not hand-expand flow steps into on-demand schedules.

### Existing Frakture dataflows (console Run)

To launch a dataflow already in the Frakture console (e.g. Load Messages), pass its Mongo id as `flow_id`. With `remote` default true, engine9 does **not** pull the definition — it posts `dataflow_id` to Frakture `POST /tasks/schedule` → `DataFlowBot.createJoblist` (same as console Run / GraphQL `dataflow_run`). First task is paused by default (`pause_first`); resume to start.

```json
{
  "action": "schedule",
  "account_id": "<account_id>",
  "flow_id": "<dataflow_id>",
  "pause_first": false
}
```

Built-in slugs such as `identity-rebuild` still resolve locally first. Use `getFlow` with `remote: true` only when you need to inspect the definition, not to schedule.

Per-step option overrides: `tasks: [{ "task_key": "<step>", "options": { … } }]` on `schedule` (same as REST `POST /flow_runs/`). For a dataflow id they are PATCHed onto the new task runs; misses are in `result.override_warnings`.

### Paused runs

Test a flow task by task by starting it paused. Files are the intermediates: an upstream task writes a path into its output (`output.filename`) and a downstream option reads it through `{{tasks.<task_key>.output.filename}}`.

1. `task` `action: "schedule"`. The first task run is held PAUSED by default (`pause_first`, default true); the response has `flow_run_id`. `pause_first: false` starts it straight away.
2. `taskData` `command: "io"` with `task_run_id` → `inputs` / `outputs` FileRefs (`key`, `path`, `exists`, `size`, `records`, `origin`: `upstream` / `sample` / `override` / `option` / `output`, `template`, `upstream_task_key`, `original`, `error`). `samples: true` adds `columns` + `rows`. Paths outside the account are never read.
3. Optional, on a held task: `taskData` `command: "makeSample"` (`filename`, `limit`, `flow_run_id`, `task_key`) writes `samples/<flow_run_id>/<task_key>/<name>.sample-<N>.csv`; `command: "setInput"` (`task_run_id`, `key`, `filename` **or** `value`) changes one option on a PENDING/PAUSED run and records `_e9_overrides[key] = { original, at }`. Send `value` = `original` to revert. 409 when the run is not held. `command: "previewStep"` dry-runs the held task's transforms on sample rows.
4. `task` `action: "resume"` with `task_run_id` → the flow runs on from that task. To hold a later task too, `task` `action: "pause"` on its `task_run_id` (find it with `listTasks`) while an earlier one runs. A step that writes to an outside system is refused while the run has sample or override inputs unless `confirm_external: true`.

There is no step mode any more (`step: true` and `runStep` are gone): pause a task to hold it.

`taskData` `command: "sample"` (`filename`, `limit`, `count`) returns rows and a record count for any account file.

### Built-in engine9 Workers

Every bootstrapped account has `@engine9/plugins/e9workers`. Pass that path plus a worker submodule. **Do not** call MCP `account` to look up a plugin id. **Do not** install a separate Echo plugin.

| On-demand `path` | Typical `method` |
|------------------|------------------|
| `@engine9/plugins/e9workers:EchoWorker` | `echo` (smoke test) |
| `@engine9/plugins/e9workers:SQLWorker` | `query` |
| `@engine9/plugins/e9workers:SegmentWorker` | `list`, `detail`, `build`, `buildSegmentPersonFile` |
| `@engine9/plugins/e9workers:InventoryWorker` | `inventory` (cache lookup), `buildInventorySummaryFile` |

Echo smoke test:

```json
{
  "account_id": "test",
  "path": "@engine9/plugins/e9workers:EchoWorker",
  "method": "echo",
  "options": { "message": "hello from echo", "seconds": 1 }
}
```

### Other installed plugins

For account-specific plugins (RENxt, …), discover `path` + `method` from MCP `account` plugins, then call `task`. Slash shorthand (`renxt/people`) is resolved against that list.

## Fallback workflow: no native match → `account` → `task`

**Rule:** Installing a package is a native match. Use MCP `plugin` `install` ([e9-plugin](../e9-plugin/SKILL.md)). Do not enter this fallback.

When the user's request does not map cleanly to a native tool:

1. **Ensure account scope** — `account_id` must be known from **this chat session** (`engine9.account_id` after `/e9a`), an explicit user statement, or one MCP `account` search when the user asked you to find matching accounts. If missing, **ask the user** or suggest `/e9a <account_id>` and stop. If search `count` is `0`, **stop**. Do not resolve the account by any other mechanism.
2. **Pick the schedule mode:**
   - **Predefined / built-in flow** (`flow_id` such as `identity-rebuild`, or account-published slug): call `task` with `flow_id` only (optional `label`). First task is **paused** by default — resume `paused_task_run_id` to start. See [e9-tasks-api deploy-flow.md](../e9-tasks-api/deploy-flow.md).
   - **On-demand built-in** (`@engine9/plugins/e9workers:<Worker>` such as Echo): call `task` with `path` + `method`. Skip plugin discovery.
   - **On-demand account plugin**: continue with steps 3–4.
3. **Call `account`** immediately with `{ "account_id": "<account_id>" }` (plugins command). On a SQL Server account this cannot work; schedule with `bot_id` instead ([Accounts on SQL Server](../e9-tasks-api/sql-server.md)). If this fails (including `getPluginMetadata`), **stop** — do not call `task`. That metadata load must be fixed before scheduling a non-`engine9` on-demand task can continue.
4. **Scan the returned plugins** for a matching path/method combination:
   - Each plugin has a `path` (e.g. `@frakture-com/channelbots/RENxtBot`) and `metadata.submodules` with method lists.
   - Match user intent to a plugin path + submodule + method name.
   - Resolve alias/submodule shorthand (e.g. `renxt/people`) against `metadata.alias` and `metadata.submodules` keys.
5. **Call `task`** with the resolved `path`, `method`, `account_id`, and any `options`. No `flow_id`.

Do not invent paths or methods for account plugins — only use combinations present in the `account` response. Do not mix `flow_id` with `path`/`method`.

### Path resolution for `task`

Prefer these forms:

- **Built-in workers (no lookup):** `@engine9/plugins/e9workers:EchoWorker`
- **Account plugin colon paths:** `@frakture-com/channelbots/RENxtBot:People`
- **Slash alias** for installed plugins (`renxt/people`) — resolved by the server; agents should resolve against cached `engine9.plugins` (from `/e9a`) first

Do **not** use remote-legacy dotted paths (`channelbots.RENxtBot.People`).

### Example: scheduling a plugin method

User: "List custom fields on RENxt people for account `<account_id>`"

1. No native tool for this specific plugin method → fallback path.
2. Call `account` with `{ "account_id": "<account_id>" }`.
3. Find plugin with alias `renxt`, submodule `People`, method `listCustomFields`.
4. Call `task`:

```json
{
  "account_id": "<account_id>",
  "path": "@frakture-com/channelbots/RENxtBot:People",
  "method": "listCustomFields"
}
```

5. To poll status, call `task` again with `action: "listTasks"` and `flow_run_id` / `task_run_ids` from the schedule response.

## Account-scoped calls

All tools except `ok`, `plugin_id`, and `input_id` require authentication. Account-scoped tools (including `file` and `apiKey` except `command: catalog`) require an `account_id` the signed-in user can access. Do not guess account ids. If MCP does not return the account or parent, stop. Do not resolve it by any other mechanism.

### Parent / all scope — do not fan out DB access

When the user asks for **all accounts**, **parent** children, or other multi-account remote flow-run views (e.g. list errored remote runs via MCP `task` `action: "list"` → `TaskWorker.listRemoteFlowRuns` / remote-legacy `POST /flow_runs/filter`):

- Do **not** call `account` plugins (or any account-DB worker) once per child to “check access”.
- Do **not** use the first id in a parent/all list as a required DB-connected `account_id` before the remote list.
- Drive the request with remote multi-account filters (`parent_account_id`, `account_ids`, etc.) and status filters. Use Prefect `state_type` values only (`FAILED`, `RUNNING`, `COMPLETED`, `PAUSED`, …). Legacy Mongo tokens (`complete`, `error`, `in_progress`) are **rejected with 422**. Account database connectivity is not a prerequisite for remote-legacy flow-run list reads.
- The hard-stop on `Cannot connect to the … database` still applies to tools that truly need that account DB (`sql`, `eql`, `lookup`, `timelinePerson`, `timelinePersonLegacy`, single-account plugin schedule path resolution). It must **not** block multi-account remote flow-run listing.
- Listing is one request. **Counting or metrics** for those runs is also one request (`task` `action: "count"` / `"metrics"` — same `parent_account_id` / `account_ids`). **Archiving or bulk-retrying** those runs is also one request: reuse the same `parent_account_id` / `account_ids` and send every `flow_run_id` together ([bulk archive](#bulk-archive--retry-of-flow-runs)). Do **not** fan out one MCP call per child.

### `task` action `list` — remote flow runs

MCP `task` with `action: "list"` calls `TaskWorker.listRemoteFlowRuns` (`POST /flow_runs/filter` on the remote-legacy Task API). Returns **flow runs only** — nested `task_runs` are not included. Each flow run includes `account_id`, `parent_account_id` (first id in that account's `parent_ids`, or `null`), `parent_ids`, and `dataflow_id` (the Frakture dataflow the run came from).

**Runs of one flow:** pass `flow_id` set to the Frakture dataflow id — the same id as `getFlow` with `remote: true`, and the `dataflow_id` on a listed run. The server sends it to Frakture as `dataflow_id`. `count` and `metrics` take the same `flow_id`.

```json
{ "action": "list", "account_id": "<account_id>", "flow_id": "<dataflow_id>", "limit": 25 }
```

Rule: For a remote listing, `flow_id` is the dataflow id, not a flow slug. Check `dataflow_id` on returned runs when exact results matter: a Frakture deployment that predates the filter ignores it and returns runs of every dataflow.

MCP `task` with `action: "count"` calls `POST /flow_runs/count` (same filters as list). Returns `{ count }`. Use with the current `status` filter for “N of total”.

MCP `task` with `action: "metrics"` calls `POST /flow_runs/metrics`. Returns `{ count, total, FAILED, RUNNING, COMPLETED }` (extra types such as `PAUSED` only when matching). Rule: omit `status` so pills ignore the current state filter.

MCP `task` with `action: "listTasks"` (or `"debug"`) calls `TaskWorker.listRemoteTaskRuns` (`POST /task_runs/filter` on the remote-legacy Task API) for a specific `flow_run_id` / `task_run_ids`. The result is `{ task_runs: [ … ], flow_run? }` — the same shape as REST `POST /task_runs/filter`. Pass `remote: false` to list local runs. Each `task_run` / `flow_run` includes `account_id`, `parent_account_id`, and `parent_ids`. Each `task_run` includes **`log_link`** (`/task_runs/{id}/log` on the Task API). Listings omit **`checkpoints`**. Display `state.name` (aka `state_name`); color/group by `state.type` (`state_type`). Render commands from `allowed_actions` (`pause`, `resume`, `retry`, `stop`, `update_options`, `reset_checkpoints`). Do **not** read deprecated `status` (Mongo vocabulary).

MCP `task` with `action: "getFlow"` returns one flow definition. The default reads a local definition: `flow_id` (a built-in slug such as `identity-rebuild`) or `flow_path` (a JSON5 file). Set `remote: true` to call Frakture `GET /flows/:id` (`TaskWorker.getRemoteFlow`) with `flow_id` set to the dataflow id. That body is an engine9 flow (`id`, `name`, `tags`, `labels`, `tasks` with `path`, `method`, `assignee`, `options`). `labels.disabled` is `"true"` or `"false"` when the dataflow has the flag.

MCP `task` with `action: "setDisabled"` enables or disables that remote dataflow. Pass `flow_id` (the dataflow id) and `disabled` (`true` to disable, `false` to enable). It calls `TaskWorker.putRemoteFlow`, which `PUT`s `{ "labels": { "disabled": <boolean> } }` to Frakture `PUT /flows/:id`. The same partial body is what engine9 `PUT /flows/:id?remote=true` forwards. The response is the saved flow. Requires the admin role. `dry_run: true` returns the would-be diff and does not write.

Rule: `setDisabled` writes `dataflow.disabled`. The Frakture cron scheduler (`DataFlowBot.run`) skips a dataflow with `disabled: true`. A run already in progress keeps going. Console Run, triggers, spawn, listeners, and email starts ignore the flag.

```json
{ "action": "setDisabled", "account_id": "<account_id>", "flow_id": "<dataflow_id>", "disabled": true }
```

MCP `task` with `action: "setSchedule"` sets that dataflow's cron. Pass `flow_id` and `cron` (the `schedule.cron` string from `getFlow`, for example `0 6 * * *`). An empty string clears the cron. It `PUT`s `{ "schedule": { "cron": "<cron>" } }` to the same Frakture `PUT /flows/:id`. The write clears `next_run` so the scheduler recomputes the next time. A non-empty cron sets `status` to `scheduled`. Jobs, name, and `disabled` stay as they are. Requires the admin role. `dry_run: true` returns the would-be diff and does not write.

```json
{ "action": "setSchedule", "account_id": "<account_id>", "flow_id": "<dataflow_id>", "cron": "0 6 * * *" }
```

#### Publish a flow file as a remote dataflow

engine9 flows are files. MCP `task` `action: "publishFlow"` copies one flow file onto the Frakture scheduler: it creates the file's dataflow the first time and updates it after that. Requires the admin role. It runs only when you call it. Nothing syncs, disables, or deletes dataflows when files change or are removed.

Rule: The file's location is the lookup. `publishFlow` stores it as `labels.source` (Frakture `flow_source`). The next publish with the same `source` updates that dataflow instead of creating another. The tasks always come from the file.

There are two ways to send the flow. Both use the same lookup.

| Where the file lives | Send | `labels.source` |
|----------------------|------|-----------------|
| The engine9-accounts repo deployed on the MCP server | `flow_path`: `engine9-accounts/<org>/<account>/<dir>/<name>.flow.json5` | The `flow_path` |
| Anywhere else: your own GitHub repo, a URL, a local checkout | `definition` (the parsed flow file) and `source` | The `source` you pass, e.g. `github:<org>/<repo>@main:<path>.flow.json5` |

With `flow_path`, the server reads the file from `ENGINE9_ACCOUNT_DIR` the same way it reads an export `definition_path`, so push and deploy the file first. The file must set `labels.account_id` to the `account_id` you call with.

With `definition` + `source`, the server never reads `source`. It is only a name. Use one that says where the file lives so a reader can find it. `labels.account_id` in the definition is optional; when it is set it must equal `account_id`. Do not send `flow_path` with `definition`.

Rule: Keep `source` the same for one file. A different string (a renamed file, another branch in the name) creates a second dataflow. The old one keeps running on its cron until you disable it with `setDisabled`.

Rule: Task options that name files, such as an ExportWorker `definition_path`, are read by the worker when the task runs, not at publish. Those files must be readable there, for example under `engine9-accounts/` on the server, even when the flow itself was sent as `definition`.

What one publish does:

1. Loads the flow (from `flow_path`, or normalizes `definition`). It needs at least one task.
2. Picks each task's Frakture bot from the account's installed plugins, the same as `schedule`. A task whose plugin is not installed fails the publish.
3. Calls Frakture `POST /flows/filter` with `{ source }`. One match: `PUT /flows/:id`. No match: `POST /flows`. More than one: error; disable or delete the extras first.
4. Sends `name`, `tags`, `labels` (with `account_id` and `source`), `tasks`, and `schedule.cron` when the flow has one. A flow without `schedule` leaves the stored cron alone. `labels.disabled` changes only if the flow sets it.

Run `dry_run: true` first. It returns `operation` (`create` or `update`), and for an update the would-be diff, without writing.

```json
{
  "action": "publishFlow",
  "account_id": "<account_id>",
  "flow_path": "engine9-accounts/<org>/<account>/<dir>/<name>.flow.json5",
  "dry_run": true
}
```

From outside the server, post the flow you parsed from your file:

```json
{
  "action": "publishFlow",
  "account_id": "<account_id>",
  "source": "github:<org>/<repo>@main:<dir>/<name>.flow.json5",
  "definition": {
    "id": "<name>",
    "name": "<Flow name>",
    "labels": { "account_id": "<account_id>" },
    "schedule": { "label": "Every 2 hours", "cron": "0 */2 * * *" },
    "tasks": [
      { "task_key": "<step>", "name": "<Step>", "path": "<plugin path>", "method": "<method>", "options": {} }
    ]
  }
}
```

The result is `{ ok, operation, dry_run, dataflow_id, source, result }`. Check it with `getFlow` `remote: true` and `flow_id` set to `dataflow_id`; `labels.source` and `schedule.cron` should match what you sent. To stop the schedule, use `setDisabled` or `setSchedule` with an empty `cron`.

MCP `task` with `action: "get"` calls `GET /task_runs/:id` (`TaskWorker.getRemoteTaskRun`). This is the single-task detail read: `resolved_options`, `output`, and **`checkpoints`** (`[{ modified, options }]` from worker `modify_history`). A task can have **multiple** checkpoints, oldest first. Checkpoints can exceed 1MB — request them only for one task. Workers write them; `PATCH` does not create a checkpoint. **Retry does not clear them.** `allowed_actions` includes `reset_checkpoints` when the job has checkpoints.

MCP `task` with `action: "resetCheckpoints"` (alias `"reset_checkpoints"`) calls `POST /task_runs/:id/reset_checkpoints`. Reset only walks **back from the most recent**: `start_index` N keeps `checkpoints[0 .. N)` and drops later ones. Omitted / `0` clears all (RESET ALL). You cannot yank a checkpoint out of the middle while keeping later ones. Same as GraphQL `job_reset_checkpoint`. Not status-gated.

MCP `task` per-task-run controls (Firebase / MCP session — **do not** send `e9key_` keys):

| Action | Task API | Notes |
|--------|----------|--------|
| `start` | `POST /task_runs/:id/retry` | Run now. Accepts `force`, `start_after: "previous"`, `start_after_task_run_id` |
| `retry` + `task_run_id` | `POST /task_runs/:id/retry` | Same as start; required for "Run after previous job" |
| `pause` / `resume` | `POST /task_runs/:id/pause` / `/resume` | True pause (not job kill). Offer only when `allowed_actions` contains the command |
| `stop` | `POST /task_runs/:id/stop` | Kill. `set_state` `CANCELLED` equivalent |
| `updateOptions` | `PATCH /task_runs/:id` `{ options }` | Pending/paused only; 409 when RUNNING/terminal |
| `describe` | `POST /tasks/describe` | Method option metadata for `path` (marketplace first, then Frakture). `method` optional. Does not enqueue |
| `getFlow` | `GET /flows/:id` | Flow definition. Built-in slug (`flow_id`) or JSON5 file (`flow_path`). `remote: true` reads a Frakture dataflow id |
| `setDisabled` | `PUT /flows/:id` `{ labels: { disabled } }` | Enable (`disabled: false`) or disable (`disabled: true`) a remote dataflow. Admin. Cron schedule only. `dry_run: true` previews the diff |
| `setSchedule` | `PUT /flows/:id` `{ schedule: { cron } }` | Set the remote dataflow cron (`cron` from getFlow `schedule.cron`). Empty `cron` clears it and `next_run`. Admin. `dry_run: true` previews the diff |
| `publishFlow` | `POST /flows/filter` `{ source }`, then `PUT /flows/:id` or `POST /flows` | Create or update the dataflow for one flow file. `flow_path` (engine9-accounts/ on the server) or `definition` + `source`. Admin. `dry_run: true` previews |
| `get` | `GET /task_runs/:id` | Single-task details including **`checkpoints`**. Do not use `listTasks` for this |
| `resetCheckpoints` | `POST /task_runs/:id/reset_checkpoints` | Walk back checkpoints. `{ "start_index": 0 }` (default) is RESET ALL; `N` keeps the first N (oldest) and drops later ones. Cannot yank from the middle. Retry does not clear. Alias: `reset_checkpoints` |
| `log` / `output` | `GET /task_runs/:id/log` / `/output` | `{ log_link, log, truncated }` and optional signed **`log_url`** from remote-legacy; prefer **`log_link`** for integrations |
| `archive` / bulk `retry` | `POST /flow_runs/archive` / `/retry` | All `flow_run_ids` in one call. After parent/all list, pass `parent_account_id`. **`user_id` is not required**. See [bulk archive](#bulk-archive--retry-of-flow-runs) |
| `count` | `POST /flow_runs/count` | Same filters as `list` (including `flow_id`). `{ count }`. Ignores limit |
| `metrics` | `POST /flow_runs/metrics` | FAILED / RUNNING / COMPLETED pills. Omit `status` so pills ignore the current state filter |

Same account-scope auth as `action: "list"` (account header + bearer). Do **not** ask the user for a remote-legacy `user_id`.

Status filters take Prefect types only, e.g. `{ "status": ["FAILED"] }`. `422` = invalid body, legacy status token, retry of a RUNNING run without `force`, or `resetCheckpoints` with a non-integer `start_index`. `409` = action not in `allowed_actions` (Prefect-styled message).

Example — walk back the most recent checkpoint (keep the first two):

```json
{
  "action": "resetCheckpoints",
  "account_id": "<account_id>",
  "task_run_id": "<task_run_id>",
  "start_index": 2
}
```

Example — errored flow runs under a parent:

```json
{
  "action": "list",
  "account_id": "<parent_account_id>",
  "parent_account_id": "<parent_account_id>",
  "status": ["FAILED"],
  "limit": 300
}
```

Status pills for the same parent (no `status` so FAILED / RUNNING / COMPLETED are independent of the list filter):

```json
{
  "action": "metrics",
  "account_id": "<parent_account_id>",
  "parent_account_id": "<parent_account_id>"
}
```

### Bulk archive / retry of flow runs

`action: "archive"` and bulk `action: "retry"` take **every** `flow_run_id` in one MCP call. Do **not** archive or retry one id at a time. Do **not** send `user_id`. Confirm with the user before a mass archive (count + how many accounts). Prefer terminal runs (`COMPLETED`, `FAILED`, `CANCELLED`, `CRASHED`) unless the user asked to archive in-progress work. The worker chunks at **500** ids (remote find/archive limit) — that is still one MCP call.

Single account:

```json
{
  "action": "archive",
  "account_id": "<account_id>",
  "flow_run_ids": ["<flow_run_id>", "<flow_run_id>"]
}
```

#### Multiple accounts (parent / all — 100+ children)

`action: "list"` already returns errored runs across children in one request (`parent_account_id` / `account_ids`). Frakture `POST /flow_runs/archive` is the same: it looks up job lists by **global** ids. The only thing that used to force 100 remote hops was engine9 sending `X-Account-Id` for a single owner, which made Frakture skip every other account's ids.

**Do not** make one MCP `task` call per child. **Do not** add a JSON-RPC / generic batch endpoint. Pass the same multi-account flag as list so the remote hop **omits** `X-Account-Id` (server-token admin context, same as list). Then one Frakture POST archives every id, regardless of which child owns it.

1. **List once** — `{ "action": "list", "account_id": "<parent_account_id>", "parent_account_id": "<parent_account_id>", "status": ["FAILED"], "limit": 300 }` (page if needed). No per-child DB.
2. Collect every flow run `id`. Confirm with the user.
3. **Archive once** with those ids and the same `parent_account_id` (or `account_ids`):

```json
{
  "action": "archive",
  "account_id": "<parent_account_id>",
  "parent_account_id": "<parent_account_id>",
  "flow_run_ids": ["<flow_run_id_1>", "<flow_run_id_2>"]
}
```

`account_id` is MCP auth (must be an account the user can access — typically the parent). `parent_account_id` / `account_ids` is what drops the remote account header. Omit that flag and mixed-owner ids are silently skipped.

REST: `POST /flow_runs/archive` with `flow_run_ids` plus `parent_account_id` or `account_ids` in the body. See [e9-tasks-api endpoints](../e9-tasks-api/endpoints.md#post-flow_runsarchive).

Bulk `retry` with `flow_run_ids` uses the same flag. Per-task `retry` (`task_run_id`) stays single-run.

## Quick validation flow

After [Step 0 — Log in](#step-0--log-in-always-first):

1. Call `whoami` with the `account_id` to confirm who is signed in and their access to it (without one if the id is unknown).
2. If account id is unknown, call `account` with `command: "search"` and the known filters (prefix/parent/plugin). If `count` is `0`, **stop** — do not read compiled catalogs. Otherwise set scope via `/e9a <account_id>` or call `account` plugins to cache methods.
3. Call `lookup` with a known email to validate account-scoped data access.
4. For parent/all **remote flow-run** requests, skip step 2–3 per-child probes — use multi-account remote filters only.

## Related documentation

| Topic | Documentation |
|-------|---------------|
| How MCP lists accounts (flat `parent_ids`) | [server/api/mcp/accounts.md](../../server/api/mcp/accounts.md) |
| Install plugins on accounts | [e9-plugin](../e9-plugin/SKILL.md) |
| Cursor setup and `/e9` commands | [e9-cli](../e9-cli/SKILL.md) |
| API-key creation and scope rules | [e9-api-key](../e9-api-key/SKILL.md) |
| Direct HTTP task and flow execution | [e9-tasks-api](../e9-tasks-api/SKILL.md) |
| EQL query syntax and SQL table analysis (`analyze`) | [e9-eql](../e9-eql/SKILL.md) |
| Plugin-installed reports | [e9-reports](../e9-reports/SKILL.md) |
| Legacy report folders (explicit request only; do not code against them) | [e9-reports/legacy-folders.md](../e9-reports/legacy-folders.md) |
| Plugin settings (define + catalog) | [create-engine9-plugin](../create-engine9-plugin/SKILL.md#settings) |
