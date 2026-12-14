# C14 产品决策

**日期：** 2026-07-31
**决策：** C14 = `praisonai-deploy`（DevOps 部署产品）

## 理由

- 独立目标明确：`pip install praisonai-deploy` → 无需完整套件即可将 agent 部署到 API、Docker 或 AWS/Azure/GCP
- 沿用 C10–C13 的抽取流程（shim、导入门禁、九包发布顺序）
- 部署逻辑自成一体；调度器集成通过 wrapper shim 保持可访问

## 备选方案

| 候选方案 | 评分 | 结果 |
|-----------|-------|---------|
| 仅保留 wrapper | 2 | 否决——用户选择拆分包 |
| 合并进 praisonai-code | 3 | 否决——部署是独立的产品面 |

## 范围之外

- Agent 运行时 / serve 栈——保留在 wrapper 和 code 层
- MCP validate/status 工具——继续调用 `praisonai.deploy` shim 路径（接口不变）

## 签署确认

产品目标已按 Post-C13 抽取路线图计划确认。