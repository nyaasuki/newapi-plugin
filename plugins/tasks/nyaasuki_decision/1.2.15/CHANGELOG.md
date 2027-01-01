---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.15"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.15]

### Added

- Added `raven-1` (`langchain/raven-1`), the paid successor of
  `raven-1:free`. It costs $0.00075 per request plus $0.001875 per million
  input tokens, and $0.000375 per million past the first 200,000 tokens, with a
  5000000-token context. The upstream price feed bills it at the OpenRouter
  cost.

### Changed

- OpenRouter raised `jev-1.16` (`typesafe/jev-1.16`) and `jev-latest`
  (`~typesafe/jev-latest`) from $0.021 to $0.042 per million input tokens.
  Their quota reservations and the upstream price feed use the new price. Sync
  prices again to apply it.
- The quota reservation for `clef` uses OpenRouter's current list price, $0.192
  per million input tokens.

### Removed

- Removed `raven-1:free` (`langchain/raven-1:free`), which left OpenRouter's
  catalog by 2027-01-01. Requests for it now get a 400 from the gateway; use
  `raven-1`. Version 1.2.14 still lists it.
