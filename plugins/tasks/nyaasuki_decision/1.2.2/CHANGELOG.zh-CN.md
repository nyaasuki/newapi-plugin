---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.2"
locale: "zh-CN"
---
# Changelog

## [1.2.2]

### Added

- 新增 `bison-1`、`d1.2`、`d1.2-ultra`、`d1.3-ultra`、
  `groundhog-1`、`lingdt-decision-fast-1.0:free` 和 `microsoft-decision-1.1`。
- 更新上游价格源，覆盖全部 45 个受支持模型。

### Removed

- `d1.1`（`liquid/d1.1`）已退出 OpenRouter Decisions 目录，本版将其从白名单和价格源移除。

### Migration

- 使用 `d1.1` 的站点请将渠道模型列表和客户端请求中的模型改为 `d1.2`。
  使用上游价格同步的站点请导入并应用 `d1.2` 的价格。
