# 配置内核 — Phase 0 替代方案

Wrapper 架构 Phase 0 曾提议用 `praisonai/common/` 存放共享配置。
该抽取方案**已跳过**；配置内核改放在 **`praisonai-code`** 中。

## 规范位置

| 关注点 | 模块 |
|---------|--------|
| 配置 Schema / 解析器 | `praisonai_code/cli/configuration/` |
| 环境变量辅助函数 | `praisonai_code/cli/utils/env_utils.py` |
| LLM 凭据 | `praisonai_code/llm/credentials.py` |

## 跨层访问

| 使用方 | 机制 |
|----------|-----------|
| `praisonai-code` CLI | 直接导入 |
| `praisonai-bot` | 惰性 `praisonai_bot._code_bridge`（避免 PyPI 循环依赖） |
| `praisonai` wrapper | 通过 `praisonai-code` 依赖直接导入 |

## 未计划（推迟）

- **`praisonai/common/` 目录** — 由 code-first 配置内核取代
- **uv workspace 根** — monorepo 仍使用按包路径依赖
- **`praisonai daemon` → `praisonai runtime` 重命名** — 热运行时命名不变；OS 网关服务仍为 `praisonai-bot`

## 独立运行限制

| 功能 | 独立 `praisonai-bot` | 需与 wrapper 共同安装 |
|---------|---------------------------|--------------------------|
| 网关调度器 tick | 是（`praisonai_bot.scheduler`） | — |
| 异步任务 API（`praisonai.jobs`） | 否 | 是（recipe + 旧版 PraisonAI 路径） |
| PraisonAIUI 任务/看板注入 | 部分（看板存储位于 bot 中） | 任务存储/执行器 |