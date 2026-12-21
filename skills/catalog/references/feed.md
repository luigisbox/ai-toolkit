# Feed

Takes a feed URL to a catalog with content in it, through the catalog configuration API. Part of
[the catalog skill](../SKILL.md), Steps 3–5.

**There is no job to create or schedule.** In Luigi's Box AI an *active feed is the job*: every
registered feed with `active: true` is checked about every 60 seconds with a conditional `HEAD`, and
a changed file is downloaded, parsed and sent. "Create the feed job" therefore means *register the
feed*; "run it now" means *trigger a synchronization*; "see the status" means *read the feed's
status and its run history*. All three are below.

Prerequisite: the user signed in with `luigisbox`, and the catalog id — [`access`](../../access/SKILL.md).
The mapping the feed needs is [mapping](mapping.md), written in Step 4.

Source of truth for the contract: *Indexing → Feeds* and *Feed management API* in the Luigi's Box AI
documentation (`https://docs.luigisbox.ai/indexing/feeds/`,
`https://docs.luigisbox.ai/indexing/feed-management-api/`).

```bash
API=https://api.<zone>.luigisbox.ai
CAT='<catalog id>'      # lbc_…, from catalog Step 1
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience catalog)" -H 'Content-Type: application/json')
```

The token lasts minutes; re-evaluate that line after a `401`. `luigisbox` refreshes without a browser.

---

## Step 1 — Read the feed before you configure anything

Download it and look. Configure against what the file contains, not against what anyone said it
contains.

```bash
curl -sIL --max-time 30 "<feed-url>" | grep -iE '^(HTTP|etag|last-modified|content-encoding|content-type)'
curl -sL --max-time 300 "<feed-url>" -o /tmp/feed.xml      # .gz is fine — gunzip it
grep -c '<item>' /tmp/feed.xml                              # scale; use the real record tag
head -c 8000 /tmp/feed.xml                                  # the field names, one full record
```

What to find, because each one decides a configuration field or a mapping rule:

- **The record element** (XML), **the array path** (JSON), **the delimiter and header row** (CSV).
- **The identity field.** Stable, unique, present on every record. **Count it**: distinct values
  against record count, and blanks. A code that is empty on 5% of records is not an identity —
  those records are skipped on every run and never reach the catalog (`items_no_identity`,
  Step 5). Check the obvious alternatives too and write the table down; it is the single most
  useful paragraph in your notes.
- **Repeated elements** — the same tag several times in one record is a multi-value field. Check
  whether *every* record repeats it: a tag that appears once on some records and several times on
  others parses as a scalar on the former and a list on the latter, and the catalog rejects the
  minority shape. That is a mapping fix (`|< to_array`), and it is the most common first-run
  rejection there is.
- **Twins** — the same value under two names (`brand` and `manufacturer`, `price` and
  `price_incl_vat`). Leave
  them. Deciding which is authoritative is the customer's call, not yours; map one where a canonical
  target needs it and let the rest pass through under their own names. Never map two twins into the
  same target.
- **HTML in descriptions**, and separators — `>` in category paths, `,` in image lists.
- **`ETag` / `Last-Modified`.** Without either, the file is downloaded in full every minute. Raise
  it with the customer for anything large; it is a hosting fix, not a configuration one.

### Variants: check the site, not just the feed

A feed's grouping fields tell you what the export *contains*, not what the shop *sells*. Open a
product page on the live site and look for variant selectors.

| Site | Feed | Do |
| --- | --- | --- |
| No variants | — | Nothing. Leave `group_id_field` unset. |
| Variants | Several records share one grouping value | Set `group_id_field`, and settle which record is primary before the first run. |
| Variants | Every record has its own grouping value, and no other file lists the variants | **The export is lossy.** No configuration recovers variants that are not in the file. Raise it; the customer may need a different export. |

**Parents in one file, their variants in another.** The products file lists every product, a parent
with variants included, flagged (`has_variants`); the variants file names its parent by the products
file's `id` (`parent_id`) and marks one variant the default; the two files' ids never overlap.
Loaded as they are, each parent shows next to its own variants. Do not ask for an export without the
parents: group both files in the one product mapping both feeds use, in this order:

```json
{ "id": ["id", "@group_id"],
  "parent_id": ["parent_id", "@group_id"],
  "has_variants": ["has_variants",
    "@group_primary | to_bool | to_s | translate('True', 'false', 'False', 'true') | to_bool"],
  "is_default": ["is_default", "@group_primary | to_bool"] }
```

Every product starts as its own group. Only a variant has `parent_id`, and that later rule moves it
into its parent's group. It is the one place two rules write one field, so keep the order. A parent is
never the primary, a product without variants is the primary of its group of one, and the default
variant is its group's primary. The first `to_bool` reads every usual spelling of the flag (`1`/`0`,
`true`/`false`, `yes`/`no`, as text, number or JSON) and `translate` then swaps it. Every product row
must carry the flag in one of those spellings: an empty or other value leaves `@group_primary` unset.
A product row must not carry `parent_id` at all, not even empty: an empty value replaces its own
group. Dry-run a parent, a product without variants and a variant, and check `@group_id` and
`@group_primary` on each. Leave `group_id_field` unset on both feeds. An existing feed without it may
still group, so read its mapping before calling it ungrouped.
Showing each group once in results is a search setting, not a catalog one: ask Luigi's Box to
collapse variants on the shop's search (<https://docs.luigisbox.ai/discovery/variants/#collapsing-search-results>).

A field *named* `item_group_id` is not evidence of grouping. Count distinct values against records:
equal numbers mean every "group" holds one item, which is the standalone case, where the field is
best left unconfigured.

## Step 2 — The four settings, and the one you cannot cheaply undo

| Decision | Field | Notes |
| --- | --- | --- |
| Object type | `catalog_type` | `product`, `category`, `brand` or `article`. One type per feed, one feed per file. |
| Format | `format` | `xml`, `json`, `json_lines`, `csv`. **Pin it.** Detection is a convenience, not a contract, and what it detected is remembered in the feed's `state`. |
| Record location | `item_tag` (XML), `json_path` (JSON, dotted), `csv_delimiter` + `csv_has_header` | Rejected if sent for another format — a useful check, not an obstacle. |
| Identity | `identity_field` | The source field that becomes `@id`. Unset falls back to a field called `identity`, then `url`. Set it explicitly even when the fallback would find it. |

**`identity_field` decides the object's `@id` for its whole life.** Change it later and every
record is a new object while every old one is an orphan, and the analytics history attached to the
old ids is gone. Pick what the customer guarantees stable and unique — a product code or a hash id,
never a display name.

How the value becomes `@id`: the documentation asks for type-prefixed source ids
(`product/sku-1001`) and says the mapping does not repair a missing prefix. Whatever the file
carries, **confirm what `@id` actually comes out as** on the first object you trace
([verify](verify.md) Step 4) before anything — analytics above all — is
built on it. A record whose identity field is empty produces no `@id` and is skipped, not rejected.

## Step 3 — Register the feed, inactive

```bash
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/sources/feeds" -d '{
  "catalog_type": "product",
  "url": "https://feeds.example.com/products.xml.gz",
  "active": false,
  "format": "xml",
  "item_tag": "item",
  "identity_field": "product_id"
}'
```

The response is the feed, with its `feed_id` (an integer) and `version`. Record both.

**`active` defaults to `true`, and an active feed runs within a minute of being created.** That
first run indexes whatever the mapping produces — and with no mapping attached yet, it indexes the
raw source fields under their raw names and types, and a field's first value **fixes its type for
the catalog**. A price that arrives as `"29.90"` on that accidental first run is text until Luigi's
Box re-types it. So register inactive, write and dry-run the mapping, attach it, and only then
activate. `active: false` costs nothing and keeps the first run clean.

Every field the request accepts:

| Field | Purpose |
| --- | --- |
| `url` | HTTPS, no interactive login. Blank or non-HTTP is a `422`. |
| `catalog_type` | The object type in this file. References may be ingested before the object they point at exists, so feeds do not depend on each other's order. |
| `format`, `item_tag`, `json_path`, `csv_delimiter`, `csv_has_header` | Step 2. |
| `identity_field` | Step 2. |
| `mapping_id` | The mapping from Step 4. Attach it here or later with a `PATCH`. |
| `group_id_field`, `group_primary_field` | Source fields copied to `@group_id` / `@group_primary`. The source fields stay too. Only once Step 1 confirmed the feed really groups. |
| `group_primary_attribute_name` | For a feed with no primary flag: the primary is the record whose named attribute equals the group id. Mutually exclusive with `group_primary_field`. If the feed carries no primary marker at all, **ask** — a derivation that resolves `false` on every record looks configured and is not. |
| `delete_threshold` | The share of the catalog a run may remove, `0.0`–`1.0`, default `0.3`. See *What breaks* before touching it. |
| `active` | Above. |
| `position` | Run order among the catalog's feeds of the same kind. |
| `transport_options` | Extra fetch options — an authentication header for a protected URL, say. Never a secret you were told to keep out of files. |

## Step 4 — Attach the mapping, then activate

Write and dry-run the mapping with [mapping](mapping.md). It gives you a `mapping_id`.
Then one `PATCH` does both jobs:

```bash
curl -s -i "${H[@]}" "$API/catalog/v1/$CAT/sources/feeds/<feed_id>"      # read: the ETag header is the version, "7"
curl -s -X PATCH "${H[@]}" -H 'If-Match: "<version>"' "$API/catalog/v1/$CAT/sources/feeds/<feed_id>" \
  -d '{"mapping_id": <mapping_id>, "active": true}'
```

Three things about writes here, all of which bite once:

- **Updates are `PATCH`.** A `PUT` is a bare `405` that does not mention the verb.
- **Every update and delete sends the `version` you last read in `If-Match`, in double quotes** —
  `If-Match: "7"`, from the feed's `version` or its `ETag`. Without it the answer is `428`. A `412`
  means someone wrote in between: the response names the current version; re-read, re-apply, resend.
  Never guess the number.
- Omitted fields are unchanged; a field sent as `null` is cleared.

## Step 5 — Run it, and read what happened

The schedule will pick the feed up within a minute. To run it now:

```bash
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/sync"          # 202 → {"sync_id": "lbsy_…"}
```

This runs **every active feed on the catalog**, one after another, products last; the first feed
that fails stops the pass. It runs even when the files are unchanged. Then:

```bash
curl -s "${H[@]}" "$API/catalog/v1/$CAT/sync-runs?sync_id=<lbsy_…>"                # the runs this sync started
curl -s "${H[@]}" "$API/catalog/v1/$CAT/sources/feeds/<feed_id>/sync-status"       # the feed's latest outcome
curl -sG "${H[@]}" "$API/catalog/v1/$CAT/sources/feeds/<feed_id>/sync-runs" \
  --data-urlencode status=succeeded --data-urlencode status=partial --data-urlencode status=failed
```

`/sync-status` is the feed's newest run that did work (`last_run`) and its `status`; `processing:
true` means a run is in progress, and `last_run.detection` says what format and record element the
run found — compare it with what you pinned. `/sync-runs` is the history, newest first.

**Filter the history by `status`.** Every minute's check that finds the file unchanged is recorded as
a `skipped` run, so an unfiltered first page can be entirely `skipped` on a feed that has synced
many times — which reads, wrongly, as a feed that never ran.

### Reading a run

| `status` | `status_reason` | Means |
| --- | --- | --- |
| `running` | — | In progress. Poll; do not trigger another. |
| `succeeded` | — | Completed, and every item sent was accepted. |
| `partial` | — | Completed, but some items were rejected: `items_rejected` counts them and `error_message` names the most common reasons — almost always a [mapping](mapping.md) fix. |
| `skipped` | `not_modified` | The file has not changed. Healthy — a long run of these means the customer's `ETag` works. |
| `skipped` | `processing` | Another run of the feed was in progress. Harmless. |
| `failed` | one of the codes below | The run stopped; read `error_message` for the detail. |

Failure reasons come in two kinds, and only the first needs you:

| Fix on the customer's side | Recovers on its own |
| --- | --- |
| `auth_required`, `forbidden`, `not_found`, `http_4xx` — the URL | `rate_limited`, `timeout`, `stall`, `request_timeout` |
| `html_challenge` — an anti-bot page instead of the feed; the customer must allow Luigi's Box through | `http_500`, `http_502`, `http_503`, `http_504`, `http_5xx` |
| `tls_error` — the hosting | `dns_error`, `connection_refused`, `connect_timeout`, `read_timeout`, `transport_error` |
| `parse_error`, `no_items_parsed` — the file, or the wrong `format` / `item_tag` | `preempted`, `interrupted`, `abandoned` |
| `unparseable_threshold` — too many records unreadable | `internal_error` — on Luigi's Box's side; report it if it repeats |
| `delete_threshold` — the run would remove too much of the catalog | |
| `all_items_rejected` — every record failed validation; almost always the mapping | |

An unrecognised reason is a failure that needs nothing from you until it is documented. The full list
is in the documentation's *Run history*.

The counters on a run are the fastest read on data quality:

| Counter | Watch for |
| --- | --- |
| `items_scanned` | A sudden drop — fewer records in the file. A gap to `items_sent` + `items_skipped` + `items_no_identity` is records that could not be read as an item. |
| `items_sent` | A sudden drop between runs — an incomplete export |
| `items_skipped` | Unchanged records, not sent again. A sudden drop to zero means fingerprinting stopped recognising the records. |
| `items_no_identity` | **Anything non-zero.** Records with no value in `identity_field`: they never reach the catalog. |
| `items_rejected` | **Anything non-zero.** Records the catalog refused; `error_message` says why. |

A `succeeded` run is not yet a correct catalog. Go to [verify](verify.md) before telling anyone the
feed works: it reads the types, attributes and value shapes the run actually produced, and it is
where a `"price"` that arrived as text is caught.

## Step 6 — Changing things later

| You want to | Do | Then |
| --- | --- | --- |
| Change the mapping | [mapping](mapping.md) | Wait a minute, then **reset fingerprints and sync** — see below. A mapping change alone reaches only records whose bytes change. |
| Point the feed at a new URL | `PATCH` `url` with `If-Match` | Reset fingerprints. The feed keeps its id and its fingerprints, which now describe a different file. |
| Pause the feed | `PATCH` `active: false` with `If-Match` | Its history stays; nothing is deleted from the catalog. |
| Remove the feed | `DELETE …/sources/feeds/<feed_id>` with `If-Match` | This deactivates it. Its content stays in the catalog; removing that is a [Content API](content-api.md) delete. |

**Forcing a full resend.** Between runs Luigi's Box remembers which records it has already seen,
so an unchanged record is not re-sent. That is what makes a minute-by-minute check cheap, and it is
why a mapping change does not reshape records that did not change. After a mapping change, wait a
minute for it to apply. Then, to push everything through again, while no run of the feed is in
progress (`processing: false` in its `/sync-status`):

```bash
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/sources/feeds/<feed_id>/fingerprints/reset"
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/sync"
# or, for one sync without clearing the stored memory:
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/sync" -d '{"fingerprints": false}'
```

Either one is a full re-index of the feed's content. Deliberate, not routine.

## Output

Append to the notes file ([catalog Output](../SKILL.md#output)) as you go, not at the end:

```markdown
## Feed — product
feed_id <id> · mapping_id <id> · registered <date> · active since <date>
url <feed url, without any token> · xml · item_tag product · identity_field product_id
Identity check: product_id <n>/<n> distinct, 0 blank; gtin <k> blank (rejected as identity)
Variants: site sells colour/size; export has one record per product page — LOSSY, raised with the customer <date>
Latest run: #<run id> succeeded, items_sent <n>, items_skipped 0, items_no_identity 0, error_message null
Open with the customer: which of `is_published` / `availability` gates searchability
```

No secret, no token — ids only.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| The feed ran before the mapping existed | `active` was left at its default. Fix the mapping, wait a minute, then reset fingerprints and sync; a field whose type was frozen wrong needs Luigi's Box to re-type it — say so. |
| `failed` / `delete_threshold` on the first real run after a change | The run would have removed more than the threshold's share of the catalog. That is what a truncated export, a wrong `item_tag` or a wrong `identity_field` looks like. **Do not raise the threshold to push it through** — confirm the file is complete first. |
| `partial`, and `error_message` says records were rejected | Type conflict or a required field missing. The reasons are in the message; the fix is a mapping rule — [mapping](mapping.md) *What the ingest rejects*. |
| `succeeded`, `items_scanned` 0 | The settings match a file with no records — an empty export, or a file whose record element cannot be identified. Fix the file; or fix `item_tag` or `json_path` and trigger a sync — while the file's `ETag` or `Last-Modified` stays the same, scheduled runs skip it. |
| A second object type appears beside `product`, or every record is rejected for a missing title | A misspelt `catalog_type` (`products`). It is part of each object's id (`products/<id>`). `PATCH` the feed's `catalog_type` with `If-Match`, then reset its fingerprints and sync as in Step 6 — without the reset, the run counts every `products/…` object as removed and fails with `delete_threshold`. Objects already stored as `products` stay after the fix: delete every `products/<id>`, the feed's own ids, with a [Content API](content-api.md) delete, `"@type": "products"`. |
| `skipped` / `not_modified` although the file changed | The customer's `ETag` or `Last-Modified` does not change with the content. Hosting fix. |
| The second run re-sends everything | A first run that failed left nothing remembered. Normal once. |
| Two feeds of the same type, objects flickering between two versions or disappearing | Their identity sets overlap: whichever feed changed an object last overwrites the other's copy, and an object one feed drops is deleted though the other still lists it. Identity sets of same-type feeds must be disjoint — or merge the files. |
| The product feed shows no new runs while another feed on the catalog fails | Fix the failing feed first, then trigger a sync and read both feeds' history. |
| Category feed configured, `@category` on products never resolves | The product's reference must be the category's full `@id` — `category/shoes`, not `shoes`. A mapping rule: `"category_id": "+@category \| prefix('category/')"`. |

More symptoms are in *Feed Troubleshooting*
(<https://docs.luigisbox.ai/indexing/feeds/troubleshooting/>).

A [worked example](worked-example.md) walks one realistically shaped (invented) XML export through every step
above — the identity table, a lossy variant export, twins, and the scalar-or-list category field.
