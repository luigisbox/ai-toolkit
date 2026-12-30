# Changelog

## 0.4.0

- `catalog`: create the search surface and the autocomplete panel with a request each, from a surface
  template, once the catalog exists. The API no longer creates them with the catalog and refuses
  `seed_surface_templates`, so earlier versions can no longer create a catalog with search. A catalog
  created without search can now get both later, without asking Luigi's Box.

## 0.3.0

- `luigisbox` 0.4.0 uses the signed-in user's zone token for API calls and the local
  search demo. `auth token` rejects `--scope` and `--resource`. If a script needs a
  restricted token, use a machine client with only the permissions it needs.
  Removing the flags gives the script all of your access in the zone.

## 0.2.0

- `access` ships `luigisbox` 0.3.0. One sign-in token works across the zone.
  Remove `--audience` and its value from scripts. The command now rejects that option.
  Use `--scope` to limit permissions and `--resource` with `--scope` to limit resources.

## 0.1.10

- `catalog`: ask the user's questions in one message before the mapping, say how long loading and
  provisioning take, and end with a short plain-words report: does search work, what to hand the
  storefront's developer (channel and surface, with the key and the browser quickstart or the
  backend quickstart), what only the user can fix. A product missing right after provisioning is
  searched again before it is reported.

## 0.1.9

- `catalog`: ask before writing to a catalog that already exists for the language, since someone
  else may have set it up. Parents in one feed and their variants in another are grouped in the product
  mapping instead of asking for an export without the parents; showing each group once is a search
  setting Luigi's Box turns on.

## 0.1.8

- Every skill works in any zone, `us1` as well as `eu1`: the examples say `<zone>` where they said
  `eu1`. `access` asks which Control Hub address the user opens, notes the answer so it is asked once,
  and confirms the zone before creating an organization in a list that came back empty.
- `luigisbox` 0.2.0: the `us1` sign-in client is built in; without `--zone` or `$LBX_ZONE` it uses the
  one zone this computer is signed in to, and stops when there are none or several, `auth check`
  included, which assumed `eu1` before; `luigisbox auth zone` prints the zone it would use.

## 0.1.7

- `catalog`: create the search surface with the catalog when the shop has search; a catalog without
  search skips verification's search step; never call the Control Hub's own search.

## 0.1.6

- `access` and `catalog`: every create and the read that decides it have a time limit. After a
  timed-out create, look for what it made before trying again, reading every page, and stop if that
  read does not answer; a catalog status read that times out decides nothing.

## 0.1.5

- `catalog` gets the storefront's publishable key with your sign-in, reusing or updating an existing
  key before creating one.

## 0.1.4

- `access` lists the permissions for channel analytics and the autocomplete popup.

## 0.1.3

- `access`: create the organization when the user has none.
- `catalog`: provision the catalog yourself and follow the run, never re-provisioning a provisioned
  catalog; check types, field types and counts before provisioning, which rejected source records do
  not hold up; create the autocomplete panel with the catalog when the shop has search.
- Every skill: the zone is `eu1` unless the account says otherwise, and every example passes it; a
  `403` sends the user to their organization's admin; mapping fixes are yours to make, not a
  contact's.

## 0.1.2

- `catalog`: spot a feed run that read nothing, and delete the objects a misspelt `catalog_type` left
  behind; wait a minute after a mapping change before resending; know that two feeds sharing ids
  delete each other's objects, that a second mapping for a type rejects that type's Content API
  pushes, and that an unchanged Content API object is skipped for up to 7 days after its last stored
  push; and find the rest in *Feed Troubleshooting*.

## 0.1.1

- `business-rules`: keep products out of recommendations with one ban rule, leaving search alone.

## 0.1.0 — unreleased

- `access`: sign in with `luigisbox`, a token per call, pre-authorized tokens for content indexing and
  discovery, and what each 401, 403 and 404 means.
- `catalog`: create a catalog, load it by feed or Content API, map fields, verify what arrived, add the
  storefront's channel, and wait for provisioning.
- `luigisbox`: ships inside the `access` skill, built for macOS, Linux and Windows, with nothing to
  install. `luigisbox auth` signs in and mints tokens — pre-authorized ones with `--scope` and
  `--resource`, the `eu1` sign-in client built in, parallel calls sharing one session safely — and
  `luigisbox auth check` says whether a sign-in can complete here. `luigisbox feed parse`, `audit` and
  `missing` audit a feed, every item; `missing` now follows sitemap indexes.
