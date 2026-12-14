# 为 PraisonAI 做贡献

感谢你的关注！以下是入门步骤：

1. Fork 仓库
2. 创建功能分支
3. 进行修改
4. 提交 Pull Request

## 在哪里报告 Issue

| 主题 | 在此报告 | 修复落地位置 |
|-------|-------------|------------------|
| Python SDK、CLI、wrapper | **本仓库** | `src/praisonai-agents/`、`src/praisonai/` |
| TypeScript / JavaScript（`npm install praisonai`） | **本仓库** | `src/praisonai-ts/` |
| 跨语言一致性 | **本仓库** | 通常同时涉及 Python 和 TypeScript 路径 |
| Agent 可调用工具 | **本仓库** | [PraisonAI-Tools](https://github.com/MervinPraison/PraisonAI-Tools) |
| 生命周期插件（追踪、Hook、护栏） | **本仓库** | [PraisonAI-Plugins](https://github.com/MervinPraison/PraisonAI-Plugins) |

## 指南

- 遵循现有代码风格
- 为新功能添加测试
- 按需更新文档
- TypeScript 改动：在 `src/praisonai-ts/` 中实现，并在该目录运行 `npm test`
- 合并后，同步 npm 镜像：`gh workflow run "Sync to praisonai-js" --repo MervinPraison/PraisonAI`