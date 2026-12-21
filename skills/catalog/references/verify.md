# Verify

A feed run that says `succeeded` and a push that says `202` are claims about delivery, not about
correctness. This skill reads the catalog back — what types it holds, what attributes each type
carries, what *type* each attribute has, what values are in it — and turns each finding into a
named fix. Run it after the first run of every feed, after every mapping change, and whenever a
filter, facet or sort behaves as if a field were text.

What the catalog holds and what a channel returns to a search can differ: the difference is either
a channel setting (visibility filter, attribute aliases, the fields a request asks for) or indexing
that has not caught up yet. Step 5 tells them apart.

Prerequisite: the user signed in with `luigisbox`, holding a grant to read the catalog's metadata —
[`access`](../../access/SKILL.md). Steps 1–3 use the `catalog` audience, Step 4 the `ledger`
one.

Source of truth for the contract: *Indexing → Catalog metadata* and *Object history* in the
Luigi's Box AI documentation (`https://docs.luigisbox.ai/indexing/catalog-metadata/`,
`https://docs.luigisbox.ai/indexing/object-history/`).

```bash
API=https://api.<zone>.luigisbox.ai
CAT='<catalog id>'      # lbc_…, from catalog Step 1
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience catalog)")
```

---

**When:** Steps 1–4 work as soon as content is loaded. Step 5 needs the catalog provisioned
([catalog Step 8](../SKILL.md#step-8--provision-then-verify-what-search-will-serve)).

## Step 1 — Which types arrived

```bash
curl -s "${H[@]}" "$API/catalog/v1/$CAT/types"
# → {"items": [{"name": "category", "object_count": …}, {"name": "product", "object_count": …}],
#    "page": 1, "size": 20, "total": 2}
```

Every type the catalog has received content for, with `object_count` — the objects of that type
indexed right now, across the whole catalog, variants counted individually. The page-level `total`
counts types, not objects. `name` is the `@type` value, and it is also the
`type` parameter a discovery request takes — so this list is exactly what search may ask for.

A type you expected and do not see **never arrived**. An empty list can also mean the catalog id
is wrong — this endpoint does not check it — so compare it with what
[`access` Step 4](../../access/SKILL.md#step-4--what-can-this-user-reach) lists first. Go to the feed's run history
([feed](feed.md) Step 5) — a failed run, or a run whose `error_message` says every
record was rejected.

## Step 2 — Attributes and their types (the step that matters)

```bash
curl -sG "${H[@]}" "$API/catalog/v1/$CAT/types/product/attributes" --data-urlencode 'size=100'
# → {"items": [{"name": "price", "type": {"shape": "number"}},
#              {"name": "categories", "type": {"shape": "array", "element": "string"}}, …]}
```

`name` is the attribute exactly as filters, sorts and `return_fields` will spell it — nested ones as
dot-paths (`params.color`). `shape` is `string`, `number`, `boolean`, `object` or `array`, with
`element` for arrays. `query=` narrows by substring on the name. A page holds at most 100; when
`total` is higher, read the next with `page=2`.

Run the whole sweep once and keep the output — it is the ground truth for everything built on the
catalog later:

```bash
for t in $(curl -s "${H[@]}" "$API/catalog/v1/$CAT/types" | grep -o '"name":"[^"]*"' | cut -d'"' -f4); do
  echo "== $t"
  curl -sG "${H[@]}" "$API/catalog/v1/$CAT/types/$t/attributes" --data-urlencode 'size=100' \
    | grep -o '"name":"[^"]*","type":{[^}]*}' | sed 's/"type"://'
done
```

**A field's type is not cosmetic.** It decides what the field can do downstream:

| Shape | You get | You do not get |
| --- | --- | --- |
| `number` | Range filters (`price < 50`), a range facet, numeric sorting | |
| `string` | Equality and membership filters, a terms facet | Range filters, numeric sorting |

So a `price` reported as `string` explains, on its own, why a range filter returns nothing, why the
price facet renders as a list of values, and why "sort by price" puts `9.90` before `10.00`: a data
fix, not an integration one.

Check, at minimum, every field the storefront will depend on: the price fields (`number`), the old
price (`number`), availability (`number` or `boolean`, and the same on every record), any field a
facet will use, and the identifier the storefront's analytics will reference. Write each one's shape
down.

**The type was fixed by the first value the field received**, and a later conflicting value is
rejected rather than coerced. The fix is at the [mapping](mapping.md) — add `| to_f` — then wait
a minute, reset the feed's fingerprints and sync so every record is resent. If the *stored* type is
the wrong one (a `price` frozen as `string` by an early run), the mapping fix alone cannot change
it: report the field and the type it should have, so Luigi's Box can re-type it.

## Step 3 — What values a field holds

```bash
curl -sG "${H[@]}" "$API/catalog/v1/$CAT/types/product/attribute-values" \
  --data-urlencode 'attribute_name=availability'
curl -sG "${H[@]}" "$API/catalog/v1/$CAT/types/product/attribute-values" \
  --data-urlencode 'attribute_name=brand' --data-urlencode 'size=100'
```

The distinct values present, most common first, typed to the attribute's shape. Four behaviours:

- `attribute_name` must be percent-encoded — `--data-urlencode` does it. Unencoded, a `+` arrives
  as a space and a `&` or `#` cuts the name short.
- At most **1,000** distinct values are considered, ranked by how many objects carry them; `total`
  is capped there.
- `query=` is a case-insensitive substring match, on text attributes only.
- A non-scalar attribute returns an empty page; an unknown one is `422`.

What it answers, in this order of frequency:

| Question | Read |
| --- | --- |
| What does availability actually say? | Its values. `1`/`0` is what a stock filter expects; `"in stock"`, `"available"`, `"True"` means a `translate` rule is missing — [mapping](mapping.md). |
| Is this field a facet candidate? | `total`. A few dozen values is a facet; a few thousand is a search field; one value is nothing. |
| Is the identifier the site uses in this catalog? | `…/attribute-values?attribute_name=<field>&query=<a product id the site's pages carry>`. If it is not there under any field, say so now — no analytics event will ever resolve. |
| Are there placeholder values? | `""`, `0`, `"N/A"` in a field's values are real values that will match filters and show in facets. A mapping cannot remove them; the source should omit them. |

## Step 4 — One object, end to end

Pick one product you can also find on the live site and read its timeline:

```bash
curl -sG -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience ledger)" \
  "$API/ledger/v1/catalogs/$CAT/objects/product/sku-1001/timeline" \
  --data-urlencode 'date_from=2026-09-01T00:00:00Z'
```

The identity sits in the path with its type prefix and slash, unescaped. Entries are newest first;
each is `acked` (applied, searchable) or `pending`, with `source_system` saying where it came from
(`feeds` for a feed run, `indexer` for a Content API call) and `payload` showing the change **as
received**. Compare that payload with the same record in the source file: it is a cheap way to see
what reached the catalog for a real record.

| You see | It means |
| --- | --- |
| Your change `acked` | It landed. |
| `pending` from seconds ago | Normal — and for a catalog's first load, normal for several minutes. From an hour ago: report it, with the `event_id`. |
| A full `update` from `feeds` above your `partial_update` | Two writers on one type; the feed reverted the API's change. One owner per type — [content-api](content-api.md). |
| A `delete` you did not send | The record fell out of a feed snapshot. Check the export. |

## Step 5 — The channel serves it

A catalog with no search surface (`lbs_search_default`) needs no search check: it ends at Step 4.

The catalog holding the object is necessary, not sufficient: search runs only once the catalog is
**provisioned** ([catalog Step 8](../SKILL.md#step-8--provision-then-verify-what-search-will-serve)),
and a channel is a view over the catalog with its own visibility filter and attribute aliases. Once
the catalog is `provisioned`, search the channel for the product from Step 4, allowing a minute or two
for indexing:

```bash
CHANNEL='<channel id>'   # lbn_…
curl -s -X POST "$API/discovery/v1/search?channel_id=$CHANNEL&surface_id=lbs_search_default" \
  -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience discovery --scope discovery:search:read --resource channel:$CHANNEL)" \
  -H 'X-Lbx-Visitor-Id: catalog-check' -H 'Content-Type: application/json' \
  -d '{"type": "product", "touchpoint": "serp", "query": "<the product's title>", "size": 5}'
```

| Catalog says | Channel says | Then |
| --- | --- | --- |
| Type present, object `acked` | Hit returned | Done. The catalog is ready for the storefront integration. |
| Type present, object `acked` | Other queries return hits, this one does not | Shortly after provisioning, results can lag: wait a few minutes and search again by its full title with a larger `size`, or by its code, since variants sharing a title can push it out of the first 5. Still missing: report the catalog id and the product's `@id` to Luigi's Box. |
| Type present, object `acked` | `total: 0` for everything, including an empty query | **Three causes, and the surface is the easiest to miss** — see below. |
| Type present, object `acked` | Hit returned, a field missing | The request did not ask for it in `return_fields`, or the field is `private:` and the token is a browser token. Not a data problem. |
| Type present, object `acked` | Hit returned, a field under another name | The channel's attribute aliases rename it (`price` → `price_at`). Write both names down. |
| Type absent | — | Step 1: it never arrived. |

### `total: 0` on a catalog you know is full

Rule the causes out in this order — the first three are cheap to check:

1. **The catalog is not provisioned yet.** Its `status` ([catalog Step 8](../SKILL.md#step-8--provision-then-verify-what-search-will-serve)).
2. **The channel is not bound to this catalog.** Compare the ids you hold.
3. **A visibility filter excludes everything.** Read the channel (`GET $API/platform/v1/channels/<lbn_…>`).
4. **The surface serves no object type.** Every query for every type then returns
   `200 {total: 0, hits: []}` — indistinguishable from an empty catalog. A surface's ranking
   configuration lives on its versions, which Luigi's Box authors; nothing you do to the feed or the
   mapping changes it. Report the catalog id, the surface id and its `default_version`.

```bash
curl -s -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" \
  "$API/platform/v1/catalogs/$CAT/surfaces"          # every surface on the catalog, with default_version
```

**Every search request names its surface.** A catalog created for search has `lbs_search_default`;
for any other surface, or a catalog that should serve search but lacks it, ask Luigi's Box
([catalog](../SKILL.md) Step 1). Every catalog also has `lbs_search_catalog_browser`, the Control
Hub's own lookup and debugging search: never call it, from a storefront or anywhere else. A surface
id the catalog does not have is a `422` (`Surface config not found: catalog=…, surface=…`), not an
empty `200` — so that answer at least tells a wrong id apart from cause 4. Write the right id down so the next session does not have to ask.

## Output

Append a `## Verified <date>` block to the notes file ([catalog Output](../SKILL.md#output)): the types
present with counts, the shape of every field the storefront will depend on, the availability values,
the object you traced with its `event_id`, and each gap with the step that fixes it.

---

## Two faults that look alike

**A count mismatch and a coverage gap are different faults.**

- *Fewer objects than the feed has records* is a **delivery** problem: `items_no_identity` on the
  run, records rejected in `error_message`, or a failed run — [feed](feed.md) Step 5.
- *Objects present but with a field empty or missing* is a **mapping** problem: the rule's source
  key does not match the export, or the field was empty at the source — [mapping](mapping.md).

Telling them apart is one comparison — the feed's record count against `object_count` from Step 1
(or `total` from a search for the empty query, which applies the channel's visibility on top) — and
it decides which skill you open next.

## What breaks

| Symptom | Almost always |
| --- | --- |
| `/types` returns an empty list right after a `succeeded` feed run | Indexing is asynchronous: wait a minute, then check `error_message` on the run. Still empty with every record accepted: the content arrived before the catalog was ready — [catalog](../SKILL.md#what-breaks), *What breaks*. |
| Every attribute is `string` | The source is XML or CSV, where every scalar is text, and the mapping has no conversions. Add them; wait a minute, then reset fingerprints and sync. The already-frozen fields need re-typing by Luigi's Box. |
| An attribute is present on `product` and "missing" | You are reading another type's attributes. Types have separate attribute lists. |
| `attribute-values` returns an empty page for a field you know has values | The field is an object or an array of objects — non-scalar, no pickable values. Address its members by dot-path instead. |
| `403` on `/types` while feeds are readable | Reading metadata is granted separately from reading feeds. [`access`](../../access/SKILL.md). |
