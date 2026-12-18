---
name: business-rules
description: >
  Keep products out of a shop's recommendations with a ban rule — a category, a brand or any group
  the catalog can name — on every recommender at once, leaving search alone. USE FOR: "never
  recommend adult products", "don't show brand X in recommendations", "hide this category from
  'you may also like'", "keep gift cards out of cross-sell", or any product a shop never wants
  recommended.
---

# Keeping products out of recommendations

A ban rule removes the products it selects from what a shop serves. Scoped to recommendations, it
covers every recommender the catalog has, including ones added later, and leaves search results and
listing pages as they are. The autocomplete panel shown before the shopper types is a recommender, so
it loses these products too. The rule is a campaign in the Luigi's Box AI platform: the shop sees and
edits it in the Control Hub, under Config → Business Rules.

Prerequisites: the user signed in with `luigisbox` ([`access`](../access/SKILL.md)), the organization
and catalog ids, and a provisioned catalog with the storefront's channel ([`catalog`](../catalog/SKILL.md)). It needs
`platform:surface:read` on the catalog, `platform:campaign:read` and `platform:campaign:create` on the
organization, and `platform:campaign:write` to change a campaign. Fields, effects and every validation error are in the
documentation: *Authoring API* (<https://docs.luigisbox.ai/merchandising/business-rules/authoring-api/>)
and *Rules and effects* (<https://docs.luigisbox.ai/merchandising/business-rules/rules-and-effects/>).

```bash
API=https://api.<zone>.luigisbox.ai
ORG='<lbo_…>'
CAT='<lbc_…>'
```

## Step 1 — The catalog has recommenders

A rule scoped to recommendations is refused on a catalog that has none. List them:

```bash
curl -sG --connect-timeout 10 --max-time 60 "$API/platform/v1/catalogs/$CAT/surfaces" \
  -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" --data-urlencode 'size=100'
```

The recommenders are the `items` whose `intent` is `recommender`. None: nothing to keep products out
of yet. Come back once the catalog has a recommender.

## Step 2 — Name the products by a field they carry

Select by what the products are, not by a list of ids: a rule on a category keeps excluding the
products that join it later. Read the field on a few real products first — the catalog skill's
[verify reference](../catalog/references/verify.md), Steps 3 and 4 — since a value that matches no
product saves fine and bans nothing.

Then ask a recommender that needs no product or shopper history — popular products, or the
autocomplete popup — for those products only, and note that it returns some; if it returns none, try
another. The check in Step 5 repeats this request and expects none:

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST \
  "$API/discovery/v1/recommender?channel_id=<lbn_…>&surface_id=<recommender>" \
  -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience discovery --scope discovery:recommender:read --resource channel:<lbn_…>)" \
  -H 'Content-Type: application/json' -H 'X-Lbx-Visitor-Id: unidentified' \
  -d '{"type": "product", "size": 10, "filters": {"lbx:category_ids": {"in": ["category/<id>"]}}}'
```

The request is described in *Recommendations* (<https://docs.luigisbox.ai/discovery/recommendations/>);
use the same field and values as the condition.

| To keep out | Condition |
| --- | --- |
| A category, and its subcategories where categories name their parent | `{"field": "lbx:category_ids", "operator": "in", "value": ["category/<id>"]}` |
| A brand | `{"field": "@brand", "operator": "eq", "value": "brand/<id>"}`, or, where the catalog has no brand objects, the brand field the products carry |
| A group the shop marks itself (an adult flag, gift cards) | That field and value, as the products hold it |

Several groups are several conditions under one `"operator": "or"`.

## Step 3 — One campaign per catalog

Look for a live campaign that already keeps products out of this catalog's recommendations:

```bash
curl -sG --connect-timeout 10 --max-time 60 "$API/platform/v1/campaigns" -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" \
  --data-urlencode "organization_id=$ORG" --data-urlencode 'effect_type=ban' --data-urlencode 'size=100'
```

Reuse one only if its `effective_status` is `running`, its `catalog_ids` is exactly this catalog, its
`intents` exactly `["recommender"]`, and it has no `match` conditions, no `ends_at`, no
`catalog_tags`, no `channel_ids` and no `channel_tags` — anything else would apply the exclusion only
sometimes, or to another catalog too. Then Step 4 adds the
conditions to its rule instead of starting a second campaign.

## Step 4 — Confirm, then write it

The rule acts on the shop's live recommendations. Show the person the plan — the catalog, each
condition, new campaign or the one Step 3 found, that the autocomplete panel loses these products too
and search does not — and write only after a clear yes.

To extend Step 3's campaign, read it whole, edit its `rules` — every rule kept with its `id` — and
send the whole list back with `PATCH /platform/v1/campaigns/<lbm_…>`: a `rules` list replaces the
campaign's rules.

To create one, name the catalog in it, since a campaign's name must differ from the organization's
other live campaigns:

```bash
curl -s --connect-timeout 10 --max-time 60 -X POST "$API/platform/v1/campaigns" \
  -H "Authorization: Bearer $(luigisbox auth token --zone <zone> --audience platform)" -H 'Content-Type: application/json' -d '{
    "organization_id": "<lbo_…>",
    "name": "Never recommend — <catalog name>",
    "status": "active",
    "catalog_ids": ["<lbc_…>"],
    "intents": ["recommender"],
    "match": {"operator": "and", "conditions": []},
    "rules": [{
      "name": "Adult products",
      "record_match": {"operator": "or", "conditions": [
        {"field": "lbx:category_ids", "operator": "in", "value": ["category/<id>"]}
      ]},
      "effect": {"type": "ban"}
    }]
  }'
```

`201` returns the campaign's `lbm_…` id; the Control Hub opens it at
`https://hub.<zone>.luigisbox.ai/business-rules/<lbm_…>`.

## Step 5 — Check a recommender no longer shows them

Serving picks the rule up within a minute or two. Repeat Step 2's request: it now returns no products.
Some still there after a few minutes means the rule does not reach them — see *What breaks*.

## Output

```
Never recommend: campaign <lbm_…> (new | existing), catalog <lbc_…>, recommendations only
- <rule name>: <field> <operator> <value(s)> — checked on <n> products
- Control Hub: https://hub.<zone>.luigisbox.ai/business-rules/<lbm_…>
```

## What breaks

| Symptom | Almost always |
| --- | --- |
| `422` `catalog_without_targeted_intent` | The catalog has no recommender yet — Step 1. |
| `409` `campaign_name_taken` | A paused, scheduled or draft campaign Step 3 passed over has the name. Pick another name, or ask whether to bring that one back. |
| The rule saved, but recommendations still show the products | The value matches no product — Step 2 — or the request went to a recommender of another catalog. |
| Subcategories still show | The categories do not name their parent, so a category holds only its own products. Add each subcategory to the condition. |
| Search lost the products too | The campaign has no `intents`, or lists `search`: empty means every intent. |
| `403` on creating the campaign | The user is not an editor of the organization: ask the organization's admin for access. |
| `422` on a condition | An operator the field's type does not take, or a value of the wrong type — see the Authoring API page. |
