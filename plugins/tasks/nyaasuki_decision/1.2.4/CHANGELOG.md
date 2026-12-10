---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.4"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.4]

### Removed

- Removed `d1.2-ultra` (`liquid/d1.2-ultra`), which OpenRouter retires on
  2026-12-11. Requests for it now get a 400 from the gateway; use
  `d1.3-ultra` instead. Version 1.2.3 still lists it.
- The upstream price feed now covers the 46 supported models.

### Changed

- Quota reservations for `clef` use its current list price of $0.24 per
  million input tokens.
