# 延迟抽取：serve、recipe、jobs（C12 之后）

> **状态：** 已记录的边界——未在 C12 中抽取。

## 为何延迟

| 领域 | 约 LOC | 阻塞项 |
|------|------|---------|
| `praisonai serve`（HTTP 统一） | ~12k+ | 涉及端点、能力、jobs、ACP |
| `praisonai/recipe/` | ~8.5k | 与 `jobs/` 异步 API 和 serve recipe 绑定 |
| `praisonai/jobs/` | ~1.6k | C9.5b——kanban 桥接、惰性包装依赖 |

## 当前归属（未变）

- **HTTP serve 编排** — 包装层 `cli/features/serve.py`
- **Recipe NL→YAML** — 包装层 `recipe/`
- **异步 jobs API** — 包装层 `jobs/`
- **MCP recipe 桥接** — `praisonai-mcp` 通过惰性 `_wrapper_bridge` 连接 `praisonai.recipe`

## C13+ 标准

仅当存在具名的独立目标时才抽取：

- `praisonai-serve` — “无需完整伞包即可托管 PraisonAI HTTP API”
- `praisonai-recipe` — “从 NL 目标生成优化的 agent YAML”，**不含** jobs UI

## 相关

- [`C9_BACKLOG.md`](C9_BACKLOG.md) — jobs 自 C9.5b 起延迟
- [`PRAISONAI_MCP_MANIFEST.md`](PRAISONAI_MCP_MANIFEST.md) — MCP C12 边界