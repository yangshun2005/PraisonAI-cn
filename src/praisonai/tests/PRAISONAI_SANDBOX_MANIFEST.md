# praisonai-sandbox 边界清单（C13）

> **状态：** 已实现。PyPI 包 `praisonai-sandbox`（0.0.1+）。包装层 shim 保留 `praisonai.sandbox.*` 导入。

## 八包技术栈

```
praisonaiagents → praisonai-code + praisonai-bot + praisonai-train + praisonai-browser + praisonai-mcp + praisonai-sandbox → praisonai（包装层）
```

## 三层沙箱（不可混淆）

| 层 | 包 | 职责 |
|-------|---------|------|
| 协议 | `praisonaiagents/sandbox/` | `SandboxProtocol`、配置、安全、`SandboxManager` |
| 重型后端 | `praisonai-sandbox` | Docker、subprocess、E2B、sandlock、SSH、Modal、Daytona、registry |
| 伞包 | `praisonai` | `alias_package` shim、遗留 `sandbox_cli`、聚合 `[sandbox]` extra |

## 由 `praisonai-sandbox` 拥有（`praisonai_sandbox/`）

| 路径 | 说明 |
|------|-------|
| `praisonai_sandbox/docker.py` | Docker CLI 后端 |
| `praisonai_sandbox/subprocess.py` | 本地 subprocess 后端 |
| `praisonai_sandbox/e2b.py` | E2B 云 |
| `praisonai_sandbox/sandlock.py` | Landlock/seccomp |
| `praisonai_sandbox/ssh.py` | 远程 SSH |
| `praisonai_sandbox/modal.py` | Modal serverless |
| `praisonai_sandbox/daytona.py` | Daytona 云（`daytona-sdk`） |
| `praisonai_sandbox/_registry.py` | `SandboxRegistry` + 入口点组 `praisonai.sandbox` |
| `praisonai_sandbox/_plugin_registry.py` | 惰性 `PluginRegistry` 桥接到 `praisonai_code` |
| `praisonai_sandbox/_compat.py` | 路径安全辅助 |
| `praisonai_sandbox/_shell.py` | argv 构建器 |
| `praisonai_sandbox/_code_bridge.py` | 从 `praisonai_code` 惰性加载 `PluginRegistry` |

控制台脚本：`praisonai-sandbox = praisonai_sandbox.__main__:main`

## 包装层 shim

| Shim | 目标 |
|------|--------|
| `praisonai/sandbox/__init__.py` | `alias_package("praisonai.sandbox", "praisonai_sandbox")` |
| `praisonai/sandbox/_registry.py` | `sys.modules` 别名 → `praisonai_sandbox._registry` |

## 保留在 `praisonaiagents`

| 路径 | 说明 |
|------|-------|
| `praisonaiagents/sandbox/protocols.py` | 契约类型 |
| `praisonaiagents/sandbox/config.py` | `SandboxConfig`、`SecurityPolicy` |
| `praisonaiagents/sandbox/security.py` | 静态预检查 |
| `praisonaiagents/sandbox/manager.py` | 通过 `_sandbox_bridge` 的工厂 |
| `praisonaiagents/sandbox/_sandbox_bridge.py` | 惰性访问 `praisonai_sandbox` |
| `praisonaiagents/agent/sandbox_mixin.py` | Agent `sandbox=` 集成 |

## 保留在 `praisonai-code`

| 路径 | 说明 |
|------|-------|
| `praisonai_code/cli/commands/sandbox.py` | Typer：`run`/`shell`/`backends`（代码执行）+ `status`/`explain`/`list`/`recreate`（容器） |
| `praisonai_code/cli/features/sandbox_executor.py` | `--sandbox` 标志执行器 |

## 保留在 `praisonai` 包装层

| 路径 | 说明 |
|------|-------|
| `praisonai/cli/features/sandbox_cli.py` | 代码执行的 `SandboxHandler`（由 Typer `run`/`shell`/`backends` 委托） |
| `praisonai/SANDLOCK_README.md` | Sandlock 用户指南 |

## 安装矩阵

| 安装方式 | `SandboxManager` subprocess | Docker | Sandlock | E2B | 插件（`capsule`） |
|---------|----------------------------|--------|----------|-----|---------------------|
| 仅 `pip install praisonaiagents` | 桥接失败 | — | — | — | — |
| `pip install praisonai-sandbox` | ✅ | 主机 docker | `[sandlock]` | `[e2b]` | 入口点 |
| `pip install "praisonai[sandbox]"` | ✅ | ✅ | ✅ | ✅ | ✅ |

`praisonai-sandbox` 的后端 extras：`[docker]`、`[e2b]`、`[sandlock]`、`[ssh]`、`[modal]`、`[daytona]`、`[all]`。

## 发布顺序

`praisonaiagents` → 二级包 → `praisonai-sandbox` → `praisonai`（包装层固定 `praisonai-sandbox>=X`）。

## 回归门禁

- `scripts/check_c13_sandbox_imports.sh`
- `src/praisonai/tests/unit/test_c13_sandbox_backward_compat.py`
- `src/praisonai-sandbox/tests/`（从包装层移入）

## 外部插件

第三方后端（如 `capsule`）在 PraisonAI-Plugins 中以入口点组 `praisonai.sandbox` 注册——不变。