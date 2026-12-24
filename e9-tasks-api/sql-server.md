# Accounts on SQL Server

Some accounts keep their warehouse on SQL Server. Frakture can reach it. engine9 cannot: it connects to MySQL and SQLite only. Everything that goes wrong on these accounts comes from that one fact, but the error depends on which tool you called, and one of them looks like an outage.

## Is this the problem?

| You see | From | What it means |
|---------|------|---------------|
| `Warehouse sqlserver_… (sqlserver) is not supported by engine9` | `sql`, `eql`, `account` plugins, and on older servers scheduling a flow or `publishFlow` | engine9 tried to read the account's warehouse. It is **not** a rule against running jobs there |
| `bot_id is required to schedule … on …` (`BOT_ID_REQUIRED`, HTTP 422) | `task` `schedule` / `publishFlow`, `POST /tasks/schedule` | The same cause while scheduling. Send the bot id: [Schedule a job](#schedule-a-job) |
| `Cannot connect to the <account_id> database`, `status: timeout`, every time | On older servers: `account` plugins, `task` with `path` + `method`. Also other tools that list plugins | On a SQL Server account this is **not an outage**. These accounts have no MySQL host in the catalog, so the connection can never succeed |
| `did_not_run: true, unsupported_warehouse: true` in a task's output | An engine9 worker step (`@engine9/plugins/e9workers:…`) | The step skipped itself. The run can be green with nothing done |

To confirm, look for a warehouse id that starts with `sqlserver_`. The error names it.

**Rule:** Once you see one of these, stop trying other ways to send the same request. On-demand, flow, and publish all need the same lookup and fail for the same reason. Retrying, changing the job server, or waiting does not help.

## Why scheduling fails

A Frakture job is assigned to a bot, by `bot_id`. You normally send only a plugin path, and engine9 finds the bot id in the account's `plugin` table (`remote_plugin_id`). That table is in the account's own warehouse. On SQL Server engine9 cannot read it, so it stops **before sending anything to Frakture**. The job itself would have run: Frakture runs it, not engine9.

## What works

| Need | Use |
|------|-----|
| Rerun a load that already exists as a Frakture dataflow | `task` `schedule` with `flow_id` = the dataflow id. No lookup, no `bot_id` needed. Change step options with `tasks: [{ task_key, options }]` |
| Run one bot method | `task` `schedule` with `path` + `method` + **`bot_id`** |
| Run or publish a flow you wrote | `assignee: { type: 'bot', bot_id: '…' }` on **every** task |
| Query the warehouse | A Frakture `MSSQLBot` `runQuery` job (below), not the `sql` tool |
| Read runs, logs, output, and dataflow definitions | `task` `list`, `listTasks`, `get`, `log`, `output`, `listFlows`, `getFlow` with `remote: true`. These come from Frakture |
| `sql`, `eql`, `segment`, `analyze`, `inventory`, timeline tools, and engine9 worker steps | Do not work on these accounts |

## Find the bot id

`account` cannot list the plugins here, so do not start there.

1. **The warehouse bot** is the `sqlserver_…` id in the error message.
2. **Any other bot**: find a dataflow that already uses it (`task` `action: "listFlows"`), then `action: "getFlow"` with `flow_id` and `remote: true`. Each task has `path` and `assignee.bot_id`.
3. Otherwise ask the user to read it from the Frakture console.

**Rule:** Never guess a bot id, and never take one from another account.

## Schedule a job

A read-only query on the warehouse:

```json
{
  "action": "schedule",
  "account_id": "<account_id>",
  "path": "@frakture-com/workerbots/MSSQLBot",
  "method": "runQuery",
  "bot_id": "<sqlserver_… id from the error>",
  "options": { "sql": "select column_name, is_nullable from INFORMATION_SCHEMA.COLUMNS where table_name = 'source_code_dictionary'" }
}
```

- Send the full `@…` path. An alias such as `renxt/people` needs the plugin table, so it is refused even with a `bot_id`.
- Write T-SQL (`select top 10 …`, not `limit`).
- Follow it with `action: "listTasks"` and the `flow_run_id`, then read the rows with `action: "output"` and the `task_run_id`.
- Scheduling starts a job on the client's warehouse. Say what it will run, in which account, and get a clear yes first.

If `task` has no `bot_id` input, the server is older than this change. Use an existing dataflow by `flow_id`, or have the user run the job from the Frakture console.

## Related documentation

| Topic | Documentation |
|-------|---------------|
| Task API errors | [errors.md](./errors.md) |
| MCP errors and when to stop | [e9-mcp](../e9-mcp/SKILL.md#mcp-tool-errors--stop-immediately) |
| Bot ids in flow files | [flow-authoring](../e9-dev-tasks/flow-authoring.md) |
