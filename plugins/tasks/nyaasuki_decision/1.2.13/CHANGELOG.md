---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.13"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.13]

### Changed

- OpenRouter raised the price of `clef` (`cloudflare/clef`) from $0.192 to
  $0.24 per million input tokens. Its quota reservation and the upstream price
  feed use the new price.

### Removed

- Removed `tev1-4b-experimental` (`togethercomputer/tev1-4b-experimental`),
  which left OpenRouter's catalog by 2026-12-23 without an announced expiry
  date. Requests for it now get a 400 from the gateway. It has no successor.
  Version 1.2.12 still lists it.
- The upstream price feed now covers the 56 supported models.
