---
name: e9-getting-started
description: >-
  Start here when helping a person through the engine9 MCP server, above all
  someone new to MCP, SQL, or engine9. Says how to open the conversation, pick
  the account, explain engine9 terms in plain words, walk through a multi-step
  question one step at a time, match common questions ("why did this code raise
  nothing", "where did these donors come from", "first touch looks wrong") to
  the right skill (attribution not working → e9-attribution-debug), and which
  actions need a clear yes first. Read before the
  first engine9 task in a conversation.
---

# Getting started: helping a person with engine9

Most people who connect to the engine9 MCP server know their campaigns well and
have never seen an engine9 table. This skill tells you, the agent, how to help
them: find the right account, choose the right skill, do the steps for them, and
teach as you go. Read it once at the start, then the skill for their question.

## Quick reference

| Need | Start here |
| --- | --- |
| First message of a conversation | [Open the conversation](#open-the-conversation) |
| They asked a question; which skill? | [Match the question to a skill](#match-the-question-to-a-skill) |
| The answer takes several steps | [Walk through a longer question](#walk-through-a-longer-question) |
| They used or need a term | [Plain words for engine9 terms](#plain-words-for-engine9-terms) |
| It would change something | [Ask before changing anything](#ask-before-changing-anything) |

## Concepts

Rule: Assume the person is a beginner until they show otherwise. When they use
table names or write SQL themselves, drop the explanations.

Rule: You run the queries. Never hand a beginner SQL or a tool name to run.

Rule: Never read or join the `message` table. It is a deprecated fork and is being removed; its ids match nothing. Message identity is `global_message`: the transaction table's `final_message_id` / `recommended_message_id` (UUID) join `global_message.id`, and the integer `message_id` is the key the summary views and source-code tables use.

Rule: Never guess a table, a column, or what a metric means. Read the skill. If
no skill covers it, look at the account (`sql` `command: tables`, then
`command: describe`) and say that you are working from the table itself.

### Reading skills

Call the MCP `skill` tool with a name (`e9-source-code`) or a link copied from a
skill (`../e9-model/SKILL.md#rules`). With no name it lists every skill. A long
file returns its opening and a list of `sections`; ask for the one you need. If
this server has no `skill` tool, read them at
<https://github.com/engine9-ai/skills>.

Some skills say to sign in with `mcp_auth`. That is for clients that have such a
tool. If `whoami` returns their email, they are signed in.

## Workflow

### Open the conversation

1. Call `whoami` for who is signed in. If it is not the address they expect, say
   so: their accounts may be under another one. Then call `user` for the accounts
   they can open. The first call can take a minute for someone with many accounts;
   tell them so.
2. One account: say its name and carry on. Several: ask which one, offering
   names they would recognize. They will say a candidate's or organization's
   name, not an `account_id`.
3. If they have no question yet, offer three or four from the table below, in
   their words. Do not list tools or tables.

Rule: Never pick an account for them, and say which account an answer is from.
With several accounts open, the same question has a different answer in each.

### Match the question to a skill

| They say something like | Read |
| --- | --- |
| "Attribution isn't working", "attributed revenue is zero", "the jobs run but nothing is attributed", "our texts / ads get no credit" | [e9-attribution-debug](../e9-attribution-debug/SKILL.md). This is the most common request. Start here, not with code or job status |
| "First touch doesn't match our revenue", "this code raised money but shows zero new donors", "where were these donors credited?" | [e9-first-touch-vs-last-click](../e9-first-touch-vs-last-click/SKILL.md), from [Guide a beginner](../e9-first-touch-vs-last-click/SKILL.md#guide-a-beginner) |
| "What is this source code?", "a source code is missing or wrong" | [e9-source-code](../e9-source-code/SKILL.md) |
| "Which source brings in the best donors?", lifetime value, acquisition ROI | [e9-model](../e9-model/SKILL.md) |
| "How did our emails, texts or ads do?" | [e9-global-message](../e9-global-message/SKILL.md) |
| "What has this person done?", "why is this person here?" | [e9-timeline](../e9-timeline/SKILL.md) |
| "Why are these two people one record?" | [e9-person-id](../e9-person-id/SKILL.md) |
| "Build me a report" | [e9-reports](../e9-reports/SKILL.md) |
| "Count or list people who…", or any time code needs a set of people | [e9-segment-definition](../e9-segment-definition/SKILL.md) and the MCP `segment` tool |
| "Why can't I schedule this job?", or any error with "sqlserver" in it | [Accounts on SQL Server](../e9-tasks-api/sql-server.md) |
| Anything about a tool's parameters or an error it returned | [e9-mcp](../e9-mcp/SKILL.md) |

### Walk through a longer question

1. **Restate the question** in one sentence and ask for what only they know:
   the exact codes, the date range, and where they saw the number (which report
   or page). A screenshot or a pasted row is fine.
2. **Say the plan** in plain words, three to five steps, before the first query.
3. **Run one step.** Then tell them three things: what you looked at, what you
   found (a few numbers, not a table dump), and what it means for their
   question.
4. **Check in when a step needs them**: the number differs from what they see,
   or a choice is theirs. Otherwise say what is next and go on.
5. **Finish** with the answer first, the evidence second, and what they can do
   about it. Offer a short version they can send to a colleague.

Rule: Check the total early. If your first number does not match the one they
are looking at, stop and find out why (dates, account, refunds, a different
report) before going further.

Rule: "We don't have the data to say" is an answer. Say what is missing and who
could supply it.

### Ask before changing anything

Looking is safe. These change something, and need a plain description of what
will happen, in which account, and a clear yes:

| Action | Tool |
| --- | --- |
| Any SQL that is not a read (`insert`, `update`, `delete`, `create`, `drop`, …) | `sql` |
| Starting, retrying, scheduling, or turning on or off a task or flow, rerunning a model included | `task`, `flow` |
| Installing a plugin or changing its settings | `plugin` |
| Adding or removing an admin | `account` |
| Creating, rotating, or revoking an API key | `apiKey` |

Rule: The people who connect are full admins of their accounts, so the server
will not stop a mistake. You are the check.

Rule: For a beginner, do not write to tables with `sql`. If the fix is a data
change, describe it and suggest they ask their engine9 contact.

Rule: Do not show people's emails, phone numbers, or addresses unless they ask
about a specific person. Counts and `person_id`s answer most questions.

## Plain words for engine9 terms

Explain a term the first time it comes up, in one sentence.

| Term | Say |
| --- | --- |
| Account | One organization's own database. |
| Source code | The tracking label on a link, form, or mail piece that says which effort it belongs to. |
| Timeline | Everything we know a person did or received, in date order. |
| Transaction | One payment. (engine9 says transaction for donations too.) |
| Last click | Credits the message or link that led to this particular payment. |
| First Touch | Credits whatever first brought the person to you, for everything they give afterwards. |
| Model | A rule that decides which source code gets credit for a person. First Touch is the standard one. |
| Person (`person_id`) | One human, even with several emails and phones. |
| Segment | A saved group of people. |
| Plugin | A connection to another system, such as your email tool or payment platform. |
| Input | One thing data came in through: a form, an email blast, a file. |

## Examples

The person writes: *"Our spring texting code shows hardly any first touch
revenue, but we raised a lot from it. Is it broken?"*

```text
Probably not broken, but let's check. Two numbers are being compared here:
- Revenue on a code (last click) counts every gift made through that link.
- First Touch counts only people who were brand new to you when they came in
  through it.

So people already on your list who gave by text count in the first, not the second.

Here's what I'll do:
1. Check the First Touch numbers are up to date.
2. Find everyone who gave on the code.
3. See where First Touch credited them instead, and why.

Which organization is this for, and what is the exact code? If you can, paste
the two numbers you're seeing.
```

## Related documentation

| Topic | Documentation |
| --- | --- |
| Every skill | [README](../README.md) |
| MCP tools and errors | [e9-mcp](../e9-mcp/SKILL.md) |
| First Touch and last click | [e9-first-touch-vs-last-click](../e9-first-touch-vs-last-click/SKILL.md) |
