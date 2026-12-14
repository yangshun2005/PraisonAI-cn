# PraisonAI 开放产品

直接构建在 PraisonAI 之上的专注型开源开发者产品。每个产品都位于 [`MervinPraison/PraisonAI`](https://github.com/MervinPraison/PraisonAI) 内，**零重复运行时代码**——每个目录打包了文档、架构图、入门工作流、示例，以及（在有用时）一个直接指向 PraisonAI 官方包的轻量元包。

| 产品 | 功能 | 安装 / 入口 | 目录 |
|---|---|---|---|
| **PraisonAI Ship** *(OpenShip)* | 开源 PR 审查、带 3 次重试熔断的 PR Steward，以及在任何 LLM 或本地 Ollama 上运行的声明式 `.praisonai/approvals.yml`——仅创建草稿 PR，绝不合并 | `python -m pip install praisonai-code` 然后 `praisonai-code ship review --dry-run` | [`./openship/`](./openship/) |

## 为什么放在 Monorepo 内？

- **单一事实来源：** 核心逻辑、安全防护和测试保留在 `src/praisonai-*` 中——没有 Fork 漂移或复制粘贴的代码。
- **一致的三种使用方式：** 每个产品都支持 CLI、Python API 和 YAML / CI 工作流，包括在 Ollama 上完全离线运行。
- **MIT 开源：** Star [`MervinPraison/PraisonAI`](https://github.com/MervinPraison/PraisonAI) 以关注新的 `Open<X>` 发布版本。