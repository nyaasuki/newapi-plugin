---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.13"
locale: "zh-CN"
---
# Changelog

## [1.2.13]

### Changed

- OpenRouter 将 `clef`（`cloudflare/clef`）的价格从每百万输入 token 0.192 美元上调到 0.24 美元，额度预扣和上游价格源已改用新价格。

### Removed

- 移除 `tev1-4b-experimental`（`togethercomputer/tev1-4b-experimental`）。截至 2026-12-23，该模型已退出 OpenRouter 目录，此前没有公布到期日。请求它会由网关直接返回 400。该模型没有后继型号。1.2.12 版仍包含它。
- 上游价格源现覆盖 56 个受支持模型。
