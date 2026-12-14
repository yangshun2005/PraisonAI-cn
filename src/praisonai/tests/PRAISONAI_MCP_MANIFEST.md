# praisonai-mcp 边界清单（C12 — 已实现）

> **状态：** 已在 C12 中实现。PyPI 包 `praisonai-mcp`（0.0.1+）。包装层 shim 保留 `praisonai.mcp_server.*` 和 `praisonai.cli.commands.mcp` 导入。

## 九包栈

```
praisonaiagents → praisonai-code + praisonai-bot + praisonai-train + praisonai-browser + praisonai-mcp + praisonai-sandbox + praisonai-deploy → praisonai（包装层）
```

## 三层 MCP（不可混淆）

| 层 | 包 | 职责 |
|-------|---------|------|
| 客户端 | `praisonaiagents/mcp/` | MCP 客户端、`ToolsMCPServer`（轻量）、OAuth 存储 |
| 轻量服务端 | `praisonai-code`（`praisonai serve mcp`） | 配置驱动的基础工具托管 |
| 重量级宿主 | `praisonai-mcp` | 完整 `MCPServer`、适配器、recipe 桥接、HTTP-stream 认证 |

## 由 `praisonai-mcp` 拥有（`praisonai_mcp/`）

| 路径 | 说明 |
|------|-------|
| `praisonai_mcp/mcp_server/` | 服务端、注册表、传输、认证、适配器 |
| `praisonai_mcp/cli/commands/mcp.py` | Typer MCP 配置与管理 |
| `praisonai_mcp/cli/commands/connect.py` | `praisonai connect`：写入/移除/校验 MCP 客户端配置 |
| `praisonai_mcp/connect/` | 客户端目录、配置写入器、握手探测、连接台账 |
| `praisonai_mcp/_wrapper_bridge.py` | 惰性包装层 capabilities/recipe（通过 `praisonai.deploy` shim → `praisonai-deploy` 部署） |

控制台脚本：`praisonai-mcp = praisonai_mcp.__main__:main`

## 包装层 shim

| Shim | 目标 |
|------|--------|
| `praisonai/mcp_server/__init__.py` | `alias_package("praisonai.mcp_server", "praisonai_mcp.mcp_server")` |
| `praisonai/cli/commands/mcp.py` | `sys.modules` → `praisonai_mcp.cli.commands.mcp` |

## 保留在 `praisonaiagents`

| 路径 | 说明 |
|------|-------|
| `praisonaiagents/mcp/` | 客户端协议和轻量 `ToolsMCPServer` |

## 保留在 `praisonai-code`

| 路径 | 说明 |
|------|-------|
| `praisonai_code/cli/commands/serve.py` | `praisonai serve mcp`（轻量路径） |
| `praisonai_code/_mcp_bridge.py` | 惰性 mcp 包路由 |
| `praisonai_code/cli/app.py` | `_MCP_RESIDENT_COMMANDS = {"mcp"}` |

## 保留在 `praisonai` 包装层

| 路径 | 说明 |
|------|-------|
| `praisonai/capabilities/` | Capability 主体；适配器通过 `_wrapper_bridge` 调用 |
| `praisonai/recipe/` | Recipe MCP 桥接（惰性） |
| `praisonai/cli/features/serve.py` | HTTP serve 编排（已弃用的 `serve mcp` 重定向到 mcp CLI） |
| `praisonai/jobs/` | 延后 — 不属于 C12 |

## 安装矩阵

| 安装方式 | `praisonai mcp` | `praisonai serve mcp` | `praisonai-mcp` 脚本 |
|---------|-----------------|----------------------|------------------------|
| `pip install praisonai-mcp` | — | — | ✅ |
| 仅 `pip install praisonai-code` | 隐藏 | ✅ 轻量 | — |
| `pip install "praisonai[mcp]"` | ✅ | ✅ | ✅ |
| `pip install praisonai` | ✅ | ✅ | ✅ |

## 发布顺序

`praisonaiagents` → 第二层包 → `praisonai-mcp` → `praisonai-sandbox` → `praisonai-deploy` → `praisonai`（包装层固定第二层包版本）。

## 回归门禁

- `scripts/check_c12_mcp_imports.sh`
- `src/praisonai/tests/unit/test_c12_mcp_backward_compat.py`

## 延后（C13+）

jobs/recipe/serve 的提取边界见 `PRAISONAI_SERVE_RECIPE_DEFERRED.md`。