# Flow authoring and TaskWorker internals

Use this when **authoring or editing flow definitions** (`.json5` files), **starting or debugging flow runs** via `TaskWorker`, `SQLTaskManager`, or MCP `task`, or **adding SQL/worker/ETL steps** with persisted task-run state.

For REST API usage (listing flows, creating runs, polling state), see [e9-tasks-api](../e9-tasks-api/SKILL.md) and [concepts.md](../e9-tasks-api/concepts.md). For operator deployment setup, see `engine9/server/api/task/docs/admin/`.

A **Flow** is a Prefect-style workflow definition: one JSON5 file per flow, containing metadata and an ordered list of **tasks**. Each task names a server **worker** (`worker_path`) and **method** (`worker_method`) plus an `options` object passed to that method. Tasks are a subset of a flow — flows are the orchestration unit, tasks are the executable unit. **TaskWorker** (`manager/TaskWorker.js`) stores definitions and run metadata, **executes tasks locally** via `runFlow()` / `executeTaskRun()`, creates pending task runs for SQLTaskManager, and **schedules** work via `scheduleTasks` (local `createFlowRun` or remote-legacy job-list). **SQLTaskManager** polls SQL-backed `task_run` rows and executes pending tasks through **Manager** (forked WorkerRunner processes).

This document is based on `manager/TaskWorker.js`, `manager/SQLTaskManager.js`, and the examples in `engine9/server/test/task/*.json5`. The Prefect-compatible REST routes for these flows are mounted on the **main API** (`api/index.js` via `api/mcp/mount.js`) so they share the same Firebase OAuth pipeline as `/mcp` — see [e9-tasks-api README](../e9-tasks-api/README.md) (API consumers) and `engine9/server/api/task/docs/admin/README.md` (operators).

Flow definition files can live **anywhere** — pass the path to `createFlowRun({ flow: '/any/path/to/flow.json5', ... })` or `loadFlowFromFile`. `listFlows` / `getFlowById` scan the account flows directory (`flowsDir`, `{ENGINE9_ACCOUNT_DIR}/{account_id}/flows`, or `TASK_API_FLOWS_DIR`) **plus** built-in server flows (`server/flows/*.json5`, `server/rebuild/*.flow.json5`). Relative `flow` / `flow_path` values resolve from the **server package root** first (not process cwd). See [e9-tasks-api/deploy-flow.md](../e9-tasks-api/deploy-flow.md).

Flow run JSON is written under `TASK_API_RUNS_DIR` (default: OS temp `task-api-runs`). Task runs are stored in the account database `task_run` table (`originator='sql'` by default). Task-run output/error artifacts are written under `ENGINE9_TASK_RUN_LOG_DIR` (defaults to `${ENGINE9_LOG_DIR}/tasks`, which itself defaults to `/var/log/engine9/tasks`) — **not** under `ENGINE9_ACCOUNT_DIR`, so logs stay out of git-managed account directories.

## Naming (Prefect-style)

Prefect uses **snake_case** for variables, parameters, and task names in Python (PEP 8), and Prefect **Variables** names are restricted to lowercase letters, digits, and underscores. engine9 flow JSON follows the same style: `task_key`, `worker_path`, `worker_method`, `flow_run_id`, etc. Use snake_case in flow files and in `options` keys unless a specific worker method documents otherwise.

**Every task needs a unique `task_key` and a unique `name`.** Do not reuse the worker method (`echo`, `query`, …) as `name` on more than one step. Remote-legacy merge indexes siblings by `task_key`, `context_id`, and `label`/`name` — duplicate names collide (last write wins) and `{{tasks.<name>.output.*}}` can resolve to the wrong step.

## Flow file format (JSON5)

One flow per file. Minimal shape (see `engine9/server/test/task/example.json5`):

```json5
{
  id: 'my-flow',           // slug; also used to derive stable flow_id UUID
  name: 'Human-readable name',
  tags: ['repair', 'person'],
  labels: { env: 'prod' },
  tasks: [
    { task_key: 'step-one', name: 'First step' },
    { task_key: 'step-two', name: 'Second step' },
  ],
}
```

Executable tasks must include worker routing (see `engine9/server/test/task/echo-flow.json5`):

```json5
{
  task_key: 'echo-step',
  name: 'Echo step',
  worker_path: 'workers/EchoWorker',
  worker_method: 'echo',
  options: { message: 'hello', seconds: 1 },
}
```

| Field | Purpose |
|-------|---------|
| `id` | Flow slug (filename stem if omitted). Stable `flow_id` UUID is derived via `uuidv5(id, FLOW_ID_NAMESPACE)`. |
| `name` | Flow display name (top-level) |
| `tags`, `labels` | Optional metadata |
| `schedule` | Optional scheduling overrides for `TaskWorker.scheduleTasks` / MCP `task`: `{ label, tracking_code, start_after_timestamp }` |
| `parameter_schema` | Optional. Declares the flow's run parameters, with defaults. See [Flow parameters](#flow-parameters-replaces-configstep). |
| `parameters` | Optional. Values that override `parameter_schema` defaults for this flow. |
| `tasks[]` | Ordered steps |
| `task_key` | Unique key per task (required in practice). Address for `{{tasks.<task_key>.output.*}}`. Auto-generated from id/name/worker if omitted. |
| `name` (per task) | Unique display name per task. **Must differ from every other task in the flow.** Do not set this to the worker method when two steps share a method. |
| `worker_path` / `path` | Package or worker path (e.g. `workers/EchoWorker`, `@engine9/plugins/e9workers:ExportWorker`, `@frakture-com/workerbots/SFTPBot`) |
| `worker_method` / `method` | Worker method name (e.g. `echo`, `export`, `put`) |
| `plugin_id` | Required on each plugin step of a flow for one account. The installed plugin row id on that account. |
| `assignee.bot_id` | Required on each plugin step of a flow for one account. That row's `remote_plugin_id` (the Frakture bot id). |
| `options` | Passed to the worker method (must match that method's metadata). May include Handlebars templates resolved at **task start** (not schedule time). |

### Plugin identifiers for one account

A flow written for a specific account must name the plugin instance on that account. The package path is the code. `plugin_id` and `remote_plugin_id` identify which installed plugin runs it.

Load the account's installed plugins first (MCP `account` with `command: "plugins"`). On each plugin step set:

- `plugin_id` — the plugin row `id`
- `assignee.bot_id` — that row's `remote_plugin_id`

```json5
{
  task_key: 'putPeople',
  name: 'Upload people CSV',
  path: '@frakture-com/workerbots/SFTPBot',
  method: 'put',
  plugin_id: '<plugin id on this account>',
  assignee: { type: 'bot', bot_id: '<remote_plugin_id>' },
  options: {
    directory: 'uploads/people',
    file: "people {{date 'now' 'M-D-YY'}}.csv",
  },
}
```

When an account has more than one plugin with the same path, the identifiers select the instance. If the account's plugins cannot be loaded, stop. Do not write the flow with paths alone. On a SQL Server account they never can be: get each `assignee.bot_id` from an existing dataflow instead ([Accounts on SQL Server](../e9-tasks-api/sql-server.md#find-the-bot-id)).

A shared flow that is not bound to one account (built-in server flows such as `identity-rebuild`) names the package path. Those plugin ids differ per account. `scheduleRemoteTasks` fills `assignee.bot_id` from that account's `plugin` table at schedule time.

### Passing values between tasks

Task management merges option templates when a task run starts (same idea as remote-legacy job merge / Prefect parameter resolution). Prefer `task_key` addresses:

```json5
{
  task_key: 'createIdentityRebuildPlan',
  name: 'Create identity rebuild plan',
  path: '@engine9/plugins/e9workers:RebuildWorker',
  method: 'createIdentityRebuildPlan',
  options: {},
},
{
  task_key: 'truncatePersonIdWarehouse',
  name: 'Truncate person_id warehouse tables',
  path: '@engine9/plugins/e9workers:RebuildWorker',
  method: 'truncatePersonIdWarehouse',
  options: {
    plan_path: '{{tasks.createIdentityRebuildPlan.output.plan_path}}',
    confirm_plan_hash: '{{tasks.createIdentityRebuildPlan.output.plan_hash}}',
  },
}
```

For remote schedules, keep `task_key` equal to `method` so Frakture merge context keys match the job label/method.
| Template | Meaning |
|----------|---------|
| `{{tasks.<task_key>.output.<field>}}` | Preferred — sibling task output |
| `{{jobs.<context_id>.output.<field>}}` | Remote-legacy alias (same merge context) |
| `{{parameters.<name>}}` | Flow run parameter (see below) |
| `{{account_id}}`, `{{date '…'}}`, etc. | Shared `@engine9/input-tools` Handlebars helpers |

Upstream refs must be `COMPLETED` before the downstream task starts (`SQLTaskManager` / `executeTaskRun` wait or fail). Original templates stay on `task_inputs.options`; merged values are stored as `task_inputs.resolved_options` and passed to the worker.

### Flow parameters (replaces configStep)

Values someone sets per run (an entity, a date window, a batch size) are flow parameters. Do not add a `configStep` task for them. This follows Prefect: the flow declares parameters with defaults, and each flow run supplies values.

```json5
{
  id: 'actblue-donation-count',
  name: 'Count ActBlue donations',
  parameter_schema: {
    properties: {
      entity: { type: 'string', enum: ['c3', 'c4'], default: 'c3', title: 'Entity' },
      start_date: { type: 'string', format: 'date', default: '-7d', description: 'Inclusive' },
      end_date: { type: 'string', format: 'date', default: 'now', description: 'Exclusive' },
    },
    required: ['entity'],
  },
  tasks: [
    {
      task_key: 'countDonations',
      name: 'Count donations in the window',
      worker_path: 'workers/SQLWorker',
      worker_method: 'query',
      options: {
        sql: "select count(*) as n from actblue_{{parameters.entity}}_donations where ts >= '{{date parameters.start_date 'YYYY-MM-DD'}}' and ts < '{{date parameters.end_date 'YYYY-MM-DD'}}'",
      },
    },
  ],
}
```

- `parameter_schema` is a JSON Schema object. The supported keywords are listed below. Any other keyword is rejected when the flow loads, rather than ignored. `account_id` is reserved.
  - At the schema level: `type: 'object'`, `properties`, `required`, `additionalProperties`, `title`, `description`.
  - On each property: `type` (`string`, `number`, `integer`, `boolean`, `array`, `object`), `default`, `enum`, `title`, `description`, `format`, `examples`, `items`.
- Precedence, from low to high: schema `default`, then the flow's `parameters`, then the run's `parameters`. A run supplies values through REST `POST /flow_runs/` `{ parameters }`, MCP `task` `schedule` `parameters`, or `scheduleFlow({ parameters })`.
- `null` and `''` mean "unset" and fall back to the next layer.
- A name the schema does not declare is an error, unless `additionalProperties: true`.
- Strings are converted for `integer`, `number` and `boolean`, so `'250'` becomes `250`.
- The merged values are stored on `flow_run.parameters` when the run is created. Invalid values fail with a 422 that lists every problem.
- Values are stored as given. A relative date such as `-7d` stays `-7d` and resolves where it is used (`{{date parameters.start_date …}}`, or the worker), as before. `format: 'date'` is a hint for forms only.
- Never put secrets in parameters. They are stored on the run and shown in the UI.
- Works for local and remote (Frakture) runs. For a flow file or definition, engine9 resolves the parameters and sends them with the job list. For a remote dataflow id, Frakture resolves them against the dataflow's `parameter_schema` (the parent's, for a child). Frakture keeps them on `job_list.parameters`, and its merge context exposes `{{parameters.*}}` too.
- A spawned job list's `stdin` `start` / `end` fill declared `start` / `end` parameters (configStep did the same). Pass anything else with `spawnDataflow` `parameters`.

#### Converting a configStep

The exporter (`exportRemoteFlows`, `manager/convertConfigStep.js`) does this when it writes flow files. To do it by hand:

1. Move the configStep options into `parameter_schema` properties, each with its value as `default`.
2. Replace `{{jobs.<configStep>.output.<key>}}` with `{{parameters.<key>}}`.
3. Make the implicit pass explicit. Frakture gave the task right after configStep all of configStep's output as default options. On that task, set each parameter it does not already set to `'{{parameters.<key>}}'`.
4. Delete the configStep task. A child's options for it become the child's `parameters`.

Before (the task after configStep used `end` without a template):

```json5
{ task_key: 'job0', method: 'configStep', options: { start: '-7d', end: '' } },
{ task_key: 'job1', method: 'loadTimeline3', options: { start: '{{jobs.job0.output.start}}' } },
```

After:

```json5
parameter_schema: {
  properties: { start: { type: 'string', default: '-7d', format: 'date' }, end: { type: 'string' } },
},
tasks: [
  { task_key: 'job1', method: 'loadTimeline3', options: { start: '{{parameters.start}}', end: '{{parameters.end}}' } },
]
```

Leave the configStep in place when the result would behave differently. That covers:
- a configStep value that is itself a template;
- a template that reads a key configStep does not set (it came from a spawn's stdin);
- a reference to configStep that is not `output.<key>`.

Comments and trailing commas are allowed (JSON5). String values in `options` must be valid JSON5 (no template literals or `+` concatenation); escape inner quotes or use a single line.

## TaskWorker: definitions and runs

`TaskWorker` methods:

- **`listFlows` / `getFlowById`** — read and normalize built-in `.json5` files (`normalizeFlow` fills `task_key`, `flow_id`, timestamps).
- **`getFlowDetails`** — MCP `task` `action: "getFlow"`. The default reads `flow_path` or a built-in slug. `remote: true` loads a Frakture dataflow via `GET /flows/:id`.
- **`loadFlowFromFile` / `loadFlowFromDefinition`** — read a flow file (an `engine9-accounts/` path goes through FileWorker, like an export `definition_path`) or normalize a posted flow object.
- **`publishRemoteFlow`** — MCP `task` `action: "publishFlow"`. Creates or updates the Frakture dataflow whose `labels.source` is the flow's location: `flow_path` on the server, or `definition` + `source` from anywhere. See [deploy-flow.md](../e9-tasks-api/deploy-flow.md#publish-a-flow-file-to-the-scheduler).
- **`createFlowRun`** — create a flow run under `flow_runs/{uuid}/run.json` and **one `task_run` per task** (does not execute them).
- **`runFlow`** — `createFlowRun` then **`executeTaskRun`** for each task in order (blocking). Each task runs in a forked `WorkerRunner` child process, same as Manager. Updates flow and task run state (`RUNNING` → `COMPLETED` / `FAILED`). Set `stop_on_error: false` to continue after a failed task.
- **`executeTaskRun`** — run a single task run in-process and persist state/output artifacts.
- **`createTaskRun` / `getTaskRun` / `updateTaskRun` / `listTaskRunIds`** — persist task runs in SQL; large outputs/errors go to `{ENGINE9_TASK_RUN_LOG_DIR}/{account_id}/flows/{flowId}/{date}/task_runs/{taskRunId}/`.
- **`loadFlowFromFile`** — load a single JSON5 path without listing the flows directory.

### Starting a run (execute immediately)

```javascript
const taskWorker = new TaskWorker({ accountId: '<account_id>' });
const flowRun = await taskWorker.runFlow({
  flow: '/path/to/personId.json5',
  body: { account_id: '<account_id>' },
});
// flowRun.state_type === 'COMPLETED' when all tasks succeed
// flowRun.task_runs[] — each task run with final state and output artifacts
```

### Starting a run (schedule only)

```javascript
const flowRun = await taskWorker.createFlowRun({
  flow: '/path/to/personId.json5',
  body: { account_id: '<account_id>' },
});
// flowRun.task_runs[] — PENDING rows for SQLTaskManager to pick up
```

Requirements:

- **`account_id`** in the body (or on the worker) — required for DB-backed task runs.
- **`flow` file path** (any location), or **`flowId`** if the flow is listed via `getFlowById` / `listFlows`.

`TaskWorker.createFlowRun` and `createTaskRun` deploy `@engine9/schemas/task` uniquely for the account (`SchemaWorker.install` plus schema `deploy`), so `task_run` exists even on an account that installed only the required plugins. `runFlow()` calls `createFlowRun`, which performs this step.

Idempotency: pass `body.idempotency_key` to return an existing run for the same flow.

### Scheduling via TaskWorker / MCP `task`

Two schedule modes (same `scheduleTasks` engine):

- **REST predefined flow:** `POST /flow_runs/` with `flow_id` (published slug).
- **REST on-demand task:** `POST /tasks/schedule` with plugin `path` + `method` (Echo: `@engine9/plugins/e9workers:EchoWorker` + `echo`).
- **MCP `task` / TaskWorker:** `flow_id` or `flow_path` (JSON5 file) for a flow; `path` + `method` for a single job.

Tasks in a flow file come from `flow.tasks`; optional schedule fields come from `flow.schedule` (or top-level overrides). Explicit call parameters override flow defaults. Local tasks use `worker_path` values under `workers/...`; remote/plugin tasks use dotted plugin paths (e.g. `engine9.Engine9Workers.EchoWorker`). Frakture and engine9 plugin tasks mix freely in one flow: both are remote tasks (dotted plugin paths run through the Frakture job list), and a typical flow pulls with a Frakture task, transforms with an engine9 task (`engine9.Engine9Workers.InputWorker` `transform`), and pushes with another Frakture task, handing files over through S3 (small results travel in the task output). What one `scheduleTasks` call cannot mix is server-local `workers/...` tasks (the SQL task manager) with remote plugin tasks. API consumers should not pass a server filesystem `flow_path`.

## SQLTaskManager: execution

`SQLTaskManager` polls `task_run` where `originator='sql'` and `state_type='PENDING'`, maps `task_inputs` to a Manager task:

- `worker_path` / `worker_method` from `task_inputs`
- `options` from `task_inputs.options`

It sets the task to `RUNNING`, pushes `task_start` to Manager, and on completion/failure updates `task_run` state (`COMPLETED` / `FAILED`) and writes `output.json` or timestamped `error.*.json` under the account flows artifact path.

Run SQLTaskManager alongside workers (or as a long-lived process) after `createFlowRun`. See `engine9/server/test/task/sql-task-manager-e2e.test.js`.

## Designing tasks

Each task is the same shape: pick a worker, a method, and an `options` object. Options must match `Worker.prototype.{method}.metadata.options` (see worker source, or MCP `sql` with `command: "describe"` for table schema).

Example (echo):

```json5
{
  task_key: 'echo-step',
  name: 'Echo step',
  worker_path: 'workers/EchoWorker',
  worker_method: 'echo',
  options: { message: 'hello', seconds: 1 },
}
```

Example (SQL — single statement):

```json5
{
  task_key: 'count_rows',
  name: 'Count rows',
  worker_path: 'workers/SQLWorker',
  worker_method: 'query',
  options: { sql: 'select count(*) as n from temp_example' },
}
```

`SQLWorker.query` accepts one `sql` string (and optional `values`). **Do not** pass semicolon-separated batches to `query` — drivers may reject them or run statements in an undefined order. Use `SQLWorker.queries` when a flow step needs multiple statements (e.g. drop then create):

```json5
{
  task_key: 'build_staging_table',
  name: 'Build staging table',
  worker_path: 'workers/SQLWorker',
  worker_method: 'queries',
  options: {
    queries: {
      drop_temp: { sql: 'drop table if exists temp_example' },
      create_temp: { sql: 'create table temp_example as select ...' },
    },
  },
}
```

Each key in `options.queries` is a label; each value is a SQL string or `{ sql, values? }`. Statements run in object key order; the method returns `{ [label]: rows }`. Temp table naming helpers (`getTempTableName`, `dropTempTables`) live on SQLWorker if you need them; otherwise use explicit `temp_*` table names and `drop table if exists` when re-running a flow.

### Task ordering

Tasks in the `tasks` array are created in order when using `createFlowRun({ flow: filePath })`. SQLTaskManager does not enforce dependencies automatically; later tasks should assume earlier tables/artifacts exist, or you should gate runs manually until prior task runs reach `COMPLETED`.

### Task keys and names

Give every task an explicit **`task_key` and `name`, both unique within the flow.**

| Field | Must be unique | Used for |
|-------|----------------|----------|
| `task_key` | Yes | `{{tasks.<task_key>.output.*}}`, remote `context_id` |
| `name` | Yes | Display and remote job `label`. Never reuse the worker method (`echo`, `query`, …) across steps. |

```json5
// ❌ BAD — three EchoWorker steps, same name; remote-legacy indexes tasks.echo last-write-wins
{ task_key: 'xyz', name: 'echo', method: 'echo' },
{ task_key: 'read-xyz', name: 'echo', method: 'echo' },
{ task_key: 'chain', name: 'echo', method: 'echo' },

// ✅ GOOD — unique task_key and unique name
{ task_key: 'xyz', name: 'Seed xyz output', method: 'echo' },
{ task_key: 'read-xyz', name: 'Read tasks.xyz.output', method: 'echo' },
{ task_key: 'chain', name: 'Chain xyz and read-xyz outputs', method: 'echo' },
```

If `task_key` is omitted, TaskWorker generates `{flowId}.{taskName}.{worker}.{method}` (sanitized). Prefer explicit `task_key` values for stable logs, merge templates, and reruns.

## Repair / patch flows (example pattern)

For data repairs (invalid identifiers, bad hashes, etc.):

1. **Discover** — CTAS or `select` into a `temp_*` staging table grouped by keys you need to inspect.
2. **Plan** — optional tasks to export samples or counts (SQL or FileWorker).
3. **Fix** — PersonWorker / SQL updates / re-ingest (add tasks as needed).
4. **Verify** — SQL checks that bad rows are gone.

The blank SHA-256 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` is the hash of an empty string; it often indicates a blank `person_identifier.id_value`.

## Checklist for a new flow

1. Choose `id`, `name`, and tags.
2. When the flow is for one account, load that account's installed plugins. If they cannot be loaded, stop.
3. List tasks in execution order with unique `task_key`, unique `name`, `worker_path`/`path`, `worker_method`/`method`, `options`. For an account-specific flow, set `plugin_id` and `assignee.bot_id` (`remote_plugin_id`) on every plugin step. Reject any two tasks that share a `name` or `task_key`.
4. Save the `.json5` file wherever it fits your repo layout; pass that path to `createFlowRun`.
5. Run `createFlowRun` with `account_id` for the target account.
6. Call `taskWorker.runFlow(...)` to execute inline, or ensure SQLTaskManager is running to execute `PENDING` task runs from `createFlowRun`.
7. Inspect `task_run` state in the DB and artifacts under `${ENGINE9_TASK_RUN_LOG_DIR:-/var/log/engine9/tasks}/{account_id}/flows/{flowId}/{date}/task_runs/{id}/output.json`.

## Related code

- `engine9/server/manager/TaskWorker.js` — definitions, runs, local task execution, task_run persistence, `scheduleTasks`
- `engine9/server/api/task/index.js` — Prefect-compatible REST router (see [endpoints.md](../e9-tasks-api/endpoints.md) and `engine9/server/api/task/docs/admin/`)
- `engine9/server/manager/SQLTaskManager.js` — poll and dispatch
- `engine9/server/test/task/echo-flow.json5` — minimal executable sample
- `engine9/server/test/task/sql-task-manager-e2e.test.js` — end-to-end execution test
- `engine9/server/test/task/flow-task-storage.test.js` — DB + artifact storage
