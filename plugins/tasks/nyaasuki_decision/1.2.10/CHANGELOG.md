---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.10"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.10]

### Changed

- Requests now go to OpenRouter's stable Decisions API,
  `POST /api/v1/decisions`, instead of the alpha endpoint
  `/api/alpha/decisions`. OpenRouter accepts the same request body there, so
  clients and channel settings need no change. A channel address ending in
  `/api/v1/decisions` or `/api/alpha/decisions` still works.
- `jev-latest` now points at Jev 1.16, so its quota reservation uses $0.021
  per million input tokens instead of $0.042.

### Removed

- Removed `drex-max` (`nace-ai/drex-max`) and `drex-max-finance`
  (`nace-ai/drex-max-finance`), which OpenRouter retires on 2026-12-19.
  Requests for them now get a 400 from the gateway. Use `drex-max-v2` in place
  of `drex-max`; `drex-max-finance` has no successor. Version 1.2.9 still lists
  both.
- The upstream price feed now covers the 55 supported models.
