# AI Intelligence Hub · 每日情报（公开展示）

本仓库是 AI Intelligence Hub 的公开展示站，只保存脱敏后的静态情报页面。

- 数据由私有业务仓库中的 n8n 工作流采集公开数据源（Hacker News、GitHub、Hugging Face、arXiv）并经 LLM 分析生成。
- 本仓库只包含白名单字段（标题、链接、来源、分类、摘要、关键词、价值分、应用建议），不包含源码、凭证、执行日志或原始数据。
- 每条情报保留原文链接，版权归原作者；摘要为 AI 生成，请以原文为准。

页面通过 GitHub Pages 发布。同步机制与脱敏规则见私有业务仓库的 `docs/public-demo-sync.md`（需所有者批准后启用）。
