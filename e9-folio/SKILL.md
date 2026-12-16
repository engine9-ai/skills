---
name: e9-folio
description: Moved to the Folio MCP. To review a folio, find client drafts, or write to a client, connect the Folio MCP and call folio_read guide with skill "review-folio". Use when the user names a folio id (fol-...) or asks about client work tracked in Folio.
---

# Folios (moved)

Folio's skills now ship with the Folio MCP server, next to the operations they describe, so they always match it.

1. Connect the Folio MCP. If `folio_read` and `folio_write` are not listed, ask the user or their Folio admin for the server URL and add it as a remote (HTTP) MCP server named `folio`.
2. Call `folio_read` with `{ "op": "guide" }` once for the rules and the list of skills.
3. Call `folio_read` with `{ "op": "guide", "skill": "review-folio" }` and follow it.

| Job | Folio skill |
| --- | --- |
| Review a folio, find client drafts, write to a client | `review-folio` |
| Brief someone on many folios: what needs them, what changed (also by voice) | `brief-me` |
| Open a folio from a client request | `new-request` |
| Copy a ticket in from Asana, Trello, Jira and others | `copy-in-work` |
| Write a client message for the folio's channel (email, an Asana comment, a Slack message) | `compose-email`, `compose-asana`, `compose-slack` |
| Post a draft to Asana or Slack yourself, mark it sent, copy the client's answers back | `post-to-channel` |

Times you give Folio are ISO 8601 in UTC, with the `Z` (`2026-12-15T14:00:00Z`); dates are `YYYY-MM-DD`. Convert a person's local time first; say times back to them in their zone.

To build the engine9 flow for a folio's request, use [Folio to flow](../e9-folio-flow/SKILL.md).
