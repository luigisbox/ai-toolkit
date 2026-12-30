---
name: catalog
description: >
  Set up a Luigi's Box AI catalog end to end — create the catalog for a language, get products,
  categories and brands into it by feed or by Content API push, map the source fields, check what
  actually arrived, add the storefront's channel, provision the catalog for search and get the
  storefront's publishable key.
  USE FOR: "set up Luigi's Box", "set up Luigi's Box search for example.com", "create a catalog",
  "import our product feed", "here is our feed URL", "push products over the API", "set up the
  mapping", "did the feed run", "the catalog is empty", "the price is text", "is the catalog ready for
  search", "provision the catalog", "provisioning is stuck", "get me a publishable key", or any
  first setup of a Luigi's Box AI catalog.
---

# Catalog

A Luigi's Box AI catalog is one language's set of objects — products, categories, brands, articles —
with its own settings. This skill takes you from an empty catalog to searchable content. If you
already have the storefront's channel, get its publishable key in
[Step 9](#step-9--get-the-storefronts-publishable-key).

Two decisions here are expensive to reverse, and an agent rarely gets a second chance at them: **which
source field becomes each object's identity**, and **the type each field gets from the first value it
ever receives**. Everything below is arranged so both are settled from the real data before anything
is written.

Prerequisite: the user signed in with `luigisbox`, the zone known — [`access`](../access/SKILL.md).
`luigisbox` is written bare below; [how to run it](../access/SKILL.md#step-1--run-luigisbox-and-check-this-machine).

Source of truth for every contract: the Luigi's Box AI documentation, *Account structure*
(<https://docs.luigisbox.ai/platform/account-structure/>) and *Indexing*
(<https://docs.luigisbox.ai/indexing/feeds/>). This skill is the procedure and what goes wrong.

```bash
API=https://api.<zone>.luigisbox.ai
```

The examples use variables (`API`, `H`, `CAT`, …) for brevity; each command may start in a fresh
shell, so define the ones it uses in the command you run ([`access` Step 2](../access/SKILL.md#step-2--the-zone)).

---

## Step 1 — Find or create the catalog

Read what the user can reach first ([`access` Step 4](../access/SKILL.md#step-4--what-can-this-user-reach)).
**One catalog per language**: a shop in German and Czech is two catalogs, and a catalog that already
exists for the language is the one to use. Before writing to one you did not create, name it and its
organization and ask the user whether to use it, unless your notes record that they agreed to use it
for this site and language: someone else in their company may have set it up. Write their answer in
the notes. If it serves another site, create this site its own, named for the site. If they are not
sure, stop until they have asked the organization's admin.

The catalog goes in the user's organization (`access` Step 4 says what to do when they have none).
Creating it needs `platform:catalog:create` on that organization:

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST -H "Authorization: Bearer $(luigisbox auth token --zone <zone>)" \
  -H 'Content-Type: application/json' "$API/platform/v1/catalogs" -d '{
    "organization_id": "<lbo_…>",
    "name": "Example Shop — German",
    "language": "de"
  }'
```

| Field | Notes |
| --- | --- |
| `name` | Name the site and the language, so it stays unambiguous when there are several |
| `language` | `de`, or `de-AT` with a region, never `de_DE`; the supported languages and errors are in *Catalogs* (<https://docs.luigisbox.ai/platform/account-structure/#catalogs>). It decides how text matches, so pick the language the content is written in, not the country it ships to. |

The response carries the catalog id (`lbc_…`). The catalog starts `not_provisioned` (Step 8). A `403`
on the create means the user is not an editor of that organization: ask the organization's admin for
access. Do not look for a way around it.

Every call creates a new catalog: after a timeout, wait a minute, then look for it by name in that
organization before retrying, reading every page (`page=2`, … until `total`). If that read times out
or returns an error too, stop and tell the user rather than create another.

```bash
curl -sG --connect-timeout 10 --max-time 60 -H "Authorization: Bearer $(luigisbox auth token --zone <zone>)" \
  "$API/platform/v1/catalogs" -d 'organization_id=<lbo_…>' -d size=100 -d page=1
```

**Then wait five minutes before loading anything.** A new catalog takes a few minutes to get ready for
content. Anything loaded sooner never reaches search, and provisioning cannot add it later.

### Search surfaces

A new catalog has no search of its own. When the shop has search, create two surfaces: its search, and
the autocomplete panel shown before the shopper types
(<https://docs.luigisbox.ai/discovery/recommendations/#the-autocomplete-panel-before-typing>). Each is
created from a surface template (<https://docs.luigisbox.ai/platform/surface-templates/>). On a
catalog that existed before, list its surfaces first
([verify](references/verify.md#total-0-on-a-catalog-you-know-is-full) has the call), reading every page,
and create only what is missing. It needs `platform:surface:create` on the catalog, and the surface
serves its template's settings at once:

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST -H "Authorization: Bearer $(luigisbox auth token --zone <zone>)" \
  -H 'Content-Type: application/json' "$API/platform/v1/catalogs/$CAT/surfaces" \
  -d '{"surface_template_id": "lbst_search_default", "slug": "default"}'
```

This makes `lbs_search_default`. For the autocomplete panel, send `lbst_recommender_autocomplete_popup`
with the slug `autocomplete_popup`. A `409` `surface_slug_taken` means the surface exists: leave it as it
is. If it then answers nothing on a full catalog, rule out
[these causes in order](references/verify.md#total-0-on-a-catalog-you-know-is-full);
the surface is the fourth. After a timeout, list the surfaces again before retrying.

## Step 2 — Choose how content gets in, per object type

| | Feed | Content API |
| --- | --- | --- |
| What it is | A file the customer hosts; Luigi's Box fetches it about every minute when it changes | The customer's system pushes objects as they change |
| Fits | Any platform that can export a file — the usual first setup | A platform that can emit changes; prices and stock searchable in seconds |
| Procedure | [references/feed.md](references/feed.md) | [references/content-api.md](references/content-api.md) |

**One path per object type.** A feed run sends whole objects and overwrites what the API set, so a type
owned by both reverts every time the feed runs. Feeds of different types (products, categories,
brands) are independent, and **a catalog with only products has no category or brand to show** in
search or autocomplete — ask for those feeds in Step 3's question, not after launch.

## Step 3 — Read the source before configuring anything

Download the feed, or take a few real records from the customer's API, and settle from the data — not
from what anyone said it contains:

- **The identity field.** Stable, unique, present on every record. Count it: distinct values against
  records, and blanks. It becomes each object's `@id` for life — change it later and every object is
  new, every old one an orphan, and the history attached to the old ids is gone.
- **Variants.** Do records share a grouping value, and does the live site actually sell variants?
  Parents in one file and their variants in another are grouped in the mapping, not removed from the
  export ([feed](references/feed.md#variants-check-the-site-not-just-the-feed)).
- **Fields that will need converting** — prices as text, a tag that is a list on some records and a
  scalar on others.

[references/feed.md](references/feed.md) Step 1 has the commands. For a full audit of every item —
products the site sells that the feed omits, filters empty for whole product types, values that are
wrong — run [references/feed-audit.md](references/feed-audit.md) now; it needs no token.

**Then ask the user everything only they can answer, in one message**: what an unclear value means
(a stock of `0` or below, an empty price), the feeds still missing (Step 2), what the variants leave
open ([feed](references/feed.md#variants-check-the-site-not-just-the-feed)), whether the storefront
calls search from shoppers' browsers or from its own server (unsure: the browser), and for the
browser its web addresses for the key (Step 9). Value meanings and variants are needed before the
mapping: an answer after the load means changing the mapping and loading everything again.

## Step 4 — Write and dry-run the mapping

The mapping renames and converts the customer's fields on the way in, so the export does not have to
change: [references/mapping.md](references/mapping.md). Dry-run it on real records, including the
awkward ones, and save it **before** the first record is indexed — the first value a field receives
fixes its type for the catalog.

## Step 5 — Load the content

Tell the user what comes next: loading takes minutes, and how long provisioning takes is in Step 8.

- **Feed:** register it **inactive**, attach the mapping, then activate and trigger a sync —
  [references/feed.md](references/feed.md) Steps 3–5. An active feed runs within a minute of being
  created; with no mapping attached, that first run freezes the raw types.
- **Content API:** push one small batch first, check it, then the rest —
  [references/content-api.md](references/content-api.md).

## Step 6 — Check the load

A `succeeded` run and a `202` are claims about delivery, not correctness. Before provisioning, check:

- **The run's counters** — every record sent, none without identity, none rejected:
  [references/feed.md](references/feed.md) Step 5 (for the Content API, each response's
  `rejected_objects`). Fix what the mapping causes. Records only the customer can fix at the source do
  not hold provisioning up: list them under *Open with the customer*.
- **One object end to end** — its history shows your change `acked`, under the `@id` you expect:
  [references/verify.md](references/verify.md) Step 4.
- **Types, field types and values** — [references/verify.md](references/verify.md) Steps 1–3. A wrong
  type or an empty field is a [mapping](references/mapping.md) fix, a minute's wait and a resend.
- **The type counts reach what was accepted** — the records sent, less those rejected (records without
  identity are never sent). Indexing trails the load, so read them twice a few minutes apart. Short and no longer
  growing means the content arrived before the catalog was ready (Step 1), and provisioning would wait
  on it for hours: resend everything ([feed.md](references/feed.md) Step 6, *Forcing a full resend*; on
  the Content API, ask Luigi's Box to reshape them sooner, then push every object again) and check
  again.

## Step 7 — The storefront's channel

**A channel** is where search is served from — one per storefront, a view over the catalog. Create one
named after the storefront, unless one exists for it already (needs `platform:channel:create`):

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST -H "Authorization: Bearer $(luigisbox auth token --zone <zone>)" \
  -H 'Content-Type: application/json' "$API/platform/v1/channels" \
  -d '{"catalog_id": "<lbc_…>", "name": "shop.example.com"}'
```

Every call creates a new channel: after a timeout, list the catalog's channels before retrying, with
the same time limits and every page (`GET $API/platform/v1/channels?catalog_id=<lbc_…>&size=100`). If
that read times out or returns an error too, stop and tell the user rather than create another. A channel can rename fields per market (`attribute_aliases`) and hide objects
(`visibility_filter`); both are checked against the catalog's search index, so set them only after
Step 8.

## Step 8 — Provision, then verify what search will serve

**Provisioning** prepares what the catalog holds for search; you start it and follow its run. The
contract is *Provisioning a catalog* (<https://docs.luigisbox.ai/platform/provisioning/>). Read the
catalog's `status` first:

```bash
curl -s --connect-timeout 10 --max-time 60 -H "Authorization: Bearer $(luigisbox auth token --zone <zone>)" "$API/platform/v1/catalogs/<lbc_…>"
```

**`provisioned` — do not start another run.** Content loaded later reaches search without one, and a run
can undo settings Luigi's Box made for this catalog. Go straight to the verification below.
**`not_provisioned`** — once Step 6 passes, start it (needs `platform:catalog:write` on the catalog). Read
the status again before every later start, retries included: a run that just ended may have provisioned
it. A read that times out decides nothing: read it again, and start no run until it answers. Still no
answer after three tries over a quarter of an hour: report the catalog id to Luigi's Box.

```bash
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone>)")
curl -s -i --connect-timeout 10 --max-time 60 -X POST "${H[@]}" "$API/catalog/v1/<lbc_…>/provision"
curl -s --connect-timeout 10 --max-time 60 "${H[@]}" "$API/catalog/v1/<lbc_…>/provision-runs/<lbpr_…>"  # every few minutes
```

Write the run's `lbpr_…` id in the notes file. A small catalog takes minutes; a large one, or a busy
hour, can take hours. Do not hold the session for it: tell the user to come back and ask to check the
catalog's provisioning, and in that session continue from the newest run (`GET …/provision-runs`,
newest first).

| Answer | Do |
| --- | --- |
| `202`, the run `running` | Follow it until `succeeded` or `failed` |
| `409` `catalog_holds_no_objects` | Nothing is indexed yet: Steps 5 and 6 first |
| `409` `provision_run_running` | Follow the run `exception_details.provision_run_id` names. When it names none, read the status: `provisioned` — verify below; otherwise start again |
| `503` | Start again in a minute. Still `503` after three tries over a quarter of an hour: report the catalog id and the response's `request_id` to Luigi's Box |
| `403` | Compare the catalog id with `access` Step 4; if it is right, the user is not an editor of the organization: ask its admin for access |
| `500` | Stop, and report the catalog id and the response's `request_id` to Luigi's Box |
| The run `succeeded` | The catalog reads `provisioned`; verify below |
| The run `failed`, `status_reason` `timeout` | Step 6's type counts; short and no longer growing: resend as Step 6 says, and wait until they match. Then start once more |
| The run `failed` for another reason | Start once more |
| A second run failed since the last load or fix (the notes, or the run list) | Report the catalog id and both runs' `lbpr_…` ids to Luigi's Box |
| The run still `running` after hours | Normal for a large catalog: wait, and do not start another. Type counts short and no longer growing: resend as Step 6 says; the run picks it up. Still `running` more than thirteen hours after its `started_at`: report the catalog id and the run's `lbpr_…` id to Luigi's Box, who can end it |

`provisioned` is not the feeds' sync status, and once there a catalog stays `provisioned`.

**Then verify.** Once the catalog is `provisioned`, search the channel for a product you loaded:
[references/verify.md](references/verify.md) Step 5. Do not report the catalog as set up until this
passes; a catalog with no search surface stops at that page's Step 4. A field with the wrong type is
a [mapping](references/mapping.md) fix, a minute's wait and a resend; the search index is refilled
by the resend. On the Content API an unchanged object is skipped for up to 7 days after its last
stored push ([mapping](references/mapping.md), *Changing a mapping that exists*).

## Step 9 — Get the storefront's publishable key

For browser search, use the storefront's channel from Step 7. Collect the shop's exact HTTP or
HTTPS origins (`scheme://host[:port]`, no credentials, path, query or fragment). Normalize each to
its browser form with lowercase scheme and host, punycode for international names and compressed
IPv6 in brackets. Drop the default port and trailing slash. For example,
`https://Shop.example.com:443/` becomes `https://shop.example.com`.

[List the live keys](https://docs.luigisbox.ai/authentication/browser-tokens/#managing-publishable-keys)
on the auth host with the user's sign-in
([`access` Step 3](../access/SKILL.md#step-3--sign-in-and-use-a-zone-token)).

```bash
(
  KEYS='https://auth.<zone>.luigisbox.ai/v1/channels/<lbn_…>/publishable-keys'
  unset TOKEN
  TOKEN=$(luigisbox auth token --zone <zone>) || exit 1
  curl -sS -i --connect-timeout 10 --max-time 60 "$KEYS?environment=live" -H @- \
    <<<"Authorization: Bearer $TOKEN"
)
```

**Proceed only on `200` with a complete `items` list.** Compare the normalized shop origins and
each key's `allowed_origins` as sets, ignoring order and duplicates. If a candidate has extra
origins or its use is unclear, ask the user before any write.

1. **Exact match** — reuse its `key`, preferring the one in your notes.
2. **The storefront's key allows only a subset** — [add the missing origins](https://docs.luigisbox.ai/authentication/browser-tokens/#change-the-origins-a-key-allows).
   Use `PATCH /v1/publishable-keys/<key>` on the auth host with the same authorization and timeouts.
   Quote the current `version` in the header (`If-Match: "3"`). Send only `allowed_origins` in the
   JSON body, including every old and new origin. It replaces the list.
3. **No key for this storefront** — create one with the shop's full set of origins.

```bash
(
  KEYS='https://auth.<zone>.luigisbox.ai/v1/channels/<lbn_…>/publishable-keys'
  unset TOKEN
  TOKEN=$(luigisbox auth token --zone <zone>) || exit 1
  curl -sS -i --connect-timeout 10 --max-time 60 -X POST "$KEYS" -H @- \
    -H 'Content-Type: application/json' \
    -d '{"environment":"live","allowed_origins":["https://shop.example.com"]}' \
    <<<"Authorization: Bearer $TOKEN"
)
```

Use the returned `key` in the storefront. Every successful `POST` creates a new key. After a stale
version (`412`) or an uncertain write (timeout, lost response or `5xx`), list again and repeat the
checks above with the latest version. If the result is still unclear, stop and report it.

| Response | What to do |
| --- | --- |
| `401` · `The token is not for auth-service` | Use the default zone token from the same sign-in as above. |
| `403` · `The token does not hold …` | Ask the organization's admin for the named permission on this channel. |
| `404` on create | Check the zone and the storefront's channel id from Step 7. |
| `422` · `quota_reached` | The limit is 10 active keys per channel, live and test combined. Ask the owner to identify a suitable live key or free a slot. |

## Output

Keep a notes file next to the work, appended as you go:

```markdown
## Catalog <lbc_…> — <name>, <language>
Organization <lbo_…> · channel <lbn_…> (<storefront>) · search surface <lbs_…> · status <not_provisioned|provisioned>
Product feed: feed_id <id> · mapping_id <id> · identity_field <field> (<n>/<n> distinct, 0 blank)
Categories: feed_id <id> | none — asked <date> · Brands: …
Provisioning: one line per run — <lbpr_…> <running|succeeded|failed> [<status_reason>] <started_at>
Publishable key <pub_live_…> for <origins>
Verified <date>: types and counts, field types, availability values, object traced (<@id>)
Open with the customer: <what only they can decide or fix>
```

The publishable key is public. Omit tokens and feed URLs that carry credentials.

The notes are for the next session. **The user gets a short report in plain words**, other ids left
in the notes:

1. Whether search works, and on which storefront.
2. What they do next: give whoever builds the storefront's search the channel and the search surface
   (normally `lbs_search_default`). For search from the browser, add the publishable key and the
   browser quickstart (<https://docs.luigisbox.ai/start-here/browser-quickstart/>); from their own
   server, the backend quickstart (<https://docs.luigisbox.ai/start-here/backend-quickstart/>).
3. What only they can decide or fix — the *Open with the customer* line.
4. What only Luigi's Box can change, such as showing a product once instead of every variant: one
   line saying to ask Luigi's Box, not an open question for them.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| The feed ran before the mapping existed | It was created active. Fix the mapping, wait a minute, reset fingerprints and sync ([feed.md](references/feed.md) Step 6); a field whose type froze wrong needs Luigi's Box to re-type it — say so. |
| A price filter returns nothing, a price facet is a list of values, "sort by price" puts 9.90 before 10.00 | The price is text. A mapping conversion — [mapping.md](references/mapping.md). |
| Far fewer objects than records | Records without identity, or rejected — the run's counters and `error_message` ([feed.md](references/feed.md) Step 5). |
| Objects present, a field empty | The mapping's source key does not match the export — [verify.md](references/verify.md), *Two faults that look alike*. |
| A second catalog for the same site and language | Step 1 was skipped. Delete the twin before anything points at it; deleting a catalog deletes its channels and content. |
| Search returns nothing though the catalog is full | Not provisioned yet, or the request names another channel or surface — [verify.md](references/verify.md) Step 5. |
| The type counts stay empty, or short of the accepted records, after a `succeeded` feed run | Content was loaded before the catalog was ready (Step 1) and never reached search: resend as Step 6 says. |
| Provisioning runs for hours | Usually a large catalog — Step 8's table. |

More symptoms are in *Feed Troubleshooting*
(<https://docs.luigisbox.ai/indexing/feeds/troubleshooting/>).
