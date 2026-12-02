# Worked example — one XML export, every decision

An invented example, shaped like the exports this skill meets: an outdoor-gear shop's product
export served by a feed aggregator, 2,480 records. Every name and number below is made up. Read it
alongside [feed](feed.md) and [mapping](mapping.md) — the point is
how each observation about the file turns into a configuration field, a mapping rule, or a question
for the customer.

## What the file looks like

Root `<products>`, one `<product>` per record, so `format: "xml"` and `item_tag: "product"`. One
record carries roughly forty-five tags:

```
availability badges brand care_instructions categories colour colour_name condition currency
current_price description fit gallery gender gtin image_large image_medium image_small image_url
is_published item_group_id list_price long_description manufacturer material mpn parent_sku
price price_incl_vat product_url rating rating_count record_id season size size_system sku
specs stock_state target_group title variant_label video_url warranty_years weight_g
```

## Identity

`<record_id>rec-004417</record_id>`. The feed's fallback chain looks for a field called `identity`,
then `url` — so leaving `identity_field` unset here would quietly key every object by
`product_url`, which changes whenever the shop renames a product. Set it explicitly.

Counted before trusting it, along with the alternatives:

| Field | Distinct | Blank |
| --- | --- | --- |
| `record_id` | 2480 / 2480 | 0 |
| `sku` | 2431 | 12 |
| `mpn` | 2077 | 340 |
| `gtin` | 2196 | 271 |

`record_id` is the only one both unique and always present. `gtin` blank on a tenth of the catalog
is exactly the trap the count exists to catch: those 271 records would have been dropped, and every
run would have carried a non-zero `items_no_identity`. `sku` looks like the natural choice and is
not — duplicated on a few dozen records and blank on twelve.

## Variants — the export is lossy, and that is a question, not a setting

The record looks like it groups: `item_group_id` and `parent_sku` both hold `grp-1180` while
`record_id` is `rec-004417`, and there is a `variant_label` reading *"Colour: Slate / Size: M"*.
Setting `group_id_field: "item_group_id"` is the obvious move.

It is also wrong. Counting first:

```
record_id       distinct=2480   records=2480
item_group_id   distinct=2480   records=2480
parent_sku      distinct=2480   records=2480
```

**Every candidate key is 1:1 with the record.** Every "group" would hold exactly one item, which is
the standalone-product case, where the grouping fields are best left unconfigured.

Then the site, because the file only says what it exports. A product page has *Colour* and *Size*
selectors — so **the shop sells variants and this export does not carry them**: one representative
record per product page, colour and size flattened into that record's own `colour` / `size` values.

No configuration recovers that. Raise it before the first run: a shopper filtering by size cannot
be served from this data, and the fix is a different export, not a mapping. Until then, leave
`group_id_field` unset and write the finding in the notes file.

## Twins — leave them alone

| Twins | Value in the sample record |
| --- | --- |
| `brand`, `manufacturer` | `Ridgeline` |
| `price`, `price_incl_vat`, `current_price` | `129.95` |
| `gender`, `target_group` | `Women` |
| `colour`, `colour_name` | `Slate` |

Which twin is authoritative is not this stage's decision. Map one where a canonical target genuinely
needs it, and let the others pass through under their own names — they cost nothing, and a twin
that agrees today may diverge later. The one hard rule: **never map two twins into the same
target**, because whichever rule runs last wins, silently.

## Repeated and packed values

`<categories>` appears up to a dozen times per record, each a `>`-delimited path arriving
XML-escaped:

```xml
<categories>clothing &gt; jackets &gt; rain jackets</categories>
<categories>women &gt; outerwear</categories>
```

Not the problem it looks like. `&gt;` is XML escaping; the parser decodes it before the mapping runs,
and a dry run returns `clothing > jackets > rain jackets` already decoded. `decode_html_entities`
here would do nothing.

The real problem is **shape**. Most records carry several `<categories>` elements and parse to a
list; a minority carry exactly one and parse to a scalar. The catalog fixes the field's type from
the first value it receives and rejects the other shape — on the first real run, the run still
reads `succeeded`, and its `error_message` says something like:

```
203 of 2480 items rejected; top reasons: Type conflict for field 'categories':
existing type is 'array<string>', but got value of type 'string'
```

`to_array` fixes it, from the `|<` position so it sees the whole value rather than each element:

```json
{ "categories": "|< to_array" }
```

Both shapes then normalise to a flat list, and a resend with fingerprints reset is accepted in
full.

`gallery` is one string of a dozen or so URLs separated by `, `, while `image_url` and
`image_small/medium/large` are single URLs to the same file at different sizes — the sizes are
redundant, the gallery needs splitting:

```json
{ "gallery": "images | split_by_separator(',') | strip_all_parameters" }
```

`specs` is a nested `spec` / `name` / `value` list rather than flat fields:

```xml
<specs><spec><name>Waterproof rating</name><value>20000</value></spec></specs>
```

That is what `to_kv` is for. A dotted path (`specs.spec.value`) reaches into nested objects but is
the wrong tool here — the list is variable-length, so a fixed path only ever sees one entry. And if
a spec value should be a number, cast it in a rule *after* the `to_kv` one: rules run in order.

## Empty elements need no rules

`video_url`, `rating`, `rating_count`, `warranty_years` and `season` are `<tag></tag>` on the sample
record. An empty element arrives as no value at all, so a rule mapping one away is dead weight —
confirm it on a dry run with a record where the tag is empty.

## Types — every scalar in an XML file is text

`price`, `list_price`, `weight_g` and `stock_state` all arrive as strings. Left alone, the first
run types them as text for the catalog's lifetime: no range filter, no slider facet, sorting by
price alphabetical. Each one the integration will filter, facet or sort on gets a cast before the
feed is ever activated.

## The resulting feed configuration

`active: false` until the mapping is dry-run and attached. No `group_id_field`, per the variant
finding above.

```json
{
  "catalog_type": "product",
  "url": "https://feeds.example.com/<token>.xml",
  "active": false,
  "format": "xml",
  "item_tag": "product",
  "identity_field": "record_id"
}
```

`@id` should come out as `product/rec-004417` — the identity with the object type in front.
Confirm it on the first object you trace ([verify](verify.md) Step 4)
rather than assuming it. Nothing in the mapping should try to set it.

## Sketch of the mapping

Illustrative, not final: every rule goes through the dry run with a real record before it is saved.

```json
{
  "title":        "@title",
  "product_url":  "url",
  "image_url":    "| strip_all_parameters",
  "gallery":      "images | split_by_separator(',') | strip_all_parameters",
  "price":        "| to_f",
  "list_price":   "| to_f",
  "weight_g":     "| to_i",
  "categories":   "|< to_array",
  "specs.spec":   ". | to_kv('name', 'value')"
}
```

`manufacturer`, `price_incl_vat`, `current_price`, `target_group`, `colour_name` and
`image_small/medium/large` are deliberately absent — they pass through under their own names, which
is the honest outcome for fields nobody has decided about.

`is_published` (`yes` / `no`) and `stock_state` (`2`) are absent for a different reason: which one
gates whether an item is searchable, and what each value means, is a question for the customer. Ask it rather
than picking one — a wrong guess hides stock or publishes what should be hidden, and neither shows
up as an error.

## Still to ask

1. Variants: can the shop export one record per colour/size combination, with a shared group id
   and a primary flag?
2. `is_published` / `stock_state`: which gates searchability, and what does each `stock_state`
   value mean?
3. `badges` packs presentation into one string (`badge:Bestseller:#1a7f37`). Anything in there
   needed for search, or display-only?
4. `description` is a short plain-text summary and `long_description` is HTML prose. Which should
   feed searchable text?
