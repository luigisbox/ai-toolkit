---
name: access
description: >
  Sign in to Luigi's Box AI as the user, create their organization when they have none, and get a
  short-lived API token for one call — creating a catalog or channel, registering a feed, writing a
  mapping, pushing products, reading what a catalog holds — and know which permission each call needs
  and what a 401, 403 or 404 means. Uses luigisbox (OAuth authorization code + PKCE, then a token per
  service); tokens never leave the process that uses them. USE FOR: "get a Luigi's Box token", "which
  token do I need", "401 Audience doesn't match", "403 Insufficient permissions", "404 from the Content
  API", "where do I find my catalog id", "we have no organization yet", "which zone am I in", "eu1 or
  us1", "luigisbox", and as the first step of the catalog skill.
---

# Access

Every Luigi's Box AI call that changes or reads the catalog side needs a token carrying a
**person's** grants — the user you are working for, signed in as themselves — or the customer's own
server credential. A storefront's publishable key lets the browser read discovery results and send
analytics events for one channel.

The contract is *Authentication* in the Luigi's Box AI documentation
(<https://docs.luigisbox.ai/authentication/overview/>); this is the procedure, and where it bites.

---

## Step 0 — This must run on the person's own computer (BLOCKING)

Signing in opens a browser on the machine where `luigisbox` runs, and the browser hands control back
to that same machine. So it works only where you run on the user's own computer: **Claude Code** — the
Code tab of the Claude desktop app, or `claude` in a terminal — or another coding agent working
locally. It cannot work from a chat (claude.ai, or the chat in the Claude desktop app), where code
runs in a hosted sandbox, nor from CI.

If you cannot run shell commands here, or Step 1's check reports a remote session, stop and tell the
user, in your own words but with all of this:

> Setting up Luigi's Box has to run on your own computer, because it signs you in through your
> browser. Open the Claude desktop app, switch to the **Code** tab (or run `claude` in a terminal),
> choose a folder for this work, and ask again there.

Never ask the user to paste a token or a password into the conversation instead.

| Credential | When | Where it runs |
| --- | --- | --- |
| **The user, signed in** (`luigisbox`) | The person you work for has a Luigi's Box AI account | Their own computer, as above |
| **A server credential** (OAuth client id + secret, `client_credentials`; *Server-to-server tokens* in the docs) | The customer already has one and runs the calls from their own systems | Their infrastructure, never a file you write |

## Step 1 — Run luigisbox and check this machine

`luigisbox` ships with this skill, built for macOS, Linux and Windows: there is nothing to install. Run
it through the launcher in this skill's `bin/` folder, which picks the build for this computer:

```bash
sh <this skill's folder>/bin/luigisbox --version
```

Wherever these skills write `luigisbox`, run `sh <this skill's folder>/bin/luigisbox` — with the folder's
full path, since each command may start in a fresh shell. On Windows, run it from Git Bash, the shell
Claude Code uses there.

Then check that a sign-in can complete here, in the customer's zone (Step 2):

```bash
luigisbox auth check --zone <zone>
```

| `check` says | Do |
| --- | --- |
| Every line `ok` | Go on. |
| `warn` — no browser opens automatically | Sign in with `--no-browser` (Step 3) and ask the user to open the printed link in a browser **on this same computer**. |
| `FAIL` — a remote session (SSH) | Step 0: this is not the user's own computer. |
| `FAIL` — the auth service is not reachable | No network, or a proxy or firewall blocks `auth.<zone>.luigisbox.ai`. Tell the user exactly that; it is theirs or their IT's to open. |
| `FAIL` — cannot listen on 127.0.0.1 | Something on this machine blocks local connections. Tell the user; do not work around it. |

A `No such file or directory` means the path to this skill's folder is wrong, never a failed check.
Never write a stand-in for `luigisbox`. When its output feeds a shell —
`$(luigisbox auth token --zone <zone> …)` — only the token is printed, so the substitution is safe.

## Step 2 — The zone

The zone is the Luigi's Box AI data center where the customer's account lives — `eu1`, `us1`, … An
account lives in exactly one, and nothing can look it up for you, so **ask; never guess, never assume
`eu1`**. Settle it before Step 1's check:

1. **Read the notes file** (Step 6). If it names the zone, use that.
2. **Otherwise ask the user**, in words they can answer: *"Which address do you open the Control Hub
   at — `hub.eu1.luigisbox.ai` or `hub.us1.luigisbox.ai`?"* A publishable key answers too: its third
   segment is the zone (`pub_live_us1_…`).
3. **Write it in the notes file at once**, so no later session asks again.

Write it wherever the examples say `<zone>`: in `--zone` on every `luigisbox auth` command, and in the
hosts (`api.<zone>.luigisbox.ai`, `auth.<zone>.…`, `hub.<zone>.…`). Pass `--zone` every time: each
command may start in a fresh shell, where an exported `$LBX_ZONE` is gone. The same holds for the
variables the examples use (`API`, `H`, `CAT`, …): define the ones a command uses in that command.

Without `--zone` or `$LBX_ZONE`, `luigisbox` uses the one zone this computer is signed in to, and
stops when there are none or several. `luigisbox auth zone` prints the zone it would use; it never
replaces asking before the first sign-in.

`luigisbox` knows each zone's public sign-in client. A zone it does not know stops with
`no public OAuth client known`: check the zone for a typo, then ask Luigi's Box for that zone's client
id (`lbk_live_pub_<zone>_…`, not a secret) and pass it as `--client-id` or `$LBX_AUTH_CLIENT_ID`.

The organization and catalog ids you can read once signed in (Step 4).

## Step 3 — Sign in, then mint a token per call

```bash
luigisbox auth login --zone <zone>  # once: opens the browser, or prints the link with --no-browser
luigisbox auth status --zone <zone> # is there a session for this zone
```

**The first sign-in waits for the user**, up to five minutes, while they sign in in the browser. Give
that command a timeout of at least six minutes (many agents stop a command after two), or run it in
the background and wait for it. Later calls refresh without a browser and return in a second.

Two kinds of endpoint, two kinds of token:

**Most endpoints check the user's grants on every call.** Mint a token for the service the call goes
to:

```bash
API=https://api.<zone>.luigisbox.ai
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience catalog)" -H 'Content-Type: application/json')
```

| You want to | `--audience` |
| --- | --- |
| Create or read an organization's catalogs, channels and surfaces | `platform` |
| Register a feed, trigger a sync, read run history; write a mapping; read a catalog's types and attributes; provision a catalog | `catalog` |
| Read a channel's sessions with events and traffic per touchpoint (requires `analytics-lens:read`) | `analytics` |
| Read one object's change history | `ledger` |
| Manage a channel's [publishable keys](../catalog/SKILL.md#step-9--get-the-storefronts-publishable-key) on the auth host | `https://api.<zone>.luigisbox.ai` (API root, no `--resource`) |

**Content indexing and discovery accept only a pre-authorized token**: one that names, when it is
minted, the permissions it is for (`--scope`) and the catalog or channel they apply to
(`--resource`). Without them those services answer `404`, exactly as if the catalog did not exist.

```bash
# push, patch or delete products in one catalog
luigisbox auth token --zone <zone> --audience index --scope indexer:catalog:index --scope indexer:catalog:delete \
  --resource catalog:<catalog id>

# search one channel without a browser
luigisbox auth token --zone <zone> --audience discovery --scope discovery:search:read --resource channel:<channel id>
```

| Service | Permission | Allows | On |
| --- | --- | --- | --- |
| Content indexing | `indexer:catalog:index` | Writing objects | A catalog |
| | `indexer:catalog:delete` | Deleting objects | A catalog |
| Discovery | `discovery:search:read` | Search | A channel |
| | `discovery:recommender:read` | Recommendations and the autocomplete popup | A channel |
| | `discovery:collection:read` | Collection pages | A channel |
| | `discovery:objects:read` | Object lookup | A channel |

A token lasts minutes. `luigisbox` caches each one and refreshes without a browser, so re-evaluate the
`H=(…)` line whenever a call that worked a moment ago comes back `401`.

### What it does, if you must do it by hand

1. **Authorize with PKCE on a loopback redirect** at
   `https://auth.<zone>.luigisbox.ai/oauth/authorize` — `response_type=code`, the client id, a
   `redirect_uri` of `http://127.0.0.1:<any port>/`, an S256 `code_challenge` and a random `state`.
   No `scope`: what a token may do is the user's grants.
2. **Exchange the code** at `POST https://auth.<zone>.luigisbox.ai/oauth/token` with
   `grant_type=authorization_code`, the same `redirect_uri` and the `code_verifier`. The result is a
   sign-in access token and a refresh token.
3. **Exchange it per call (RFC 8693)** — `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`,
   `subject_token`, `subject_token_type` and `requested_token_type`
   `urn:ietf:params:oauth:token-type:access_token`, the `audience`, the client id, and for a
   pre-authorized token `scope` (space-separated) and `resource` (repeated).
4. **Refresh** with `grant_type=refresh_token`. Refresh tokens rotate on use: keep the new one.

### Where tokens and the session go

- **Tokens never leave the process.** Mint and use them in one command: do not print them, do not
  write them into a file, a log, a report or a message, and do not put them on a command line
  another user's process can read.
- The session (a refresh token) is kept in `~/.config/lbx/auth/<zone>.json`, readable by its owner
  only. `luigisbox auth logout --zone <zone>` forgets it; signing out in the Control Hub ends it everywhere. Never copy
  that file.
- **Never call the API as a shopper's browser from outside one**: no forged `Origin`, no token minted
  from a publishable key outside a page.

## Step 4 — What can this user reach?

This lists every organization, catalog, channel and surface the signed-in user can reach, a page of
organizations at a time. Read the next page (`-d page=2`, …) until you have `total` of them.

```bash
curl -sG --connect-timeout 10 --max-time 60 -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" \
  "$API/platform/v1/me/entitlements" -d size=1000 -d page=1
```

`lbo_…` is an organization, `lbc_…` a catalog, `lbn_…` a channel, `lbs_…` a surface. **A channel id
is not a catalog id**: a channel is a view over a catalog, and one catalog can serve several channels.

A read that times out says nothing about what the user has: read it again before creating anything,
and stop and tell the user if it still does not answer after three tries. An error response goes by
Step 5.

**No organization in the list** may mean the wrong zone: in a zone where the user's company has no
account, the list is empty. Confirm the zone with the user (Step 2) before anything else. In the right
zone, it means the user belongs to none yet. Ask whether their company already
has one: if it does, its admin gives them access. If not, name it after the shop's web address
(`example.com`), confirm that with the user — an organization cannot be deleted, only renamed — and
create it; the user becomes its owner
(*Organizations*, <https://docs.luigisbox.ai/platform/account-structure/#organizations>):

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST \
  -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" \
  -H 'Content-Type: application/json' "$API/platform/v1/organizations" -d '{"name": "example.com"}'
```

The response carries its id (`lbo_…`). Every call creates one: after a timeout, read every page of
the list above again before retrying, and stop and tell the user if that read does not answer. A
`422` with `quota_reached` means the user already owns as many organizations as one person may: read
the list again and use one of them.

## Step 5 — Read the error, do not retry it

| Response | Means | Do |
| --- | --- | --- |
| `401` with `Audience doesn't match` | The token is valid **for another service** | Mint one for the right `--audience`. Nothing else is wrong. |
| `401` or `400` from `/oauth/token` while signing in | The client id is wrong for this zone | Quote the body; the zone's client is Luigi's Box's to provide |
| `403` (`Insufficient permissions`, or credentials that "do not allow this request") | The user **does not hold the permission this call needs** | Stop. Signing in again cannot fix it. Quote the response and name the operation you attempted. On an organization's catalog, channel or campaign, the organization's admin can give access. |
| `403` with `WWW-Authenticate: Bearer error="insufficient_scope"` | The token's `--scope` leaves out the permission this call needs | Mint it again with that scope |
| `403` with `Account is disabled` | The account is inactive | Stop and report the disabled account. |
| `404` from the Content API or discovery on a catalog you know exists | The token is not pre-authorized for it | Mint it with `--scope` and `--resource` (Step 3) |
| `404` elsewhere on a catalog you know exists | The user holds no grant on it at all, so it is hidden | Same as `403`: quote it, ask |

Grants are per operation: reading feeds, writing them, triggering syncs, reading metadata, pushing
and deleting objects are separate, and an account set up to read may not write. **Probe before you
plan** — one `GET` of the catalog's feeds tells you whether the user can read; the first `POST`
whether they can write. Find out now, not after the mapping is written.

## Step 6 — Write down what you learned

Keep a notes file next to the work: the zone, the organization, catalog and channel ids, and which grants the
account turned out to hold. Never a token, never the session file. The next session needs to know
whether it can write without probing again.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| `luigisbox: no zone` or `signed in to more than one zone` | Pass `--zone`, from the notes file or the user's answer (Step 2). Never pick one yourself. |
| Signed in, but no organization, catalog or channel you were told exists | The wrong zone. Ask which Control Hub address the user opens (Step 2) before creating anything. |
| `luigisbox: no public OAuth client known for zone <z>` | A zone `luigisbox` has no built-in client for, or a mistyped zone. Check the zone; for a new one, ask Luigi's Box for its client id (Step 2). |
| `luigisbox: command not found` | It is not on `PATH` and never needs to be: run it through the launcher in this skill's `bin/` folder — Step 1. Never write a stand-in. |
| The browser signs in and `luigisbox` waits forever | The callback went to a different machine: you are not where the browser is. |
| Every catalog call is `401` and the token looks fine | Wrong `--audience`. |
| Every Content API call is `404` | The token is not pre-authorized: `--scope indexer:catalog:index --resource catalog:<id>`. |
| `GET` works and every `POST` is `403` | A read-only account. Not a bug; quote the response and the operation — the organization's admin can give access. |
| The catalog id "does not exist" | It is a channel id. `lbn_…` is a channel, `lbc_…` is a catalog. |
| `luigisbox auth token` signs in again on every call | The cache directory is not writable, or `$LBX_AUTH_CACHE_DIR` points somewhere cleaned between calls. |
