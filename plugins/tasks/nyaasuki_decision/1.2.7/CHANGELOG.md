---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.7"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.7]

### Added

- Added `drex-max-v2` (`nace-ai/drex-max-v2`), Nace.AI's successor to Drex
  Max, at $0.06 per million input tokens with a 262144-token context.
- Added `prism` (`morph/prism`), Morph's AI text detection model, at $0.042
  per million input tokens with a 16384-token context.
- The upstream price feed now covers the 47 supported models.

### Changed

- Quota reservations follow the 2026-12-15 catalog: `clef` is back to $0.192
  per million input tokens, and `groundhog-1` reserves for a 131072-token
  context instead of 16384.
