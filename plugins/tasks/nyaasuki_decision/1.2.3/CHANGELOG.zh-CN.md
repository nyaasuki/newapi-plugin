---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.3"
locale: "zh-CN"
---
# Changelog

## [1.2.3]

### Added

- 新增 `pplx-decider-latest:free` 和 `pplx-decider-flash-latest:free`，即 Perplexity Decider 别名的免费版。
- 更新上游价格源，覆盖全部 46 个受支持模型。

### Changed

- OpenRouter 目录中的 `gpt-6-luna-decisions` 不再按次收取联网搜索费用，额度预扣只按输入 token 价格计算。

### Removed

- OpenRouter 将于 2026-12-11 下架 `d1.2-ultra`（`liquid/d1.2-ultra`），本版将其从白名单和价格源移除。

### Migration

- 使用 `d1.2-ultra` 的站点请将渠道模型列表和客户端请求中的模型改为价格相同的 `d1.3-ultra`。
  使用上游价格同步的站点请导入并应用 `d1.3-ultra` 的价格。
