---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.14"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.14]

### Changed

- The upstream price feed now bills `clef` (`cloudflare/clef`) at the
  OpenRouter cost. Its providers charge different input prices, and
  OpenRouter's list price moves between them. Sync prices again to apply it.
  On a BYOK OpenRouter key, set an input token price for `clef` yourself.

### Removed

- Removed `pplx-decider-flash-latest` (`~perplexity/pplx-decider-flash-latest`)
  and `pplx-decider-flash-v1.2` (`perplexity/pplx-decider-flash-v1.2`), which
  OpenRouter retires on 2026-12-28. Use `pplx-decider-flash-latest:free` and
  `pplx-decider-flash-v1.3:free`.
- Removed `nemotron-3.5-decision-8b:free`
  (`nvidia/nemotron-3.5-decision-8b:free`), which left OpenRouter's catalog by
  2026-12-27. The paid `nemotron-3.5-decision-8b` remains.
- Requests for the removed models now get a 400 from the gateway. Version
  1.2.13 still lists them.
- The upstream price feed now covers the 53 supported models.
