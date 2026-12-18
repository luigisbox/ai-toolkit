# Luigi's Box AI toolkit

Skills that teach a coding agent to set up [Luigi's Box AI](https://docs.luigisbox.ai): sign in,
create your organization and a catalog, get your products in by feed or API, check what arrived, and
make it searchable.
They work with any storefront stack, and with any agent that reads [Agent Skills](https://agentskills.io).

> **Pre-release.** Until 1.0, a minor version may change what the skills tell an agent.

| Skill | Does |
| --- | --- |
| [`access`](skills/access/SKILL.md) | Signs you in with `luigisbox`, creates your organization if you have none, and gets the right token for each call; explains every 401, 403 and 404 |
| [`catalog`](skills/catalog/SKILL.md) | Creates and provisions the catalog, imports products by feed or Content API, maps and verifies fields, and gets your storefront's channel and publishable key |
| [`business-rules`](skills/business-rules/SKILL.md) | Keeps products out of your recommendations — a category, a brand or a group you mark — with one ban rule |

Ask your agent something like *"set up our Luigi's Box catalog from this feed: https://…"* and it
picks the right skill.

## Install

**Claude Code**

```bash
claude plugin marketplace add luigisbox/ai-toolkit
claude plugin install luigisbox@luigisbox
```

The skills appear as `luigisbox:access`, `luigisbox:catalog` and `luigisbox:business-rules`.

**Any other agent** (Codex, Cursor, GitHub Copilot and others)

```bash
npx skills add luigisbox/ai-toolkit
```

Update with `npx skills update`.

## What you need

- A Luigi's Box AI account. The `access` skill creates your organization if you have none yet. Your
  zone is the data center your account lives in — `eu1`, `us1`, … — as in the address you open the
  Control Hub at (`hub.us1.luigisbox.ai`). The agent asks for it once and notes it.
- An agent running on your own computer — **Claude Code** (the Code tab of the Claude desktop app, or
  `claude` in a terminal), or another coding agent working locally. Signing in opens your browser, so
  it cannot work from a chat window, whose code runs in a hosted sandbox.
The skills run `luigisbox`, a small program that ships inside the `access` skill, built for macOS,
Linux and Windows — there is nothing to install. `luigisbox auth` signs you in once in your browser and
prints short-lived tokens for single calls; `luigisbox auth check` says whether a sign-in can complete
on the machine. `luigisbox feed` audits a product feed, every item, and needs no sign-in. What a
token may do is decided by your own account's permissions. Your session is stored in
`~/.config/lbx/auth/`, readable only by you; `luigisbox auth logout --zone <zone>` forgets it.

## Documentation

The skills are procedures. The contracts they rely on — endpoints, fields, limits, errors — are in the
Luigi's Box AI documentation at <https://docs.luigisbox.ai>, which is always the source of truth.

## License

See [LICENSE.md](LICENSE.md).
