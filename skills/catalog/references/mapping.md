# Mapping

The customer's data uses the customer's names — `name`, not `@title`; `price_with_vat` as a string, not
`price` as a number; `"in stock"`, not `1`. A **mapping** closes that gap: a small JSON document
saying which source field becomes which catalog field and what happens to the value on the way.
Nothing about the export has to change.

It applies to both ways in — a [feed](feed.md) and the [Content API](content-api.md)
are mapped the same way, per object type — and it is the fix for most of what
[verify](verify.md) finds wrong. What it cannot do is invent data that is
not in the source, and it cannot un-freeze a field whose type was fixed by an earlier run.

Prerequisite: the user signed in with `luigisbox` — [`access`](../../access/SKILL.md).

Source of truth for the contract: *Indexing → Field mapping* in the Luigi's Box AI documentation
(`https://docs.luigisbox.ai/indexing/mapping/`).

```bash
API=https://api.<zone>.luigisbox.ai
CAT='<catalog id>'      # lbc_…, from catalog Step 1
H=(-H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience catalog)" -H 'Content-Type: application/json')
```

---

## The model, in four rules

**1. Key = the field in the source. Value = the target spec.** A target spec is an optional target
name followed by any number of `|`-chained transforms.

```json
{ "name": "@title", "price_with_vat": "price | to_f", "stock": "availability | translate('in stock', 1, 'out of stock', 0) | to_i" }
```

**2. A rename moves the field.** `{"name": "@title"}` applied to `{"name": "Trail Runner 2"}` gives
`{"@title": "Trail Runner 2"}` — `name` is gone. To keep the original, list both targets:
`{"name": ["@title", "name"]}`. Fields the mapping does not mention pass through untouched, so a
mapping only names what it changes.

**3. Rules run in the order written, and each one sees the record as the previous one left it.**
So a rule can act on a key an earlier rule produced — and a rule that names a key which does not
exist *yet* silently does nothing. `"parameters.param": ". | to_kv('name', 'value')"` followed by
`"Weight": "| to_f"` works; reversed, the cast runs before `Weight` exists and the field keeps the
type the source gave it.

**4. For a feed, `@id` and `@type` are not the mapping's job.** Identity comes from the feed's
`identity_field` and type from its `catalog_type`; do not write rules targeting them. Rules targeting
`@id` belong to Content API pushes whose payload carries a bare key
(`"product_id": "@id | prefix('product/')"`).

## Syntax

| Form | Meaning |
| --- | --- |
| `"src": "target"` | Rename |
| `"src": "target \| to_f"` | Rename and transform; transforms chain left to right |
| `"src": "\| to_f"` | **No target name** — transform in place |
| `"src": ["src", "other \| to_f"]` | Fan one source out to several targets; include the source's own name to keep it |
| `"a.b.c": "target"` | Dotted path reaches into a nested object |
| `"custom_*": "\\1"` | Wildcard; `\1` inserts what `*` matched — `custom_color` → `color` |
| `"src": "+target"` | **Append** to a list target instead of replacing it |
| `"params": "."` | Spread an object's keys into the record itself |
| `"params.param": ". \| to_kv('name', 'value')"` | Turn a list of `{name, value}` pairs into real attributes |
| `"src": "target \| min(@other)"` | An argument starting with `@` reads another field of the same record; absent → the transform is skipped |
| `"src": "target \|< to_array"` | `\|<` transforms run on the **whole value**, not per element — below |
| `"@defaults": {"currency": "EUR"}` | Not a rule: filled in **before** the rules, only where the record lacks the field. Values may be `@other_field`. |

### `|` is per element, `|<` is whole value

When the value is a **list**, a `|` transform runs on each element. Only transforms after `|<` see
the list itself. The naming suggests the opposite, and the consequence decides the most common
repair there is: a source tag that is repeated on most records and single on some parses as a list
on the former and a scalar on the latter, and the catalog rejects the minority shape.

| Spec | scalar `"a"` | list `["a","b"]` |
| --- | --- | --- |
| `"\| to_array"` | `["a"]` ✅ | `[["a"],["b"]]` ❌ nested |
| `"\|< to_array"` | `["a"]` ✅ | `["a","b"]` ✅ |

Dry-run any list-valued field against **both** shapes before saving. The nested result parses fine
and fails only at ingest.

### Transforms

**Type conversion** — the ones that matter most, because a field's first value fixes its type for
the catalog, and a text price can never be range-filtered:

| Transform | Effect |
| --- | --- |
| `to_f` | Number. `0.0` when missing or unparseable — so a source field that is *sometimes* empty becomes a real `0.0`; consider `@defaults` or leaving the field out instead |
| `to_i` | Whole number, truncating. `0` on failure |
| `to_s` | Text. Empty string for a missing value |
| `to_bool` | `true`/`false` from `1`/`0`, `yes`/`no`, `y`/`n`, `t`/`f`, `true`/`false` |
| `to_date` / `to_time` | ISO date `YYYY-MM-DD` / ISO 8601 timestamp |
| `json_parse` | Parse a JSON string into structure |

**Text**: `replace('find', 'with')`, `prefix('text')`, `append('text')`, `capitalize`,
`split_by_separator('/')` (splits and trims), `decode_html_entities` (decodes entities **and strips
tags**), `strip_all_parameters` (drops a URL's query string),
`translate('a', 1, 'b', 2)` (lookup table; unmatched values pass through unchanged).

**Lists**: `to_array`, `first`, `last`, `drop_last`, `flatten`, `uniq`, `unpack_array` (a one-element
list to its value), `values` (a nested object's values as a list).

**Numbers**: `min` / `max`, optionally against another value (`min(@list_price)`).

**Structure**: `to_kv(name_field, value_field)` — from a list of `{name, value}` objects to
`{name: value}` attributes, used with the `.` target.

Two of these are worth a second look before you reach for them:

- `decode_html_entities` is for **double-encoded** values. `&gt;` in an XML feed is XML escaping,
  decoded by the parser before the mapping runs; the transform is a no-op there.
- `translate` for availability: `"availability": "| translate('in stock', 1, 'out of stock', 0) | to_i"`.
  Any value you did not list passes through as text — and types the field as text if it arrives
  first. List every value the source uses; the distinct-values endpoint ([verify](verify.md) Step 3)
  tells you which those are once something is indexed, and a `grep -o` over the file tells you before.

### What the target names should be

Three registered slots are required on every object — `@id`, `@type`, `@title` — and a handful
more exist: `@category` and `@brand` (typed references, `category/shoes`, `brand/northwear`),
`@parent` (a category's immediate parent), `@group_id` and `@group_primary` (variants). Nothing else
may start with `@`; an unknown `@` field is rejected.

Before the first import, map products to `@category` and `@brand` and child categories to
`@parent` where those links exist, so category and brand pages can find their products.

Everything else is the customer's own attribute under the customer's own name. There is no schema to
fit and no list to map onto — `color`, `sleeve_length`, `heel_height` are all fine as they are. What
matters more than the name:

- **Consistent types** across records, which is what the conversions above are for.
- **`private:` for anything the browser must not see** — margin, supplier codes. `private:margin`
  is readable by server-side tokens only. It is the only prefix you may write to; `lbx:` and every
  other prefixed name is rejected at ingest, and so is an unregistered one like `size:eu`.
- **Colon-free names for anything a facet will use.** A name with a colon reads as a namespace.

The storefront integration will read whatever names come out here, so choose them as names people
will keep using.

## Dry-run before saving

`/validate` applies a mapping to one sample record and returns the result. Nothing is stored.

```bash
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/mappings/validate" -d '{
  "mapping": { "name": "@title", "price_with_vat": "price | to_f", "categories": "|< to_array" },
  "sample":  { "product_id": "sku-1001", "name": "Blue Cotton T-Shirt", "price_with_vat": "29.90", "categories": "shirts" }
}'
# → {"result": {"product_id": "sku-1001", "@title": "Blue Cotton T-Shirt", "price": 29.9, "categories": ["shirts"]}}
```

**Take the sample from the real file** — one record, copied verbatim, then a second one that
differs in the way the export is awkward (the scalar-not-list case, the discounted product, the
record with an empty field). A mapping that works on a hand-written example and fails on the export
usually differs in exactly the way the export is awkward.

A malformed rule is a `422` with the parser's message. A rule whose source key the sample does not
have is **not** an error — it silently does nothing, and that is the failure mode the dry run
exists to catch. Read the returned `result` field by field against what you intended.

**A green `/validate` is not proof the mapping will save.** `POST /mappings` is stricter than
`/validate`, and the two disagree on escaping. A pipe as a separator is the case to watch:
`|` is the transform-chain delimiter, so it has to be escaped as `'\\|'`, and
`split_by_separator('\|')` — the form that looks right — is **accepted by `/validate`, which
returns the field unsplit**, and **rejected by `POST /mappings`**. So the dry run reports success
for a rule that does nothing and then cannot be saved.

Which means the dry run's real question is not "did it return 200" but **"is every field in
`result` the value I intended"**. Check the separator case by looking at the value, not the status.

## Save it, attach it

```bash
curl -s -X POST "${H[@]}" "$API/catalog/v1/$CAT/mappings" \
  -d '{"catalog_type": "product", "mapping": { … }}'                      # → mapping_id, version
```

Then attach it to the feed (`PATCH …/sources/feeds/<feed_id>` with `mapping_id`, sending the
feed's version in `If-Match` — [feed](feed.md) Step 4). Attach it explicitly, and keep **one
mapping per object type**: Content API pushes are resolved by type, so a second mapping for the
same type is an ambiguity, not a variant.

## Changing a mapping that exists

`PATCH …/mappings/<mapping_id>` **replaces the whole `mapping` object**. Send only the rule you
changed and every other rule is deleted. So:

1. `GET …/mappings` — the `mapping_id` for the type, the current `mapping`, and its `version`
   (also the `ETag` of `GET …/mappings/<mapping_id>`).
2. Edit the object you got back. Keep every existing rule.
3. `POST …/mappings/validate` with the **complete** object and a sample that reproduces the case
   you are fixing.
4. `PATCH …/mappings/<mapping_id>` with `{"mapping": <whole object>}` and the version from step 1
   in `If-Match`, in double quotes — `-H 'If-Match: "3"'`. Without it the answer is `428`; a `412`
   means someone wrote in between: re-read, re-apply, resend.
5. Wait a minute — a mapping change takes that long to apply — then **reset the feed's fingerprints
   and sync** ([feed](feed.md) Step 6). A mapping change reaches only records whose source bytes
   change; without the reset, the records you are fixing are skipped as unchanged.

For a Content API catalog there is nothing to reset — the change applies to pushes sent a minute or
more after it. An object pushed again unchanged within 7 days of the last push that was stored is
skipped, though still answered as accepted, so it takes the new shape once its content changes or
those 7 days have passed. To reshape it sooner, ask Luigi's Box.

## What the ingest rejects

Rejections are **per record**, and a feed run with rejections still reads `succeeded` — the
reasons are in the run's `error_message`; a Content API push lists them per object with a stable
`code` (see the *What gets rejected* table in the Content API documentation). Each maps to a rule.
Message wording can change; the codes are the contract:

| `code` / message | Cause | Rule |
| --- | --- | --- |
| `title_missing` | Nothing maps to the title, or it is blank | `"name": "@title"` |
| `field_type_conflict` — `Type conflict for field 'price': existing type is …, but got value of type 'string'` | The source is inconsistent, or a bad first run typed the field | `"price": "\| to_f"` — and if the *stored* type is the wrong one, Luigi's Box has to re-type it; say so |
| `field_type_conflict` — `… existing type is 'array<string>', but got value of type 'string'` | Scalar on some records, list on others | `"field": "\|< to_array"` |
| `array_mixed_types` | `[38, 38.5]` — the list mixes whole and decimal numbers | `"sizes": "\| to_f"` (per element) |
| `namespace_forbidden` | A source field named like a Luigi's Box field (`lbx:…`) | Rename or drop it |
| `reserved_field_unknown` | A source field starting with `@` that is not a registered slot | Rename it |
| `id_invalid` / `id_type_mismatch` | Content API push with a bare or wrongly typed identity | `"product_id": "@id \| prefix('product/')"` |

**The type is fixed by the first value the field ever receives.** That is why the dry run and an
inactive first registration exist. After a bad first run, fixing the mapping and resending is not
enough on its own for the frozen field — it needs re-typing by Luigi's Box. Name the field and the
type you want in your report; do not keep resending and hoping.

## Output

Record in the notes file ([catalog Output](../SKILL.md#output)): the `mapping_id` per type, its `version`, the mapping itself
(it is small and it is the thing the next session will need to read), and every field you left
unmapped **on purpose** with the reason — a twin nobody has decided on, a flag whose meaning is a
question for the customer. A future agent should be able to tell a deliberate pass-through from an oversight.

---

## What breaks

| Symptom | Almost always |
| --- | --- |
| The rule parses, the dry run returns the record unchanged | The source key is spelled differently — case, a locale suffix, a dotted path into a wrapper element. Read the sample's actual keys. |
| A `|< to_array` field comes back nested on some records | It was `|`, not `|<`. |
| After a `PATCH`, half the mapping is gone | The `PATCH` replaced the object with what you sent. Restore from step 1's `GET` output. |
| The mapping was changed, the catalog did not | Fingerprints were not reset. Or the feed is inactive. Or the reset and sync ran within a minute of the change; repeat them. On the Content API: the objects were pushed unchanged within 7 days, so they were skipped — see above. |
| A default in `@defaults` never appears | The record already carries the field, possibly as an empty string in a JSON feed. Defaults never overwrite. |
| `to_f` produced `0.0` on products with no price | It does that: a value that is present but empty or `null` converts to `0.0`. Dry-run a record with the field empty to see what your source produces. Leave the field out for those records at the source, or accept `0.0` and know it will match `price < 1`. |
| Two rules target the same field, the wrong one wins | The last rule to run wins. Never map two sources into one target. |
