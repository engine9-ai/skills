# Endpoints reference

All routes are on the **API origin root**. Every request requires an **`e9key_` API key** and `X-ENGINE9-ACCOUNT-ID`. See [authentication.md](./authentication.md) for keys and scopes.

Unless noted, responses are JSON. Successful reads return **200**; schedule returns **200** with the result object. `POST /task_runs/filter` returns `{ ok: true, task_runs: [ … ] }`.

---

## Schedule

Two endpoints, both call `TaskWorker.scheduleTasks`. Listing belongs on `POST /task_runs/filter`.

| Endpoint | Schedules | Required |
|----------|-----------|----------|
| [`POST /flow_runs/`](#post-flow_runs) | **Predefined flow** | **`flow_id`** (published slug) |
| [`POST /tasks/schedule`](#post-tasksschedule) | **On-demand task** | Plugin **`path`** + **`method`** |
| [`POST /tasks/describe`](#post-tasksdescribe) | **Method options** (read) | Plugin **`path`** (`method` optional) |

### `POST /tasks/schedule`

**Scope:** `tasks:schedule`

Schedule an **on-demand task** — one plugin worker method. Requires `path` and `method`. Do not send `flow_id`.

Built-in engine9 Workers (every account; no plugin lookup): `@engine9/plugins/e9workers:<Worker>`. Echo smoke test: `@engine9/plugins/e9workers:EchoWorker` + `echo`.

To run a published workflow instead, use [`POST /flow_runs/`](#post-flow_runs) with `flow_id`.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "@engine9/plugins/e9workers:EchoWorker",
    "method": "echo",
    "options": { "message": "hello from echo", "seconds": 1 },
    "label": "echo smoke"
  }' \
  "$BASE_URL/tasks/schedule"
```

Account plugin example (`path` from MCP `account` / installed plugins):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "@frakture-com/channelbots/RENxtBot:People",
    "method": "listCustomFields",
    "label": "renxt/people listCustomFields"
  }' \
  "$BASE_URL/tasks/schedule"
```

| Field | Required | Description |
|-------|----------|-------------|
| `path` + `method` | **Yes** | On-demand plugin path + worker method. Built-in: `@engine9/plugins/e9workers:EchoWorker` + `echo`. |
| `options` | No | Options object for the worker method |
| `bot_id` | SQL Server accounts only | Frakture bot id to run the task. Skips the plugin lookup, so send the full `path`. See [sql-server.md](./sql-server.md) |
| `label`, `tags`, `tracking_code`, `start_after_timestamp` | No | Schedule metadata. **`tags`** is the Prefect name for Frakture `tracking_code` (one string; first tag only). See [concepts.md — flow-run tags](./concepts.md#flow-run-tags-tracking_code) |
| `remote` | No | Default `true` (remote execution); `false` for local workers |

**Response:** `{ ok: true, action: "schedule", result: { flow_run_id, task_run_ids, … } }`

**422** — missing `path`+`method`, or `flow_id` sent here (use `POST /flow_runs/` for a predefined flow).

### `POST /tasks/describe`

**Scope:** `tasks:read`

Return **active method option metadata** for a plugin `path` (same naming as [`POST /tasks/schedule`](#post-tasksschedule)). `method` is optional — omit it to get every method on that plugin or submodule.

Resolution: marketplace / `mcp: true` option defs first; built-in `@engine9/plugins/e9workers:<Worker>` from live worker metadata; otherwise Frakture `POST /tasks/describe`. Does **not** enqueue a task.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "@frakture-com/channelbots/ActionKitBot:People"
  }' \
  "$BASE_URL/tasks/describe"
```

| Field | Required | Description |
|---|---|---|
| `path` | **Yes** | Plugin path (Engine9 colon path). Frakture remote jobs also accept dotted `bot.path`. |
| `method` | No | If set, clients typically pick this method from the returned plugin bag |
| `remote` | No | Default `true` (call Frakture when marketplace defs are missing) |

**Response:** `{ ok: true, action: "describe", result: { path, bot_path, submodules, source } }`

`source` is `marketplace`, `local`, or `merged`. Each method uses `submodules.<Name>.methods.<name>.options` (same shape as MCP `account` plugin metadata).

**422** — missing `path`.

---

## Flows

Published workflows for your account. Use these endpoints to **discover which flows you can run** before calling [`POST /flow_runs/`](#post-flow_runs).

| Endpoint | Use |
|----------|-----|
| `GET /flows` | List every published flow (slug, name, tags, task count) |
| `GET /flows/:id` | Full definition for one flow — task keys, worker paths, default `options` |
| `POST /flows/filter` | Search by name or tags, paginate |

**Scope:** `tasks:read` on all three.

### Discover flows to run

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" "$BASE_URL/flows"
```

Compact summary:

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" "$BASE_URL/flows" \
  | jq '[.[] | {id, name, tags, tasks: (.tasks | length)}]'
```

Each object includes:

| Field | Meaning |
|-------|---------|
| `id` | **Flow slug** — pass this as `flow_id` when scheduling |
| `name` | Display name |
| `flow_id` | Stable UUID (do **not** use for scheduling) |
| `tags` | Optional labels on the **flow definition** (template). Filter with `POST /flows/filter`. **Not** the same as flow-run tags / `tracking_code` — see [concepts.md — flow-run tags](./concepts.md#flow-run-tags-tracking_code) |
| `tasks[]` | Ordered steps with `task_key`, `worker_path`, `worker_method`, default `options` |

An empty array `[]` means no flows are published for this account (on-demand tasks via `POST /tasks/schedule` still work).

Inspect one flow before scheduling — note each step's `task_key` and which `options` the workers expect (often `start` / `end` date windows):

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" "$BASE_URL/flows/nightly-sync" \
  | jq '{id, name, tasks: [.tasks[] | {task_key, name, options}]}'
```

**404** — no flow with that slug for your account.

### Remote dataflow (`?remote=true`)

`GET /flows/:id?remote=true` loads one Frakture dataflow as an engine9 flow definition (`GET /flows/:id` on the data layer). `:id` is the dataflow id. Child dataflows are parent-merged before the response, so bot and option overrides are already on `tasks`.

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" "$BASE_URL/flows/<dataflow_id>?remote=true" \
  | jq '{id, name, labels, tasks: [.tasks[] | {task_key, path, method, options}]}'
```

| Field | Meaning |
|-------|---------|
| `id` | Dataflow id |
| `name` | Dataflow label |
| `labels` | Account, parent, description, cron `schedule`, disabled, sharable, email spawn |
| `tasks[]` | Jobs as steps: `task_key`, `name`, `path`, `method`, `assignee.bot_id`, `options` |

MCP `task` `action: "getFlow"` reads a local JSON5 file or built-in slug. Pass `remote: true` to load this Frakture definition.

**404** — dataflow missing or outside the caller's account.

### Enable or disable a remote dataflow

`PUT /flows/:id?remote=true` writes the fields you send. To enable or disable the dataflow, send only `labels.disabled`. That becomes `dataflow.disabled` on Frakture `PUT /flows/:id` (the same route as `PATCH /flows/:id`). Jobs, name, and cron stay as they are.

```bash
curl $CURL_TLS -sS -X PUT \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "remote": true, "labels": { "disabled": true } }' \
  "$BASE_URL/flows/<dataflow_id>"
```

`disabled: false` enables it again. Add `"dry_run": true` to get the would-be diff without writing. The response is the saved flow; `labels.disabled` is the string `"true"` or `"false"`.

MCP `task` `action: "setDisabled"` is that write: `flow_id` plus `disabled`, admin role. The Frakture cron scheduler skips a dataflow with `disabled: true`. A run already in progress keeps going. Console Run, triggers, spawn, listeners, and email starts ignore the flag.

### Set a remote dataflow cron

The same `PUT` accepts `schedule.cron` alone. That becomes `dataflow.schedule`, clears `next_run`, and sets `status` to `scheduled` when the cron is non-empty. Jobs, name, and `disabled` stay as they are. An empty `cron` clears the schedule.

```bash
curl $CURL_TLS -sS -X PUT \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "remote": true, "schedule": { "cron": "0 6 * * *" } }' \
  "$BASE_URL/flows/<dataflow_id>"
```

The response includes `schedule.cron` when a cron is stored. MCP `task` `action: "setSchedule"` is that write: `flow_id` plus `cron` (the string from `getFlow` `schedule.cron`). Empty `cron` clears it. Admin role. `dry_run: true` returns the diff and does not write.

### Create a remote dataflow from a flow file

There is no engine9 REST route for this. Use MCP `task` `action: "publishFlow"`, which finds the dataflow by the flow file's location (`labels.source`) and then creates or updates it with Frakture `POST /flows` or `PUT /flows/:id`. See [deploy-flow.md](./deploy-flow.md#publish-a-flow-file-to-the-scheduler).

### `POST /flows/filter`

Search and paginate flows.

**Filter by name:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flows": { "name": { "eq_": "Nightly sync" } },
    "limit": 20,
    "offset": 0,
    "sort": "CREATED_DESC"
  }' \
  "$BASE_URL/flows/filter"
```

**Filter by tags** (flow **definition** labels — not flow-run `tracking_code`):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flows": { "tags": { "any_": ["etl"] } },
    "limit": 10
  }' \
  "$BASE_URL/flows/filter"
```

**Pagination:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "offset": 10, "sort": "CREATED_ASC"}' \
  "$BASE_URL/flows/filter"
```

Supported `sort`: `CREATED_DESC` (default), `CREATED_ASC`.

---

## Flow runs

### `POST /flow_runs/`

**Scope:** `tasks:schedule`

Schedule a **predefined** flow via `flow_id`, `flow_path`, or `definition` (exactly one).

- **`flow_id`** — built-in server slug from `GET /flows` (e.g. `identity-rebuild`), **or** (with `remote` default true and no local file) a **Frakture dataflow id**. The remote case posts `dataflow_id` to Frakture `POST /tasks/schedule` → `createJoblist` (console Run; no definition pull).
- **`flow_path` / `definition`** — JSON5 file or inline flow object expanded to tasks.

To invoke a single plugin method instead, use [`POST /tasks/schedule`](#post-tasksschedule) with `path` + `method` (no `flow_id`). Echo smoke test is on-demand (`@engine9/plugins/e9workers:EchoWorker` + `echo`), not a flow.

**Frakture dataflow by id (console Run):**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"flow_id": "<dataflow_id>", "pause_first": false}' \
  "$BASE_URL/flow_runs/"
```

**Minimal body:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"flow_id": "nightly-sync"}' \
  "$BASE_URL/flow_runs/"
```

**With label and remote flag:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_id": "nightly-sync",
    "name": "nightly-sync-check",
    "remote": true
  }' \
  "$BASE_URL/flow_runs/"
```

**With options (e.g. `start` / `end` date window):**

Many flows accept a time window on each worker. After `GET /flows/:id` confirms the option names, merge them at schedule time:

**Shared window on every step** — top-level `options` merges into each task's options (flow defaults still apply; your values win on conflict):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_id": "nightly-sync",
    "name": "nightly-sync-jan",
    "options": {
      "start": "2024-01-01",
      "end": "2024-02-01"
    }
  }' \
  "$BASE_URL/flow_runs/"
```

**Per-step overrides** — `tasks` entries with only `task_key` + `options` merge onto that step (from `GET /flows/:id`). Combine with top-level `options` when some steps need different values:

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_id": "nightly-sync",
    "options": { "start": "2024-01-01", "end": "2024-02-01" },
    "tasks": [
      { "task_key": "extract", "options": { "end": "2024-01-15" } }
    ]
  }' \
  "$BASE_URL/flow_runs/"
```

**Replace the whole task list** — pass full `path` + `method` (+ `options`) per entry when you are not using the published step list. Rare for API consumers; prefer `flow_id` + option overrides above.

**After schedule (alternative)** — `PATCH /task_runs/:id` merges `options` onto a **pending or paused** task run before it executes. Use when you already have a run id and the task has not started. Prefer scheduling with `options` when you know the window up front.

| Field | Required | Description |
|-------|----------|-------------|
| `flow_id` | One of three | Built-in slug, or Frakture dataflow id when remote and no local file |
| `flow_path` / `definition` | One of three | JSON5 path or inline flow (mutually exclusive with `flow_id`) |
| `name` / `label` | No | Display label for the run |
| `pause_first` | No | Pause first task after enqueue (default `true`). For remote dataflow ids, passed through as Frakture `pause_first_job` |
| `options` | No | Merged into **every** task's `options` (e.g. shared `start` / `end`); not used for id-only dataflow schedule |
| `tasks` | No | Per-step overrides `{ task_key, options }` or a full replacement task list `{ path, method, options }` |
| `tags`, `tracking_code`, `start_after_timestamp` | No | Schedule metadata (defer entire run — not the same as worker `start`/`end` options). **`tags`** maps to Frakture `tracking_code` (one tag). Not flow-definition tags |
| `remote` | No | Default `true` |

**Response:** schedule result (`flow_run_id`, `task_run_ids`, …; remote dataflow may include `dataflow_id`).

**422** — missing locator or more than one of `flow_id` / `flow_path` / `definition`.

See also: [`POST /tasks/schedule`](#post-tasksschedule) for a specific plugin method.

---

### `GET /flow_runs/:id`

**Scope:** `tasks:read` — lists the run (default `remote=true`; pass `?remote=false` for local).

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/flow_runs/$FLOW_RUN_ID"
```

Prefer `POST /task_runs/filter` with `{ "flow_run_id": "…" }` to list that run's tasks.

---

### `POST /flow_runs/filter`

**Scope:** `tasks:read`

**Default `remote: true`** — lists remote flow runs via `TaskWorker.listRemoteFlowRuns` (same as MCP `task` `action: "list"`). Pass `"remote": false` (or `?remote=false`) for local SQL/file runs. Nested `task_runs` (when `include_task_runs` is true) omit **`checkpoints`** — use [`GET /task_runs/:id`](#get-task_runsid).

**List recent remote runs for this account** (after creating a key; no `flow_run_id` required):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"limit":20}' \
  "$BASE_URL/flow_runs/filter"
```

One-liner:

```bash
curl -sS -H "Authorization: Bearer $ENGINE9_API_KEY" -H "X-ENGINE9-ACCOUNT-ID: <account_id>" -H "Content-Type: application/json" -d '{"limit":20}' https://data.engine9.ai/flow_runs/filter
```

Local listing:

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"limit":20,"remote":false}' \
  "$BASE_URL/flow_runs/filter"
```

`POST /task_runs/filter` lists task runs (optionally scoped to a `flow_run_id`). `POST /flow_runs/filter` lists flow runs for the account.

**Recent runs for a flow:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_runs": { "flow_id": { "eq_": "nightly-sync" } },
    "sort": "CREATED_DESC",
    "limit": 20,
    "offset": 0
  }' \
  "$BASE_URL/flow_runs/filter"
```

**Filter by state:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_runs": {
      "state": { "type": { "any_": ["COMPLETED", "FAILED"] } }
    },
    "limit": 50
  }' \
  "$BASE_URL/flow_runs/filter"
```

`flow_id.eq_` matches slug **or** flow UUID on local listings (`"remote": false`).

**Recent runs of one remote dataflow** (default `remote: true`):

On the remote-legacy listing, `flow_id` is the **Frakture dataflow id** — the same id as `GET /flows/<dataflow_id>?remote=true` and the `dataflow_id` on every listed flow run. The server forwards it to Frakture as `dataflow_id`. Slugs and flow UUIDs do not match remote runs.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_id": "<dataflow_id>",
    "limit": 25
  }' \
  "$BASE_URL/flow_runs/filter"
```

Aliases: `"dataflow_id": "<dataflow_id>"`, `"flow_runs": { "flow_id": { "eq_": "<dataflow_id>" } }`, or `"flow_runs": { "dataflow_id": { "eq_": "<dataflow_id>" } }`. Works the same on `POST /flow_runs/count` and `POST /flow_runs/metrics`.

Rule: Check `dataflow_id` on returned runs when exact results matter. A Frakture deployment that predates the `dataflow_id` filter ignores it and returns runs of every dataflow.

**Filter by parent account:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "parent_account_id": "<parent_account_id>",
    "status": ["FAILED"],
    "limit": 50
  }' \
  "$BASE_URL/flow_runs/filter"
```

Use `"parent_account_id": "none"` for accounts with no parent. Prefect-shaped alias: `"flow_runs": { "parent_account_id": { "eq_": "<parent_account_id>" } }`.

**Filter by `completed_since`:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "completed_since": true,
    "limit": 50
  }' \
  "$BASE_URL/flow_runs/filter"
```

Prefect-shaped alias: `"flow_runs": { "completed_since": { "eq_": true } }`.

**Filter by flow-run tags (`tracking_code`):**

Prefect `tags` on a **run** are Frakture `tracking_code` (one string). This is not `POST /flows/filter` definition tags. Only the first tag is stored. Task-run listing does **not** filter by tags.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_runs": { "tags": { "any_": ["batch-1"] } },
    "limit": 50
  }' \
  "$BASE_URL/flow_runs/filter"
```

Flat aliases: `{ "tags": "batch-1" }` or `{ "tracking_code": "batch-1" }`.

**Free-text search** (flow name, task name, method, or plugin path):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "search": "EchoWorker",
    "limit": 50
  }' \
  "$BASE_URL/flow_runs/filter"
```

Aliases: `"q": "…"`, or `"flow_runs": { "search": { "like_": "…" } }`. Case-insensitive substring; special regex characters are treated literally.

Each flow run in the response includes `account_id`, **`parent_account_id`**, **`parent_ids`**, **`dataflow_id`** (remote listings), `completed_since`, `last_completed`, `dataflow_last_completed`, **`tags`**, and `tracking_code`.

- `parent_account_id` is the first id in the owning account's `parent_ids` (`null` if the account has no parent).
- `parent_ids` is the full array from the account document (an account can have more than one parent).
- The `parent_account_id` **filter** matches accounts that contain that id anywhere in `parent_ids` (or `'none'` for accounts with no parent). It is the same field name as the response, but the filter is "has this parent" rather than "this is the first parent".

Computation: `completed_since` is `true` when `dataflow_last_completed` exists and `last_completed` is missing or **≤** `dataflow_last_completed` (equal counts as true). See [concepts.md](./concepts.md#completed-since).

---

### `POST /flow_runs/count`

**Scope:** `tasks:read`

Total matching flow runs. Same filters as [`POST /flow_runs/filter`](#post-flow_runsfilter); ignores `limit`, `cursor`, `offset`, and `include_task_runs`. Default `remote: true`.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "parent_account_id": "<parent_account_id>",
    "status": ["FAILED"]
  }' \
  "$BASE_URL/flow_runs/count"
```

**Response:** `{ "ok": true, "count": N }`

---

### `POST /flow_runs/metrics`

**Scope:** `tasks:read`

FAILED / RUNNING / COMPLETED status-pill counts. Same filters as filter. Omit `status` so pills ignore the current state filter. Extra types (e.g. `PAUSED`) appear only when matching runs have that status.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "parent_account_id": "<parent_account_id>",
    "search": "EchoWorker"
  }' \
  "$BASE_URL/flow_runs/metrics"
```

**Response:**

```json
{
  "ok": true,
  "count": 7,
  "total": 7,
  "FAILED": 2,
  "RUNNING": 1,
  "COMPLETED": 4
}
```

`total` equals `count`. See [concepts.md — Count and metrics](./concepts.md#count-and-metrics). MCP: `task` `action: "metrics"` (pills) or `"count"` (total).

---

### `POST /flow_runs/archive`

**Scope:** `tasks:schedule`

**Auth (same as listing):** `user_id` is **not** required. Callers that can `POST /flow_runs/filter` can archive with the same credentials.

Bulk-archive flow runs in **one request**. Pass every id you want archived — do not POST once per run.

Ids are sent as `flow_run_ids` (or the Prefect-style `flow_runs.id.any_` filter shape).

**Single account:** the account header (`X-ENGINE9-ACCOUNT-ID`) is forwarded to the remote hop as `X-Account-Id`. Frakture then only matches job lists owned by that account.

**Multiple accounts** (parent / all, including 100+ children): send `parent_account_id` or `account_ids` in the body — the same flags as `POST /flow_runs/filter`. The remote hop **omits** `X-Account-Id`. Frakture `JobList.archive` looks up global `_ids` and archives every matching list in that one POST. Do **not** POST once per child. Do not add a generic batch-request wrapper. MCP agents: [e9-mcp — Bulk archive](../e9-mcp/SKILL.md#bulk-archive--retry-of-flow-runs).

The worker chunks at **500** ids (Frakture find/archive limit) and still counts as one Task API call.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_run_ids": ["6a82fed56813e4e2a0a0144e"]
  }' \
  "$BASE_URL/flow_runs/archive"
```

Parent / all (one POST for every child’s run):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "parent_account_id": "<parent_account_id>",
    "flow_run_ids": ["<flow_run_id>", "<flow_run_id>"]
  }' \
  "$BASE_URL/flow_runs/archive"
```

**Response** (`flow_run_ids` echoes the requested ids; `result` is the remote outcome):

```json
{
  "ok": true,
  "action": "archive",
  "flow_run_ids": ["6a82fed56813e4e2a0a0144e"],
  "result": { "ok": true }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `flow_run_ids` | One of | Array of flow run ids (preferred) |
| `flow_runs.id.any_` / `eq_` | One of | Prefect-style filter shape |
| `parent_account_id` | No | Omit remote `X-Account-Id` so ids may span children of this parent |
| `account_ids` | No | Omit remote `X-Account-Id`; ids may span these accounts |

**422** — none of those id fields provided. **503** — archive is not reachable/configured on the server.

---

### `POST /flow_runs/retry`

**Scope:** `tasks:schedule`

**Auth (same as listing):** `user_id` is **not** required.

Bulk-retry flow runs.

For each id, the server retries the failed task run, or the most recent completed one if nothing failed. The `result` field of the response reflects which runs the remote server actually retried.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "flow_run_ids": ["6a82fed56813e4e2a0a0144e"]
  }' \
  "$BASE_URL/flow_runs/retry"
```

**Response:**

```json
{
  "ok": true,
  "action": "retry",
  "flow_run_ids": ["6a82fed56813e4e2a0a0144e"],
  "result": { "ok": true }
}
```

Body fields match `POST /flow_runs/archive` (same `parent_account_id` / `account_ids` rule for cross-account ids).

**422** — none of those id fields provided. **503** — retry is not reachable/configured on the server.

---

### `POST /flow_runs/:id/set_state`

Update flow run state (advanced — orchestration integrations).

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "state": {
      "type": "RUNNING",
      "id": "0196f1d2-0000-7000-8000-000000000001",
      "name": "Running"
    }
  }' \
  "$BASE_URL/flow_runs/$FLOW_RUN_ID/set_state"
```

**422** — missing `state.type`.

---

## Task runs

Task runs are created by scheduling — an on-demand task (`POST /tasks/schedule` with `path` + `method`) or a predefined flow (`POST /flow_runs/` with `flow_id`). There is no standalone task-run create endpoint.

### `GET /task_runs/:id`

**Scope:** `tasks:read` — default `remote=true`. Remote responses include `resolved_options`, `output`, **`checkpoints`** (worker `modify_history` as `[{ modified, options }]`; omitted from listings), Frakture display fields (`bot`, `submodule`, `method`, `bot_location_id`, `errors`, `records`, `expected_start_time`, `updated`), **`log_link`** on every task run, and **`log_url`** when the job server can sign one (single-run reads only).

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/task_runs/$TASK_RUN_ID"
```

**Key fields:**

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/task_runs/$TASK_RUN_ID" | jq '{
    id: .task_run.id,
    state_type: .task_run.state_type,
    task_key: .task_run.task_key,
    flow_run_id: .task_run.flow_run_id,
    options: .task_run.options,
    resolved_options: .task_run.resolved_options,
    checkpoints: .task_run.checkpoints,
    output: .task_run.output,
    records: .task_run.records,
    log_link: .task_run.log_link
  }'
```

Every `task_run` includes **`log_link`**: `/task_runs/{id}/log` — append to your Task API base URL and call with `tasks:read` auth. Prefer this over **`log_url`** (signed job-server URL, optional on single-run reads).

**404** — unknown task run id.

---

### `GET /task_runs/:id/log`

**Scope:** `tasks:read`

Returns the job-server log text for a remote task run.

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/task_runs/$TASK_RUN_ID/log"
```

**200:**

```json
{
  "ok": true,
  "task_run_id": "…",
  "log_link": "/task_runs/…/log",
  "log": "<text>",
  "truncated": false
}
```

When the log cannot be fetched inline, `log` may be empty and **`log_url`** (signed, short-lived job-server URL) may still be returned. Prefer **`log_link`** for integrations. **404** — no log available.

---

### `GET /task_runs/:id/output`

**Scope:** `tasks:read`

Returns `{ "ok": true, "task_run_id": "…", "output": { … } }` for remote runs (same `output` as `GET /task_runs/:id`).

---

### `POST /task_runs/filter`

Prefect **Read Task Runs**. Primary way to list or poll task runs. Returns `{ ok: true, task_runs: [ … ] }`. When a **single** `flow_run_id` is supplied, also includes `flow_run` (extension so one call can poll the parent run). Listings omit **`checkpoints`** (can exceed 1MB) — use [`GET /task_runs/:id`](#get-task_runsid) for that field.

**Default `remote: true`** — lists remote task runs via `TaskWorker.listRemoteTaskRuns`. Pass `"remote": false` (or `?remote=false`) for local SQL task runs.

Each `task_run` / `flow_run` includes `account_id`, `parent_account_id`, and `parent_ids`.

**All task runs for a flow run:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d "{\"flow_run_id\": \"$FLOW_RUN_ID\"}" \
  "$BASE_URL/task_runs/filter"
```

Prefect-shaped equivalent:

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d "{
    \"task_runs\": { \"flow_run_id\": { \"eq_\": \"$FLOW_RUN_ID\" } },
    \"sort\": \"ID_DESC\"
  }" \
  "$BASE_URL/task_runs/filter"
```

**Filter by ids or state:**

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "task_runs": {
      "id": { "any_": ["task-run-id-1"] },
      "state": { "type": { "any_": ["FAILED"] } }
    },
    "limit": 50
  }' \
  "$BASE_URL/task_runs/filter"
```

**Paginate** (no flow-run scope — recent task runs for the account):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "offset": 0}' \
  "$BASE_URL/task_runs/filter"
```

| Field | Description |
|-------|-------------|
| `flow_run_id` / `task_runs.flow_run_id.eq_` / `flow_runs.id.eq_` | Scope to one flow run (also sets `flow_run` on the response) |
| `task_run_ids` / `task_run_id` / `task_runs.id.any_` | Restrict to those task run ids |
| `status` / `task_runs.state.type.any_` | Prefect state types only (`FAILED`, `RUNNING`, `COMPLETED`, `PAUSED`, …). Legacy Mongo tokens (`complete`, `error`, `in_progress`) return **422** |
| `account_ids` / `parent_account_id` | Same multi-account filters as flow-run listing |
| `limit` | Default **500** when scoped to a flow/task run id, otherwise **20** (max 500) |
| `offset` | Default 0 |
| `sort` | `ID_DESC` (default) or `ID_ASC` |
| `remote` | Default `true` (remote-legacy). Pass `false` for local SQL task runs |

Does **not** 404 when ids are missing — unmatched filters return `task_runs: []` (`flow_run: null` if a single unknown `flow_run_id` was sent).

Each remote `task_run` includes Frakture display fields used by the flow-run UI: `bot.path`, `submodule`, `method`, `bot_location_id`, `errors` (`{ level, message, ts }[]`), `records`, `expected_start_time`, `updated`, plus `options` / `output`. Every remote `task_run` also includes **`log_link`** (`/task_runs/{id}/log`). **`log_url`** (signed job-server URL) appears on single-run reads when the job server can sign one — not on bulk filter listing.

---

### `POST /task_runs/:id/retry`

**Scope:** `tasks:schedule`

Retry a **specific** remote task run (unlike `POST /flow_runs/retry`, which retries the failed task or the most recent completed one).

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "force": false }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/retry"
```

Queue behind another task in the same flow:

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "start_after": "previous" }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/retry"
```

Or pass an explicit sibling: `{ "start_after_task_run_id": "<previous task_run_id>" }`.

**200:** `{ "ok": true, "action": "retry", "task_run_id": "…", "flow_run_id": "…" }`

| Field | Description |
|-------|-------------|
| `force` | Re-run even if `COMPLETED`. Required to retry a `RUNNING` run |
| `start_after` | `"previous"` — wait for the preceding task in the flow |
| `start_after_task_run_id` | Wait for that sibling task run |

**422** — task run is `RUNNING` and `force` is not set.

---

### `POST /task_runs/:id/pause`

**Scope:** `tasks:schedule`

Pause a pending/scheduled remote task run (`Job.pause`).

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/task_runs/$TASK_RUN_ID/pause"
```

---

### `POST /task_runs/:id/resume`

**Scope:** `tasks:schedule`

Resume a paused remote task run (same as retry without `force`).

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  "$BASE_URL/task_runs/$TASK_RUN_ID/resume"
```

---

### `POST /task_runs/:id/stop`

**Scope:** `tasks:schedule`

Kill a remote task run.

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "reason": "user_request" }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/stop"
```

---

### `POST /task_runs/:id/set_state`

On **remote** runs, `state.type` maps to the first-class actions above:

| `state.type` | Action |
|--------------|--------|
| `PAUSED` | pause |
| `SCHEDULED` / `PENDING` | resume |
| `CANCELLED` | stop |

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "state": { "type": "PAUSED" } }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/set_state"
```

**422** — missing `state.type`, or an unsupported type for remote runs. Pass `remote: false` for local file/SQL state updates.

---

### `POST /task_runs/:id/reset_checkpoints`

**Scope:** `tasks:schedule`

Truncate worker checkpoints on a remote task run (GraphQL `job_reset_checkpoint` / Console **RESET ALL**). A task can have **multiple** checkpoints, ordered oldest → newest. Reset only walks **back from the most recent**: it keeps `checkpoints[0 .. start_index)` and drops the rest. You cannot yank a checkpoint out of the middle. **Retry does not clear checkpoints** — reset first when the next run should not resume from `table_progress`.

Not status-gated. `allowed_actions` includes `reset_checkpoints` when the job has at least one checkpoint.

```bash
# Clear all (default) — same as Console RESET ALL
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "start_index": 0 }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/reset_checkpoints"
```

Walk back the most recent snapshot, keeping the first two (drop later `table_progress` updates):

```bash
curl $CURL_TLS -sS -X POST \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{ "start_index": 2 }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID/reset_checkpoints"
```

**200:**

```json
{
  "ok": true,
  "action": "reset_checkpoints",
  "task_run_id": "…",
  "flow_run_id": "…",
  "start_index": 0,
  "checkpoints": [],
  "task_run": { "checkpoints": [], "allowed_actions": ["pause", "retry"] }
}
```

| Field | Description |
|-------|-------------|
| `start_index` | Omitted / `0` clears all. `N` keeps the first N entries (oldest) and drops later ones. Cannot remove a checkpoint from the middle |

MCP `task`:

```json
{
  "action": "resetCheckpoints",
  "account_id": "<account_id>",
  "task_run_id": "<task_run_id>",
  "start_index": 2
}
```

Alias `reset_checkpoints` is accepted. Omit `start_index` (or pass `0`) to RESET ALL.

**422** — `start_index` is not a non-negative integer. **503** — checkpoint reset is not configured.

---

### `PATCH /task_runs/:id`

**Scope:** `tasks:schedule`

Merge `options` onto a **pending or paused** remote task run before it executes. This does **not** append a checkpoint — only the running worker can write checkpoints.

```bash
curl $CURL_TLS -sS -X PATCH \
  -H "$AUTH" -H "$ACCOUNT" \
  -H "Content-Type: application/json" \
  -d '{
    "options": {
      "model": "@engine9/plugins/models/first_touch",
      "limit": 100
    }
  }' \
  "$BASE_URL/task_runs/$TASK_RUN_ID"
```

**200:** `{ "ok": true, "task_run_id": "…", "options": { …merged… } }`

**409** — task run is already `RUNNING` or terminal. **422** — body missing `options` object.

---

## Diagnostics

### `GET /flows_dir`

Returns account context for the current request (useful when `GET /flows` is unexpectedly empty). Exact response shape may vary by deployment; confirm with your administrator.

```bash
curl $CURL_TLS -sS -H "$AUTH" -H "$ACCOUNT" "$BASE_URL/flows_dir"
```

---


## Typical integration sequence

```bash
# 1. On-demand Echo (path + method — no flow_id)
curl -X POST ... -d '{"path":"@engine9/plugins/e9workers:EchoWorker","method":"echo","options":{"message":"hello from echo","seconds":1}}' \
  "$BASE_URL/tasks/schedule"

# 2. Optional: predefined flow (flow_id required)
curl -X POST ... -d '{"flow_id":"nightly-sync","options":{"start":"2024-01-01","end":"2024-02-01"}}' "$BASE_URL/flow_runs/"

# 3. Poll (lists tasks for the run; includes flow_run)
curl -X POST ... -d '{"flow_run_id":"'"$FLOW_RUN_ID"'"}' \
  "$BASE_URL/task_runs/filter"

# 4. Optional: list history and status pills
curl -X POST ... -d '{"flow_runs":{"flow_id":{"eq_":"nightly-sync"}},"limit":10}' \
  "$BASE_URL/flow_runs/filter"
curl -X POST ... -d '{"search":"EchoWorker"}' "$BASE_URL/flow_runs/metrics"
curl -X POST ... -d '{"status":["FAILED"]}' "$BASE_URL/flow_runs/count"

# 5. Optional: retry a specific task, or the flow's failed task
curl -X POST ... -d '{"force":false}' "$BASE_URL/task_runs/$TASK_RUN_ID/retry"
curl -X POST ... -d '{"flow_run_ids":["'"$FLOW_RUN_ID"'"]}' \
  "$BASE_URL/flow_runs/retry"

# 6. Optional: pause / resume / edit options of a pending task
curl -X POST ... "$BASE_URL/task_runs/$TASK_RUN_ID/pause"
curl -X PATCH ... -d '{"options":{"limit":100}}' "$BASE_URL/task_runs/$TASK_RUN_ID"

# 7. Optional: single-task details (checkpoints), log, and output
curl ... "$BASE_URL/task_runs/$TASK_RUN_ID"
curl ... "$BASE_URL/task_runs/$TASK_RUN_ID/log"
curl ... "$BASE_URL/task_runs/$TASK_RUN_ID/output"

# 8. Optional: archive finished runs
curl -X POST ... -d '{"flow_run_ids":["'"$FLOW_RUN_ID"'"]}' \
  "$BASE_URL/flow_runs/archive"
```

Full narrative: [echo-walkthrough.md](./echo-walkthrough.md).

Errors: [errors.md](./errors.md).
