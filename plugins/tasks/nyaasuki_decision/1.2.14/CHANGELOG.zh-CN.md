---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.14"
locale: "zh-CN"
---
# Changelog

## [1.2.14]

### Changed

- 上游价格源里的 `clef`（`cloudflare/clef`）改按 OpenRouter 实际费用计费。它的各供应商输入价不同，OpenRouter 的标价会在它们之间变动。重新同步价格后生效。使用 BYOK 的 OpenRouter Key 时，请自行为 `clef` 设置输入 token 单价。

### Removed

- 移除 `pplx-decider-flash-latest`（`~perplexity/pplx-decider-flash-latest`）和 `pplx-decider-flash-v1.2`（`perplexity/pplx-decider-flash-v1.2`），OpenRouter 将于 2026-12-28 下架这两个模型。请改用 `pplx-decider-flash-latest:free` 和 `pplx-decider-flash-v1.3:free`。
- 移除 `nemotron-3.5-decision-8b:free`（`nvidia/nemotron-3.5-decision-8b:free`），该模型截至 2026-12-27 已退出 OpenRouter 目录。付费的 `nemotron-3.5-decision-8b` 仍可使用。
- 请求被移除的模型会由网关直接返回 400。1.2.13 版仍包含它们。
- 上游价格源现覆盖 53 个受支持模型。
