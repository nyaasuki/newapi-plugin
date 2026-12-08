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
- Updated the upstream price feed to cover all 47 supported models.

### Changed

- `gpt-6-luna-decisions` no longer charges per web search in OpenRouter's
  catalog, so quota reservations use its input token price only.
