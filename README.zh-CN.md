# Pathfinder UCD（中文简介）

> **仅供研究、教育和非商业用途。** Pathfinder UCD 用于探索真实的学业规划问题，不提供官方 UC Davis 学术建议，也不能替代 advisor 或学校最新官方信息。

Pathfinder UCD 是一个本地优先、具备进度感知能力的学业咨询桌面应用。它把课程、教授、专业、转专业要求、校历、本地政策文档和可选的实时课程表连接到一个可检查的工作流中，并明确展示 **Known / Unknown / Todo**：已经确认了什么、还缺什么、下一步应该做什么。

## 项目定位

Pathfinder 起始于开源的 [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 客户端。本仓库保留了可复用的 Reasonix 通用内核，并加入 Pathfinder 的学业咨询工作流层。Reasonix 中保留的 shell、MCP、bot、serve、updater 和 telemetry 等能力，不被包装成 Pathfinder 的学业证据能力。

## 核心能力

- Known / Unknown / Todo 进度状态和证据门控的多步咨询
- 本地 RMP、课程、专业、转专业、校历和 TXT/Markdown 文档检索
- Pacific Time、PST/PDT 标签、`.ics` 日历导出
- 只读 Chrome/Chromium Schedule Bridge
- 本地运行数据与聊天状态在仓库之外保存

特色功能的详细说明见：[英文 Feature Guide](docs/FEATURES.md) ·
[中文特色功能与工作流](docs/FEATURES.zh-CN.md)。其中包括两条 RAG 路径、
Known / Unknown / Todo 的证据闭环、模糊信息的最小反问、待办显示逻辑、
Schedule Builder 与学校网页的只读协同，以及 Reasonix 通用内核如何支撑这些工作。

## 快速入口

- 英文完整说明：[README.md](README.md)
- 文档导航：[docs/README.md](docs/README.md)
- 数据放置：[docs/DATA_SOURCES.md](docs/DATA_SOURCES.md)
- 架构与数据链路：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- 提示词说明：[docs/PROMPTS.md](docs/PROMPTS.md)
- 特色功能与数据链路：[docs/FEATURES.zh-CN.md](docs/FEATURES.zh-CN.md) · [docs/FEATURES.md](docs/FEATURES.md)
- 浏览器扩展：[docs/EXTENSION.md](docs/EXTENSION.md)
- 隐私边界：[docs/PRIVACY.md](docs/PRIVACY.md)
- 开发与贡献：[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

公开仓库不包含聊天记录、API Key 值、`.env`、`app.db`、`users.db`、`pathfinder.db`、个人信息、论文、Research 材料或部署密钥。运行时数据库、聊天和 provider 设置必须保存在仓库之外，不能上传到 GitHub。
