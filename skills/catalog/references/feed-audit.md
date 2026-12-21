# Feed audit

Reads your feeds — the files you host for Luigi's Box to fetch — and audits every item in them.
It needs the feed URLs and the site's origin, and nothing else: no search request, no token.
Search tells you what retrieval returned; this skill is about what the export contains, and it can
run before anything is live.

[verify](verify.md) answers *what did the catalog receive*. This answers *is the feed complete and
correct*, from all of it. A sample cannot answer that: a few hundred products missing from an export, a filter that is
fully covered on one product type and empty on another, or a color field that disagrees with the
variant name on a third of variants are invisible in three hits and obvious in all of them.

**A catalog is not only products.** Categories, brands and articles are separate objects, each from
its own feed, and a catalog with only a product feed has no category or brand to show in search
results or autocomplete, however good the product feed is. The feed types and their fields are
documented at <https://docs.luigisbox.ai/indexing/feeds/>.

---

## Ground rules

- **Count, then report counts.** "Some products have no specs" is not actionable; "90 of 1,200" is.
- **Verify before you claim.** A value that looks wrong is checked against the live product page,
  and the page wins. A field that looks absent is looked for under another name first.
- **Data you do not recognize is not junk.** A `[specs]Brand:Acme,Type:Trail` string in a
  description may be the attribute table the site renders. Check what the site does with it.
- **Report inconsistency, do not paper over it.** If a label is spelled four ways, report the
  spread with counts.
- **Separate mapping fixes from export fixes before writing the list.** A rename, a cast, a split
  or a merge is a mapping change (Step 5). Only what no mapping can produce goes to whoever
  maintains the export.

## Step 0 — Inputs

The URL of every feed registered for this catalog, and the site's origin. You host the feeds, so
you have the URLs; if you registered them over the feed management API
(<https://docs.luigisbox.ai/indexing/feed-management-api/>), `GET …/sources/feeds` lists them with
their `catalog_type`, `format`, `item_tag`, `identity_field` and `group_id_field`, and `feed parse`
can read that response directly.

**A feed URL is often a credential** — a URL with a token in it serves the whole catalog to anyone
holding it. The commands below mask it in their output; do the same in anything you write down.

The audit is three commands of `luigisbox`, the program that ships with the
[`access`](../../access/SKILL.md#step-1--run-luigisbox-and-check-this-machine) skill — nothing to
install, and no token: run it through that skill's launcher, as `luigisbox` is written below. Each
writes a JSON file in the current folder for the next: `feed parse` writes `items.json`, which `feed
missing` and `feed audit` read. `luigisbox feed --help` lists every option.

## Step 1 — Which feeds exist

List the feeds by object type. One product feed and nothing else means categories and brands are
not objects in the catalog: a visitor typing a category name gets products and never the category
page, and autocomplete can show no category or brand rows.

Size that gap from the product feed once it is parsed (Step 2): distinct category paths, distinct
brand values, how many brands carry a logo URL. Those numbers make the ask concrete — "a category
feed with these 400 paths, each with its URL and parent" rather than "a category feed". The
category and brand pages under <https://docs.luigisbox.ai/indexing/feeds/> give the shape.

If you have API access, also read each feed's `…/sync-status`: `items_no_identity` and
`items_rejected` above zero on its `last_run` are records that never reached the catalog, and a
`failed` or `partial` status means the catalog does not hold what the file holds.

## Step 2 — Download and parse every feed

```bash
luigisbox feed parse --url https://…/products.xml --item-tag item --identity-field id
luigisbox feed parse --config feeds.json                   # a feed management API response
luigisbox feed parse --url https://…/categories.xml --out categories.json
```

`feed parse` parses the file the way Luigi's Box does — XML attributes ignored, CDATA unwrapped,
empty elements dropped, repeated tags as lists, nested elements as objects, namespace prefixes
stripped — so the items you audit are the items that get ingested. It prints:

- **The identity check.** Items with no value in the identity field are skipped; items sharing a
  value overwrite each other and the last one wins. Both are export defects, and both are invisible
  after ingest because a skipped item is simply not there.
- **The field inventory** — every field with its coverage, value shapes and a sample. A field that
  is a scalar on some items and a list on others is rejected as a type conflict unless the mapping
  normalises it (`|< to_array`). Every XML and CSV value is text until the mapping casts it.

  **The inventory walks nested structures, and that is usually where the rejections are.** A parent
  can be a uniform object on every item while a child one level down is an object on some items and a
  list of objects on others — and it is the child that fails. Nested paths appear dotted (`parent.child`)
  and are listed only when their shapes disagree, so anything shown at a dotted path is already a finding.

**Fix a type conflict by renaming, not by normalising, once any of the catalog is written.** The first
sync fixes a field's type from the first value it received: when most items were accepted with the
child as an object and the rest rejected as lists, normalising everything to a list moves the conflict
onto the items that were fine. Map the list-shaped values into a **new, unused field name** in
[mapping](mapping.md) and leave the written one alone.

Compare the item count with what the catalog holds — the Control Hub's *Config → Catalogs* view, or
the catalog metadata endpoints (<https://docs.luigisbox.ai/indexing/catalog-metadata/>). A difference
is items that were skipped or rejected, and the feed's run history says why.

## Step 3 — What the site sells that the feed does not carry

```bash
luigisbox feed missing --site https://www.example.com     # → missing.json
```

It reads the site's sitemap, keeps the URLs shaped like the feed's own product URLs, and lists the
ones no item carries. It also lists the reverse — feed URLs the sitemap does not have — which is
usually unlisted or retired products still being exported.

Classify what is missing by reading the slugs; the classes that matter:

| Class | Why |
| --- | --- |
| Ordinary products | Cannot be found by search at all. This is the finding |
| Spare parts, consumables | Often excluded on purpose — confirm |
| Service and fee items | Usually correct to exclude |
| Duplicate pages (`-copy`, `-2`) | A site cleanup, not a feed fix |

The live check requests a sample and reads the price. Report the price with the example; a bare URL
list is not something anyone can act on. A page that 404s is not a feed defect.

## Step 4 — Audit the items

```bash
luigisbox feed audit --facets <the fields the integration will filter on>
```

It guesses the title, URL, category, price, image, group and variant fields from common feed
vocabularies and prints which it picked; pass them explicitly when it guesses wrong. Read the
sections in this order, because each one decides where the next one's fix lives:

| Section | What it means | Fix lives in |
| --- | --- | --- |
| For the mapping | Numbers as text, mixed scalar/list shapes, dates that are one sync stamp | The mapping — `to_f`, `\|< to_array`. A clustered date cannot sort "newest first"; that is an export ask only if a real date exists |
| One distinct value | Not a filter. A constant `availability` means the export is pre-filtered to in-stock or the field is unfilled — find out which | The export |
| Categorisation | Items with no category; items only in promotional paths (`Sale > …`) | The export |
| Coverage by category | A filter that carries nothing outside one product type | The export, scoped to the types where it is empty |
| Trapped in text | `Label: Value` runs inside descriptions — present, unfilterable | The export (Step 5) |
| Contradictions | A field disagreeing with the variant name it should match | The export, after checking the page |
| Variant grouping | Group ids equal to item count, groups without a primary, same-title clusters | The export, or the feed's `group_primary` settings; for parents and variants in two files, the mapping ([feed](feed.md#variants-check-the-site-not-just-the-feed)) |
| Value sanity | No title (rejected), zero prices, old price below price, no image, malformed URLs | The export |

Two sections need a hand check before they are reported. **Contradictions:** open a few of the
listed products on the live site; the heuristic's denominator is "variants whose name mentions this
field's vocabulary", so quote the count you verified, not the script's. **Trapped attributes:**
check whether the site renders that string as a spec table before calling it noise.

## Step 5 — Mapping fix or export fix

Do this before writing the list. The field mapping (<https://docs.luigisbox.ai/indexing/mapping/>)
runs on every record as it arrives and can rename, cast (`to_f`, `to_i`, `to_bool`, `to_date`),
substitute values (`translate`), split strings (`split_by_separator`), fill gaps (defaults),
normalise shapes (`|< to_array`) and turn nested name/value parameter lists into fields. Anything
on that list is a mapping change: dry-run it with the `/mappings/validate` endpoint and save it
([mapping.md](mapping.md)). It does not go in the export list.

What the mapping cannot do: parse a `Label:Value,Label:Value` string into fields, invent a value
that exists nowhere in the record (a real stock status, a creation date, a shared variant id), add
products the export omits, or correct a wrong value at the source. Those are export changes.

**Check your own product page before calling anything absent.** Open the page for a few affected
products. A gap the page has too is the catalog itself, not the feed, and it does not belong on
the list. Check them all when the set is small; sample and say so when it is not.

## Output

Two artifacts for two readers.

**1. Notes for the next agent** — append to the notes file ([catalog Output](../SKILL.md#output)):

```markdown
## Feed check (<date>)

Feeds: product (<n> items, <format>, identity `<field>`); category — none; brand — none.
Parsed <n> items; catalog holds <m> (<why they differ>). Sitemap: <p> product pages, <q> not in the feed.

### Mapping changes
- <field> → `<rule>`: <why>

### Export changes
1. <n> live product pages are not in the feed — <classes>, <one verified example with its price>
2. <field> is empty on <type>: <coverage row>
3. …

### Corrections to earlier notes
<what this pass proves an earlier sample got wrong>
```

**2. The export change list**, for whoever maintains the feed — your developers, your platform
vendor, your agency. Rules:

- **Section it by feed, with the feed's state in the heading** — *Product feed — 1,200 items*;
  *Category feed — does not exist*. Fixing rows in a feed that runs and producing a feed that does
  not are different jobs. Order by severity inside each section.
- **Label every item Critical, Major or Minor** by what it costs the shop: products that cannot be
  found; a filter, sort or commercial signal (stock, price) wrong or missing; one convenience
  unavailable. Severity is about cost, not about how many items are affected.
- **Every item carries three things:** how many products, what the visitor loses, what to change.
  "Prices arrive as text, so the price filter cannot be offered — we need decimal numbers."
- **Show the line to add, in the feed's own syntax**, wherever the ask is a field. Copy the
  conventions from the actual feed — element names, CDATA, separators — and name an element the
  mapping reads. An export that omits products has no line to add; skip it there.
- **Up to ten example products per item, linked to their pages.** Say the examples are arbitrary
  when the finding covers the whole catalog.
- **No method, no editorialising.** Not how you verified, not which finding worries you most. The
  number, the consequence, the change. Say what is not a regression when the site's own pages show
  the same gap.

## What this skill does not do

- It does not change the mapping. Findings go into the export list or the mapping-change notes.
- It does not judge search. What a query returns — including hits for a nonsense query — is a
  search configuration question and is not evidence about the feed.
- It does not replace [verify](verify.md), which reads what the indexed catalog holds. Run both when
  the feed and the catalog disagree.
