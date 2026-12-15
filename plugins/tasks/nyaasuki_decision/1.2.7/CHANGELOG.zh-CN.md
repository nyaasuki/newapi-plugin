---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.7"
locale: "zh-CN"
---
# Changelog

## [1.2.7]

### Added

- 新增 `drex-max-v2`（`nace-ai/drex-max-v2`），Nace.AI 的 Drex Max 后继型号，每百万输入 token 0.06 美元，上下文 262144 token。
- 新增 `prism`（`morph/prism`），Morph 的 AI 文本检测模型，每百万输入 token 0.042 美元，上下文 16384 token。
- 上游价格源现覆盖 47 个受支持模型。

### Changed

- 额度预扣按 2026-12-15 的目录更新：`clef` 回到每百万输入 token 0.192 美元，`groundhog-1` 的上下文从 16384 改为 131072 token。
