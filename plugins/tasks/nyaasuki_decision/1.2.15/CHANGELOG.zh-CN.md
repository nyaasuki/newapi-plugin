---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.15"
locale: "zh-CN"
---
# Changelog

## [1.2.15]

### Added

- 新增 `raven-1`（`langchain/raven-1`），是 `raven-1:free` 的收费版。每次请求 0.00075 美元，另按每百万输入 token 0.001875 美元收费，超过 200,000 token 的部分为每百万 0.000375 美元，上下文 5000000 token。上游价格源按 OpenRouter 实际费用计费。

### Changed

- OpenRouter 将 `jev-1.16`（`typesafe/jev-1.16`）和 `jev-latest`（`~typesafe/jev-latest`）的价格从每百万输入 token 0.021 美元上调到 0.042 美元，额度预扣和上游价格源已改用新价格。重新同步价格后生效。
- `clef` 的额度预扣改用 OpenRouter 当前标价，每百万输入 token 0.192 美元。

### Removed

- 移除 `raven-1:free`（`langchain/raven-1:free`），该模型截至 2027-01-01 已退出 OpenRouter 目录。请求它会由网关直接返回 400，请改用 `raven-1`。1.2.14 版仍包含它。
