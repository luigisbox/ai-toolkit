# Content API

The other way in, and [the catalog skill](../SKILL.md)'s Step 5 when the customer pushes. Where a [feed](feed.md) is a full snapshot Luigi's Box fetches on a
schedule, the Content API is the customer's system pushing objects as they change: create, update a
few fields, delete. It is a complete way to run a catalog, not a supplement to a feed — a price
change is searchable in seconds instead of on the next fetch, and there is nothing to reconcile.

**Pick one path per object type.** A feed run sends the whole object and overwrites whatever the
API most recently set, so a product type owned by both is a product type whose price reverts every
time the feed runs. If the customer pushes, the API owns that type outright.

Prerequisite: the user signed in with `luigisbox`, and the catalog id — [`access`](../../access/SKILL.md).
The Content API accepts only a **pre-authorized** token, naming the permissions and the catalog when it
is minted; without them every call is a `404`. Writing and deleting are granted separately.

Source of truth for the contract: *Indexing → Content API* in the Luigi's Box AI documentation
(`https://docs.luigisbox.ai/indexing/content-api/`).

```bash
API=https://api.<zone>.luigisbox.ai
CAT='<catalog id>'      # lbc_…, from catalog Step 1
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience index --scope indexer:catalog:index \
      --scope indexer:catalog:delete --resource catalog:$CAT)" -H 'Content-Type: application/json')
```

---

## One path, three verbs

```text
POST   /index/v1/{catalog_id}/index/     upsert whole objects
PATCH  /index/v1/{catalog_id}/index/     change named fields
DELETE /index/v1/{catalog_id}/index/     remove objects
```

**The trailing slash is part of the path.** Without it the request does not route.

All three take `{"objects": [...]}` and answer with one status for the batch:

| Status | Means |
| --- | --- |
| `202` | Every object was accepted. |
| `207` | Some were accepted, some not — `rejected_objects` lists the ones that were not. **A `207` is a `2xx`**: `response.ok` passes on it, so read `rejected_objects` on every `2xx`. |
| `422` | Nothing was applied: the body was malformed, or every object was rejected. |
| `503` | Nothing wrong with the objects; part of the batch may have applied. Resend it unchanged after `Retry-After` seconds. |

Neither `202` nor `207` means *searchable*: indexing is asynchronous, so verification is its own
step (below).

### Upsert

`POST` sends complete objects. The stored object becomes **exactly** what you send — a field you
leave out is removed, not preserved.

```bash
curl -s -X POST "${H[@]}" "$API/index/v1/$CAT/index/" -d '{
  "objects": [{
    "@id": "product/sku-1001", "@type": "product", "@title": "Blue Cotton T-Shirt",
    "@category": ["category/shirts"], "@brand": "brand/northwear",
    "url": "https://example.com/products/blue-cotton-t-shirt",
    "image_url": "https://cdn.example.com/products/sku-1001.jpg",
    "price": 29.9, "list_price": 39.9, "availability": 1,
    "color": "blue", "size": "M", "private:margin": 8.4
  }]
}'
```

`@id`, `@type` and `@title` are required on an upsert (`@title` may come from the mapping), and
the prefix in `@id` must match `@type`. Everything else is optional: the registered `@` fields, the
customer's own attributes, `private:` fields. An attribute named `title` or `group_id` without the `@`
is stored as the customer's own attribute unless the mapping renames it.

### Partial update

`PATCH` changes the fields named and leaves the rest alone. It is what a price or stock update
should use — smaller, and it cannot accidentally drop attributes.

```bash
curl -s -X PATCH "${H[@]}" "$API/index/v1/$CAT/index/" -d '{
  "objects": [
    { "@id": "product/sku-1001", "@type": "product", "price": 24.9, "availability": 1 },
    { "@id": "product/sku-2087", "@type": "product", "availability": 0 }
  ]
}'
```

| You send | Result |
| --- | --- |
| A field with a value | Set |
| A field omitted | Unchanged |
| `"@group_id": null` | The product leaves its variant group |
| Only `@id` and `@type` | **`422`** — a partial update must name at least one field |

### Delete

```bash
curl -s -X DELETE "${H[@]}" "$API/index/v1/$CAT/index/" \
  -d '{"objects": [{ "@id": "product/sku-1001", "@type": "product" }]}'
```

Deleting an absent object is not an error. References do not cascade. **There is no undelete** —
re-sending recreates the object with its learned ranking signals reset to zero, so for a product
that may come back, prefer `availability: 0` over a delete.

## Mapping applies here too

Objects pushed here go through the same [mapping](mapping.md) as feed records, resolved by
`@type`, so the customer can push its own names and shapes and let the mapping rename and convert.
With no mapping for the type, objects are stored as sent; with more than one, every object of the type
is rejected with `mapping_failed`. After a mapping change, an unchanged object is skipped for up to 7 days after its last stored push —
[mapping](mapping.md), *Changing a mapping that exists*. Unlike a feed, there is no
`identity_field`: the payload must already carry `@id` and `@type`, or the mapping must produce them
(`"product_id": "@id | prefix('product/')"`).

## Batching, and what is rejected

Batch generously — one request with 500 changes beats 500 requests. A batch is checked in two
steps:

1. **The body, all-or-nothing.** An object with no `@id` or no `@type`, a partial update with no
   fields, a malformed `@title` / `@group_id` / `@group_primary` — the whole request is `422` and
   nothing is queued. `exception_details.validation_errors` carries a `loc` path with the object's
   index.
2. **Each object on its own.** The rest are rejected individually and the batch still lands: `207`
   with `rejected_objects`, each with an `index` into what you sent, a `code` and a `message`.
   Switch on `code` — it is stable; the message is for people.

| Cause | `code` |
| --- | --- |
| `@id` not `<type>/<value>`; prefix not matching `@type` (`item/123` as a `product`) | `id_invalid`, `id_type_mismatch` |
| No `@title` after mapping, on an upsert | `title_missing` |
| An unrecognized `@` field | `reserved_field_unknown` |
| A namespace Luigi's Box owns (`lbx:`), or an unregistered prefix (`size:eu`) | `namespace_forbidden`, `namespace_unknown` |
| **A value whose type conflicts with the field's established type** | `field_type_conflict` |
| Something wrong on Luigi's Box's side, nothing wrong with the object | `internal_error` — resend unchanged, later |

Every code is in the documentation's *What gets rejected* table. Field types are checked only once
nothing else is wrong with the object, so fixing one rejection can reveal a type conflict.

`field_type_conflict` is the one to prevent. The first value a field ever receives fixes its type for
the catalog: `price: 29.9` makes it numeric, and a later `"29.90"` is rejected rather than
coerced. Send consistent types from the first object, and read what the catalog believes with
[verify](verify.md) after the first batch.

Send batches for one catalog in order. Two updates to the same object in flight concurrently apply
in either order.

## Confirming it landed

Because an accepted object is not yet a searchable one, verification is its own step, and it is
not optional during setup:

1. **The object's timeline** — `GET /ledger/v1/catalogs/{catalog_id}/objects/product/sku-1001/timeline`
   with a token for the `ledger` audience (`luigisbox auth token --zone <zone> --audience ledger`). Every change received
   for that object, newest first, each
   `acked` (applied) or `pending`. `pending` on a change from seconds ago is normal; from an hour
   ago, report it. Your pushes show `source_system: indexer`; a later `update` from
   `source_system: feeds` sitting above your `partial_update` is the two-writers problem from the
   top of this skill.
2. **The catalog's metadata** — [verify](verify.md): is the type there,
   are the attributes there, are their shapes what you sent.
3. **A search** — once the catalog is provisioned, the channel search in [verify](verify.md) Step 5,
   or the storefront. Indexing is asynchronous; allow a minute before concluding anything.

## Output

Record in the notes file ([catalog Output](../SKILL.md#output)): that this catalog (or this type) is API-owned, the customer's
push cadence if you learned it, and the first object you verified end to end with its `event_id`.
Never the client secret.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| `404` on the endpoint | Trailing slash missing. A token for another audience is a `401` — read the body. |
| "It returned 2xx", and some objects never appear | The response was a `207` and they are in `rejected_objects` — a type conflict, most often. Read the response, not just the status class. |
| `202`, and the object still never appears | Read its timeline. No entry at all: the request you are looking at is not the one that carried it. |
| The price keeps reverting | A feed owns the same type. One writer per type. |
| `422` on a batch of 500 for one malformed object | The body check is all-or-nothing by design. Find it by `loc`, fix or drop it, resend the batch. |
| `503` | Resend the same batch after `Retry-After`; it is safe to resend unchanged. |
| A field you pushed is not in discovery responses | It is `private:` and the request used a browser token — correct behaviour. Or the request did not ask for it in `return_fields`. |
