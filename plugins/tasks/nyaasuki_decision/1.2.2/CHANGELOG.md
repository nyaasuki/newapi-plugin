---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.2"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.2]

### Added

- Added `bison-1`, `d1.2`, `d1.2-ultra`, `d1.3-ultra`, `groundhog-1`,
  `lingdt-decision-fast-1.0:free`, and `microsoft-decision-1.1`.
- Updated the upstream price feed to cover all 45 supported models.

### Removed

- Removed `d1.1` (`liquid/d1.1`) from the whitelist and price feed after it
  left the OpenRouter Decisions catalog.

### Migration

- If you use `d1.1`, replace it with `d1.2` in the channel model list and
  client requests. If you use upstream price sync, import and apply the
  `d1.2` price.
