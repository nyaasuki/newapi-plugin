---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.8"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.8]

### Added

- Added `d1.3` (`liquid/d1.3`), Liquid's fast omnimodal decision model, at
  $0.02 per million input tokens with a 65536-token context.
- Added `gemini-decision-2` (`google/gemini-decision-2`), the successor to
  Gemini Decision 1, and `gemini-decision-latest`
  (`~google/gemini-decision-latest`), which always points at the newest Gemini
  Decision model. Both cost $0.10 per million input tokens plus $0.014 per web
  search, with a 262144-token context.
- Added `nemotron-3.5-decision-8b` (`nvidia/nemotron-3.5-decision-8b`) at
  $0.042 per million input tokens, and its free variant
  `nemotron-3.5-decision-8b:free`, both with a 131072-token context.
- The upstream price feed now covers the 52 supported models. The two new
  Gemini models are billed at the OpenRouter cost, like `gemini-decision-1`.
