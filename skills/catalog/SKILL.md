---
name: catalog
description: >
  Set up a Luigi's Box AI catalog end to end — create the catalog for a language, get products,
  categories and brands into it by feed or by Content API push, map the source fields, check what
  actually arrived, add the storefront's channel, and get it provisioned so search can serve it.
  USE FOR: "set up Luigi's Box", "create a catalog", "import our product feed", "here is our feed
  URL", "push products over the API", "set up the mapping", "did the feed run", "the catalog is
  empty", "the price is text", "is the catalog ready for search", or any first setup of a
  Luigi's Box AI catalog.
---

# Catalog

A Luigi's Box AI catalog is one language's set of objects — products, categories, brands, articles —
with its own settings. This skill takes a customer from nothing to a catalog with correct content in
it that search can serve, in the order where each step's mistakes are cheapest to undo.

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
API=https://api.eu1.luigisbox.ai
```

---

## Step 1 — Find or create the catalog

Read what the user can reach first ([`access` Step 4](../access/SKILL.md#step-4--what-can-this-user-reach)).
**One catalog per language**: a shop in German and Czech is two catalogs, and a catalog that already
exists for the language is the one to use. Never create a twin.

The organization is created by Luigi's Box when the account is opened. Creating a catalog in it needs
`platform:catalog:create` on that organization:

```bash
curl -s -X POST -H "Authorization: Bearer $(luigisbox auth token --audience platform)" \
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

The response carries the catalog id (`lbc_…`). The catalog starts `not_provisioned` (Step 7) and
already has one search surface, `lbs_search_default`.

A `403` here means the account cannot create catalogs: ask Luigi's Box to create it, or to grant the
permission. Do not look for a way around it.

**Then wait five minutes before loading anything.** A new catalog takes a few minutes to get ready for
content. Anything loaded sooner never reaches search, and provisioning cannot add it later.

## Step 2 — Choose how content gets in, per object type

| | Feed | Content API |
| --- | --- | --- |
| What it is | A file the customer hosts; Luigi's Box fetches it about every minute when it changes | The customer's system pushes objects as they change |
| Fits | Any platform that can export a file — the usual first setup | A platform that can emit changes; prices and stock searchable in seconds |
| Procedure | [references/feed.md](references/feed.md) | [references/content-api.md](references/content-api.md) |

**One path per object type.** A feed run sends whole objects and overwrites what the API set, so a type
owned by both reverts every time the feed runs. Feeds of different types (products, categories,
brands) are independent, and **a catalog with only products has no category or brand to show** in
search or autocomplete — ask for those feeds now, not after launch.

## Step 3 — Read the source before configuring anything

Download the feed, or take a few real records from the customer's API, and settle from the data — not
from what anyone said it contains:

- **The identity field.** Stable, unique, present on every record. Count it: distinct values against
  records, and blanks. It becomes each object's `@id` for life — change it later and every object is
  new, every old one an orphan, and the history attached to the old ids is gone.
- **Variants.** Do records share a grouping value, and does the live site actually sell variants?
- **Fields that will need converting** — prices as text, a tag that is a list on some records and a
  scalar on others.

[references/feed.md](references/feed.md) Step 1 has the commands. For a full audit of every item —
products the site sells that the feed omits, filters empty for whole product types, values that are
wrong — run [references/feed-audit.md](references/feed-audit.md) now; it needs no token.

## Step 4 — Write and dry-run the mapping

The mapping renames and converts the customer's fields on the way in, so the export does not have to
change: [references/mapping.md](references/mapping.md). Dry-run it on real records, including the
awkward ones, and save it **before** the first record is indexed — the first value a field receives
fixes its type for the catalog.

## Step 5 — Load the content

- **Feed:** register it **inactive**, attach the mapping, then activate and trigger a sync —
  [references/feed.md](references/feed.md) Steps 3–5. An active feed runs within a minute of being
  created; with no mapping attached, that first run freezes the raw types.
- **Content API:** push one small batch first, check it, then the rest —
  [references/content-api.md](references/content-api.md).

## Step 6 — Check the load

A `succeeded` run and a `202` are claims about delivery, not correctness. Before provisioning, two
checks are possible, and both must pass:

- **The run's counters** — every record sent, none without identity, none rejected:
  [references/feed.md](references/feed.md) Step 5 (for the Content API, each response's
  `rejected_objects`).
- **One object end to end** — its history shows your change `acked`, under the `@id` you expect:
  [references/verify.md](references/verify.md) Step 4.

The catalog's types, field types and values cannot be read yet: they come from the search index that
provisioning creates, and before it the metadata endpoints answer with empty lists. They are Step 8.

## Step 7 — The storefront's channel, and provisioning

**A channel** is where search is served from — one per storefront, a view over the catalog. Create one
named after the storefront, unless one exists for it already (needs `platform:channel:create`):

```bash
curl -s -X POST -H "Authorization: Bearer $(luigisbox auth token --audience platform)" \
  -H 'Content-Type: application/json' "$API/platform/v1/channels" \
  -d '{"catalog_id": "<lbc_…>", "name": "shop.example.com"}'
```

Every call creates a new channel: after a timeout, list `GET $API/platform/v1/channels?catalog_id=<lbc_…>`
before retrying. A channel can rename fields per market (`attribute_aliases`) and hide objects
(`visibility_filter`); both are checked against the catalog's search index, so set them only after
Step 8.

**Provisioning** sets up search over what the catalog holds, and Luigi's Box does it. Once Step 6
passes, tell Luigi's Box the catalog is ready, then watch its `status`:

```bash
curl -s -H "Authorization: Bearer $(luigisbox auth token --audience platform)" "$API/platform/v1/catalogs/<lbc_…>"
```

`not_provisioned` → `provisioned`, and it stays `provisioned`. It is not the feeds' sync status.

## Step 8 — Verify what search will serve

Once the catalog is `provisioned`, read it back — the types and their counts, every field's type, the
values in the fields search will filter on, and the channel serving it:
[references/verify.md](references/verify.md) Steps 1–3 and 5. Do not report the catalog as set up
until this passes. A field with the wrong type is a [mapping](references/mapping.md) fix, a minute's
wait and a resend; the search index is refilled by the resend. On the Content API an unchanged object is
skipped for up to 7 days after its last stored push ([mapping](references/mapping.md), *Changing a mapping that exists*).

Then the catalog is ready for the storefront integration. A publishable key for the storefront —
bound to the channel and the origins it is served from — also comes from Luigi's Box.

## Output

Keep a notes file next to the work, appended as you go:

```markdown
## Catalog <lbc_…> — <name>, <language>
Organization <lbo_…> · channel <lbn_…> (<storefront>) · status <not_provisioned|provisioned>
Product feed: feed_id <id> · mapping_id <id> · identity_field <field> (<n>/<n> distinct, 0 blank)
Categories: feed_id <id> | none — asked <date> · Brands: …
Verified <date>: types and counts, field types, availability values, object traced (<@id>)
Open with the customer: <what only they can decide or fix>
```

Ids only — no token, no feed URL that carries a credential.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| The feed ran before the mapping existed | It was created active. Fix the mapping, wait a minute, reset fingerprints and sync ([feed.md](references/feed.md) Step 6); a field whose type froze wrong needs Luigi's Box to re-type it — say so. |
| A price filter returns nothing, a price facet is a list of values, "sort by price" puts 9.90 before 10.00 | The price is text. A mapping conversion — [mapping.md](references/mapping.md). |
| Far fewer objects than records | Records without identity, or rejected — the run's counters and `error_message` ([feed.md](references/feed.md) Step 5). |
| Objects present, a field empty | The mapping's source key does not match the export — [verify.md](references/verify.md), *Two faults that look alike*. |
| A second catalog for the same language | Step 1 was skipped. Delete the twin before anything points at it; deleting a catalog deletes its channels and content. |
| Search returns nothing though the catalog is full | Not provisioned yet, or the request names another channel or surface — [verify.md](references/verify.md) Step 5. |
| The catalog's types and attributes come back empty after a `succeeded` run | Not provisioned yet: they are read from the search index provisioning creates. Check the load with Step 6's two checks instead. |
| Provisioning runs for hours and never finishes | Content was loaded before the catalog was ready (Step 1). Ask Luigi's Box to check the catalog, and for the Content API to let unchanged objects through, then resend everything: [feed.md](references/feed.md) Step 6, *Forcing a full resend*; for the Content API, push every object again. |

More symptoms are in *Feed Troubleshooting*
(<https://docs.luigisbox.ai/indexing/feeds/troubleshooting/>).
