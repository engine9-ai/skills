---
name: e9-folio-request
description: Moved to the Folio MCP. To open a folio from a client request (email, Slack message, call note), connect the Folio MCP and call folio_read guide with skill "new-request". Use when the user says create a folio, file this request, or track this client ask in Folio.
---

# Folio request intake (moved)

Folio's skills now ship with the Folio MCP server, next to the operations they describe, so they always match it.

1. Connect the Folio MCP. If `folio_read` and `folio_write` are not listed, ask the user or their Folio admin for the server URL and add it as a remote (HTTP) MCP server named `folio`.
2. Call `folio_read` with `{ "op": "guide", "skill": "new-request" }` and follow it.

The client folder is still named by the engine9 `account_id`: find it with the engine9 MCP `account` tool (`command: "search"`), and ask the user when several accounts match.
