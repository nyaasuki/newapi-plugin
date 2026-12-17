---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.9"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.9]

### Added

- Added `guardian-1-decider` (`perplexity/guardian-1-decider`), Perplexity's
  cybersecurity decision model, and `guardian-decider-latest`
  (`~perplexity/guardian-decider-latest`), which always points at the newest
  Guardian Decider. Both cost $0.02 per million input tokens, with a
  262144-token context.
- Added `jev-1.16` (`typesafe/jev-1.16`) at $0.021 per million input tokens,
  with a 262144-token context.
- Added `raven-1:free` (`langchain/raven-1:free`), LangChain's free trajectory
  model, with a 5000000-token context.
- Added `sage2` (`levanto/sage2`) at $0.10 per million input tokens and $1 per
  million output tokens, with a 32768-token context. It is the first decision
  model that charges for output tokens, so the upstream price feed bills it at
  the OpenRouter cost.
- The upstream price feed now covers the 57 supported models.
