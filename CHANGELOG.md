# Changelog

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
