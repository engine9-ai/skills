# engine9 skills

This directory contains public skills for working with engine9 deployments, data, APIs, and extension packages. Use this index to select the narrowest skill for the task before reading its detailed rules and examples. Developer-only references are labeled explicitly.

## Quick reference

| Task | Skill |
| --- | --- |
| **Start here: help a person who is new to engine9** | [Getting started](e9-getting-started/SKILL.md) |
| Install a plugin on accounts | [Plugin install](e9-plugin/SKILL.md) |
| Add custom fields to a plugin's people or transaction pull | [Custom fields](e9-custom-fields/SKILL.md) |
| Upgrade databases after a core or schemas release | [Upgrades](e9-upgrade/SKILL.md) |
| Make an account PII-free (limited-pii, hash-only) | [PII-free](e9-pii-free/SKILL.md) |
| Build a schema plugin or plugin | [Create plugin or schema plugin](create-engine9-plugin/SKILL.md) |
| Connect Cursor and choose account scope | [CLI](e9-cli/SKILL.md) |
| Select and call MCP tools | [MCP](e9-mcp/SKILL.md) |
| Query data with EQL | [EQL](e9-eql/SKILL.md) |
| Choose people (any people query, in code or MCP) | [Segment definitions](e9-segment-definition/SKILL.md) |
| Schedule work through REST | [Task API](e9-tasks-api/SKILL.md) |
| Author task flows | [Dev tasks](e9-dev-tasks/SKILL.md) |
| Understand person activity | [Timeline](e9-timeline/SKILL.md) |
| Build timeline input files | [Timeline files](inputs/timeline/SKILL.md) |
| Structure inputs (forms, blasts, ads, SQL, …) | [Input files](e9-input/SKILL.md) |
| Map payment records | [Transaction mapping](inputs/transaction-mapping/SKILL.md) |
| Build or consume exports | [Exports](e9-export/SKILL.md) |
| Share a file with a person or agent, or receive a share link | [Share links](e9-share-link/SKILL.md) |
| Add a site to Delegate sign-in, or brand it | [Delegate Domains](e9-delegate-domain/SKILL.md) |
| Review a folio, file a client request, write to a client | Folio MCP: `folio_read` `guide` ([pointer](e9-folio/SKILL.md)) |
| Build the flow for a folio's request | [Folio to flow](e9-folio-flow/SKILL.md) |

## Concepts

Skills are task-focused product documentation. Some explain public workflows, while explicitly marked developer skills cover internal implementation and authoring.

When using an engine9 MCP server, discover plugins, methods, and tool parameters from MCP responses only. Do not infer MCP capabilities from local workspace code.

## Rules

**Rule:** Skills must not name specific clients or accounts. Use placeholders such as `<account_id>`, `<parent_account_id>`, `<prefix>`, and `engine9-accounts/<org>/<account>/export`.

**Rule:** Product terms, plugin and vendor integrations, `plugin_id`, table names, and column identifiers may be named when technically relevant.

**Rule:** Use MCP-only discovery for MCP plugins, methods, and tool parameters.

**Rule:** Never point a skill at the `message` table. It is a deprecated fork; messages are `global_message` (see [e9-global-message](e9-global-message/SKILL.md)).

## Skill catalog

| Skill | Path | Use when |
| --- | --- | --- |
| Getting started | [e9-getting-started/SKILL.md](e9-getting-started/SKILL.md) | First engine9 task in a conversation, above all for someone new to MCP or engine9: pick the account, choose the skill, walk through it in plain words |
| Plugin install | [e9-plugin/SKILL.md](e9-plugin/SKILL.md) | Deploy a package path onto one account or all children of a parent via MCP `plugin` |
| Custom fields | [e9-custom-fields/SKILL.md](e9-custom-fields/SKILL.md) | Append vendor custom fields to `people_custom_fields` / `transaction_custom_fields`; hard stop when the setting does not exist |
| Create plugin or schema plugin | [create-engine9-plugin/SKILL.md](create-engine9-plugin/SKILL.md) | Implement `@engine9/schemas/*` packages and `@engine9/plugins/*` native plugins |
| CLI and account scope | [e9-cli/SKILL.md](e9-cli/SKILL.md) | Connect Cursor to engine9 MCP, choose account scope, search, or schedule tasks |
| MCP tools | [e9-mcp/SKILL.md](e9-mcp/SKILL.md) | Select native MCP tools, discover accounts, install plugins, or use task fallback |
| API keys | [e9-api-key/SKILL.md](e9-api-key/SKILL.md) | Manage generic non-session `e9key_` authentication and scopes for forms, inbound APIs, and Task API |
| EQL | [e9-eql/SKILL.md](e9-eql/SKILL.md) | Write engine9 Query Language expressions and query objects or call MCP `eql` |
| Segment definitions | [e9-segment-definition/SKILL.md](e9-segment-definition/SKILL.md) | The only way to choose people: in workers, plugins, flows, and MCP. Never hand-write person SQL or UNIONs |
| Task API | [e9-tasks-api/SKILL.md](e9-tasks-api/SKILL.md) | Schedule predefined flows by `flow_id` or on-demand tasks by `path` and `method` over REST |
| SQL Server accounts | [e9-tasks-api/sql-server.md](e9-tasks-api/sql-server.md) | "Warehouse … (sqlserver) is not supported by engine9", "bot_id is required to schedule", or "Cannot connect" on a SQL Server account: what it means, what works, how to schedule |
| Dev tasks | [e9-dev-tasks/SKILL.md](e9-dev-tasks/SKILL.md) | Design JSON5 flows or develop TaskWorker and SQLTaskManager; developers only |
| Timeline | [e9-timeline/SKILL.md](e9-timeline/SKILL.md) | Understand person activity entries, entry types, queries, and missing-entry diagnosis |
| Timeline loading | [e9-timeline/loading.md](e9-timeline/loading.md) | Load InputWorker ID files into timeline and detail tables; developers only |
| Timeline files | [inputs/timeline/SKILL.md](inputs/timeline/SKILL.md) | Choose Timeline Raw or Timeline ID shapes and use `@engine9/input-tools` |
| Input files | [e9-input/SKILL.md](e9-input/SKILL.md) | Produce one engine9 input per named inbound stream (form, email blast, ad, SQL table, extract) |
| Transaction mapping | [inputs/transaction-mapping/SKILL.md](inputs/transaction-mapping/SKILL.md) | Map third-party payment data into the Transaction schema |
| **Attribution not working** | [e9-attribution-debug/SKILL.md](e9-attribution-debug/SKILL.md) | The most common request. Triage "no attribution" / "attributed revenue is zero": warehouse, job output (green jobs that skipped), coverage by channel, then the A–F pipeline |
| Source codes | [e9-source-code/SKILL.md](e9-source-code/SKILL.md) | Work with dictionaries, parsing, last-click attribution, and overrides |
| First touch vs last click | [e9-first-touch-vs-last-click/SKILL.md](e9-first-touch-vs-last-click/SKILL.md) | Explain why a code's last-click revenue and First Touch revenue differ: cohort, where First Touch credited them, and why |
| Global message tables | [e9-global-message/SKILL.md](e9-global-message/SKILL.md) | Read message engagement and attribution. Email always uses `global_message_summary` on `publish_date`. Ads and long-running types use `global_message_summary_by_date.date`. |
| Models | [e9-model/SKILL.md](e9-model/SKILL.md) | Analyze timeline lifetime value in `{prefix}_*` model tables, or search people in or out of a current model by source code. Legacy models: [e9-model/legacy.md](e9-model/legacy.md), only when the user explicitly asked |
| PII-free accounts | [e9-pii-free/SKILL.md](e9-pii-free/SKILL.md) | Turn on, verify, and clean up limited-pii: the pii-free edition, `exclude_pii`, hash-only matching, and the plaintext tables and columns to remove |
| Person identity | [e9-person-id/SKILL.md](e9-person-id/SKILL.md) | Understand selection of `person_id`, compact identifier tables, and legacy identity models |
| Person remotes | [e9-person-remote/SKILL.md](e9-person-remote/SKILL.md) | Work with plugin-scoped `person_remote` rows, identity loading, and export joins |
| Exports | [e9-export/SKILL.md](e9-export/SKILL.md) | Understand tables, ID files, metadata, and entry types in an export |
| Export building | [e9-export/building.md](e9-export/building.md) | Create, run, and debug exports with `e9 exportworker` |
| Share links | [e9-share-link/SKILL.md](e9-share-link/SKILL.md) | Hand one `s3://` or `r2://` file to a person or agent for a limited time and number of downloads (bearer, or named people via Delegate); receive one as an agent: look, sign in, redeem, download |
| Inventory | [e9-inventory/SKILL.md](e9-inventory/SKILL.md) | Run warehouse inventory and monthly statistics with `e9 inventoryworker` |
| Delegate Domains | [e9-delegate-domain/SKILL.md](e9-delegate-domain/SKILL.md) | Register, brand, disable, or hand over a Domain on Delegate sign-in; DNS TXT proof; required contact email |
| Folios | [e9-folio/SKILL.md](e9-folio/SKILL.md) | Pointer only. Folio's own skills (`review-folio`, `new-request`, `copy-in-work`, `compose-<channel>`, `post-to-channel`) are served by the Folio MCP: `folio_read` `{ "op": "guide" }` |
| Folio to flow | [e9-folio-flow/SKILL.md](e9-folio-flow/SKILL.md) | From a folio: set its account, write the flow and transform plugin, list the flow on the folio, hand over the Conductor link |
| Reports | [e9-reports/SKILL.md](e9-reports/SKILL.md) | Install JSON dashboards, list filters, execute reports, or open [GitHub-hosted sample definitions](e9-reports/samples/messaging/README.md) |

## Related documentation

- [Install plugins on accounts](e9-plugin/SKILL.md)
- [MCP-only discovery](e9-mcp/SKILL.md#mcp-only-discovery--do-not-use-local-code)
- [API key management UI](e9-api-key/ui.md)
- [Export building](e9-export/building.md)
- [Timeline loading](e9-timeline/loading.md)
