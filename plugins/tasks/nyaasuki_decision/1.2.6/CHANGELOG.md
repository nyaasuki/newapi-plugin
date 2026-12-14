---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.6"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.6]

### Removed

- Removed `drex-v1.5` (`nace-ai/drex-v1.5`) and `drex-v2.0`
  (`nace-ai/drex-v2.0`), which OpenRouter retires on 2026-12-15. Requests for
  them now get a 400 from the gateway. Version 1.2.5 still lists them.
- The upstream price feed now covers the 45 supported models.
