---
name: e9-share-link
description: >-
  Hand one file from an account's s3:// or r2:// storage to a person or an
  agent with a share link: time-windowed, limited downloads, either anyone
  holding the link (bearer) or only named people who sign in through Delegate.
  Covers making, listing, inspecting and revoking a share with MCP `file`, and
  receiving one as an agent: look, sign in, redeem, download. Use when someone
  asks to share, send, hand over or give a link to a file, export or report,
  or when you are given an engine9 share link (`/share/<account_id>/e9s_…`).
---

# Share links

A **share link** gives one file from an account's storage to someone outside
the account, for a limited time and a limited number of downloads. The
receiver can be a person in a browser or an agent with `curl`.

| Word | Meaning |
| --- | --- |
| **Share** | The stored record: one file, who may fetch it, when, and how many times |
| **Share link** | `https://<server>/share/<account_id>/e9s_…`. The `e9s_` token is the secret |
| **Look** | Open the link (`GET`). Never counts as a download |
| **Redeem** | Use the share once (`POST …/redeem`). Returns a download URL that lives 5 minutes, longer for big files (up to an hour) |
| **Bearer share** | Anyone holding the link can redeem it |
| **Delegate share** | Only the named email addresses, after signing in through Delegate |

## Quick reference

| Need | Call |
| --- | --- |
| Share a file | MCP `file` `command: "share"` with `account_id`, `filename` |
| Share with named people only | add `audience: "delegate"`, `emails: [...]` |
| List an account's shares | `file` `command: "shares"` |
| One share and who used it | `file` `command: "share_get"`, `id` |
| Withdraw a share | `file` `command: "share_revoke"`, `id` |
| Receive a link as an agent | `GET` it, then `POST <link>/redeem`, then `GET` the returned `url` |

**Rule:** Making a share gives data to someone outside the account. Before
calling `file` `command: "share"`, tell the user which file, for whom, for how
long and how many downloads, and wait for a clear yes.

**Rule:** The link is returned once (`shown_once: true`). Give it to the user
in your answer. It cannot be shown again; only revoked and replaced.

**Rule:** Never put a share link, a token or a redeemed download URL in a
folio, a task, a log or a commit. Hand it to the user, who sends it.

## Making a share

```json
{ "command": "share", "account_id": "<account_id>", "filename": "exports/<file>.csv.gz" }
```

`filename` is the same path `file` reads: relative to the account's store, or
a full `s3://` / `r2://` path inside the account. A share never reaches a file
its maker could not read.

| Option | Default | Meaning |
| --- | --- | --- |
| `audience` | `bearer` | `bearer`: anyone with the link. `delegate`: only `emails`, after sign-in |
| `emails` | none | For `delegate`: up to 50 addresses |
| `expires_in` | `86400` (24 h) | Seconds until the link stops working. At most 30 days. Or give `expires_at` (ISO time) |
| `not_before` | now | ISO time the link starts working |
| `max_uses` | `1` | Downloads allowed. `null`: unlimited until it expires |
| `download_name` | the file's own name | Name the download is saved as |
| `inline` | `false` | Let a browser show a PDF, image or text file in place. Anything else always downloads |
| `note` | none | One line shown to the receiver |

Choose the audience:

- **Delegate** when you know who should get the file. A forwarded link is
  useless to anyone else, and the use record names the person.
- **Bearer** when the receiver has no Delegate sign-in or is an automated
  system. Keep `max_uses: 1` and a short `expires_in`: the link is the only
  credential.

Only files in `s3://` or `r2://` can be shared. A local file is refused with
`not_shareable`; copy it to the account's `s3://` store first. A folder cannot
be shared; share each file.

The share pins the file's ETag. If the file is overwritten or deleted after
the share is made, redeeming fails with `file_changed` and nothing is used.
Make a new share for the new file.

## Checking and revoking

`share_get` returns the share and each use: time, IP, user agent,
`actor_email` (empty for a bearer share redeemed anonymously) and `via`
(`anonymous`, `session` for a browser, `bearer` for an `Authorization`
header, which is how agents arrive).

`status` is `active`, `not_yet`, `expired`, `used_up` or `revoked`.

`share_revoke` stops new redemptions at once. A download URL already handed
out lives out its time.

## What the receiver sees

**A person** opening the link gets a page with the file name, size, note,
expiry, downloads left, and a **Download** button. Opening the page does not
use the link; the button does. For a delegate share the page first says
**Sign in to download**, and hides the file name until a named person signs
in. Someone signed in with an address the share does not name sees **Use a
different email**, which opens Delegate's address picker and comes back to
the page.

**An agent** gets JSON (anything that does not ask for `text/html`).

## Receiving a share link as an agent

1. **Look** (free, never counts):

   ```bash
   curl -s "https://<server>/share/<account_id>/e9s_<token>"
   ```

   ```json
   {
     "status": "active", "access": "ok", "audience": "bearer",
     "filename": "<file>.csv.gz", "size": 48211934, "etag": "\"…\"",
     "expires_at": "…", "uses_left": 1,
     "redeem": { "method": "POST", "url": "https://<server>/share/<account_id>/e9s_<token>/redeem" }
   }
   ```

   `access` is `ok`, `sign_in_required` (a delegate share and no credentials)
   or `not_for_you` (signed in as someone the share does not name). The file
   name and size appear only when `access` is `ok`.

2. **Sign in, for a delegate share only.** See
   [Signing in as an agent](#signing-in-as-an-agent). Send the token as
   `Authorization: Bearer <token>` on both the look and the redeem.

3. **Redeem** (uses one download):

   ```bash
   curl -s -X POST [-H "Authorization: Bearer <token>"] "https://<server>/share/<account_id>/e9s_<token>/redeem"
   ```

   ```json
   { "url": "https://…", "expires_in": 300, "filename": "…", "size": 48211934, "etag": "\"…\"", "content_type": "…" }
   ```

4. **Download** `url` within `expires_in` seconds (5 minutes, or up to an hour for a big file). A download that starts in time finishes however long it takes. It is the storage provider's own
   address (S3 or R2), so send no `Authorization` header to it. Retries and
   `Range` requests to resume work until it expires and use nothing further.
   Check `size` (and `etag` where you can) against what arrived.

**Rule:** Redeem only when you are about to download. Each redeem uses one of
the share's downloads, and a one-use share is then gone for everyone. Look as
often as you like.

**Rule:** Treat the redeemed `url` like the link itself: do not print it in
full, log it or pass it on.

### Errors

Every failure is `{ "error": "<reason>", "message": "…" }`.

| HTTP | `error` | What to do |
| --- | --- | --- |
| 404 | `not_found` | Wrong or mistyped link. Wrong tokens and unknown accounts look the same on purpose |
| 401 | `sign_in_required` | Delegate share: sign in and send the bearer token |
| 403 | `not_for_you` | Signed in as an address the share does not name. Sign in with the named one |
| 403 | `not_yet` | Before `not_before`. Try again then |
| 410 | `expired`, `used_up`, `revoked` | The link is finished. Ask the sender for a new one |
| 410 | `file_changed` | The file changed after the share was made. Ask for a new share |
| 429 | `too_many_requests` | Over 60 requests a minute from one IP. Wait for `Retry-After` |

A failed redeem never uses a download.

### Signing in as an agent

A delegate share needs a token from the server that made the link, for one of
the named addresses. It is the same sign-in an MCP client does when it
connects (OAuth 2.1 authorization code with PKCE, through Delegate), so a
person has to complete it in a browser once:

- **Connected to that server's MCP as the named person:** your MCP client
  holds the token. If you can read it, send it; most clients do not expose it.
- **Server CLI:** `e9 oauth token --api_origin https://<server> --prompt select_account`.
  It prints an authorize URL and waits on a loopback port. The person opens
  the URL, signs in, and the token is saved locally. Tokens last about 8
  hours.

`prompt=select_account` makes Delegate show its address picker. Without it,
Delegate silently returns whichever address the person last chose for that
server, which may not be the one the share names (you then get
`not_for_you`). MCP clients such as Claude and Cursor do not send it; for
them the person switches address with **Use a different email** on any share
page first.

Signing in this way also signs that browser in to the server as that
address, across the server's other pages (Conductor). A private window
avoids that.

**Rule:** Keep the token out of your answer, files you leave behind, and
logs. Delete it when the download is done.
