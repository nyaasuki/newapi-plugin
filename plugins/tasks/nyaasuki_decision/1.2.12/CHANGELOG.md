---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.12"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.12]

### Added

- Added `subq-snap-1.3` (`subquadratic/subq-snap-1.3`), Subquadratic's
  long-context decision model for text and images, at $0.02 per million input
  tokens and $0.04 per million image tokens, with a 393216-token context.
- The upstream price feed now covers the 57 supported models. It bills
  `subq-snap-1.3` at the OpenRouter cost, because image tokens have their own
  price.
