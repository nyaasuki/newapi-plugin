---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.12"
locale: "zh-CN"
---
# Changelog

## [1.2.12]

### Added

- 新增 `subq-snap-1.3`（`subquadratic/subq-snap-1.3`），Subquadratic 的长上下文决策模型，支持文字和图片，每百万输入 token 0.02 美元，每百万图片 token 0.04 美元，上下文 393216 token。
- 上游价格源现覆盖 57 个受支持模型。`subq-snap-1.3` 的图片 token 单独定价，因此价格源按 OpenRouter 实际费用计费。
