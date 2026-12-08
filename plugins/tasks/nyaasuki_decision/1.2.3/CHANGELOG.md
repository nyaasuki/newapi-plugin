---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.3"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.3]

### Added

- Added `pplx-decider-latest:free` and `pplx-decider-flash-latest:free`, the
  free variants of the Perplexity Decider aliases.
- Updated the upstream price feed to cover all 46 supported models.

### Changed

- `gpt-6-luna-decisions` no longer charges per web search in OpenRouter's
  catalog, so quota reservations use its input token price only.

### Removed

- Removed `d1.2-ultra` (`liquid/d1.2-ultra`) from the whitelist and price feed
  because OpenRouter retires it on 2026-12-11.

### Migration

- If you use `d1.2-ultra`, replace it with `d1.3-ultra` in the channel model
  list and client requests. Both cost the same. If you use upstream price sync,
  import and apply the `d1.3-ultra` price.
