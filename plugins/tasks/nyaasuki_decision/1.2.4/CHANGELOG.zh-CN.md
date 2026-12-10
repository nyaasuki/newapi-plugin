---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.4"
locale: "zh-CN"
---
# Changelog

## [1.2.4]

### Removed

- 移除 `d1.2-ultra`（`liquid/d1.2-ultra`），OpenRouter 将于 2026-12-11 下架该模型。请求它会由网关直接返回 400，请改用 `d1.3-ultra`。1.2.3 版仍包含该模型。
- 上游价格源现覆盖 46 个受支持模型。

### Changed

- `clef` 的额度预扣改用其当前标价：每百万输入 token 0.24 美元。
