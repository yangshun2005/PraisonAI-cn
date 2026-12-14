# praisonai-bot 边界清单（C9 — 已实现）

> **状态：** 已在 C9 中实现。PyPI 包 `praisonai-bot`（当前 0.0.6+）。包装层 shim 保留 `praisonai.bots.*` / `praisonai.gateway.*` 导入。

## 四层技术栈

```
praisonaiagents → praisonai-code + praisonai-bot → praisonai（包装层）
```

## 两个守护进程概念（不要合并）

| 名称 | 位置 | 用途 |
|------|------|------|
| `praisonai daemon` | `praisonai_code/cli/commands/daemon.py` | 热运行时（代码层） |
| `praisonai-bot` OS 服务 | `praisonai_bot/daemon/{systemd,launchd,windows}.py` | Bot/网关 systemd 单元 |

## 由 `praisonai-bot` 拥有（`praisonai_bot/`）

### 运行时

| 路径 | 说明 |
|------|------|
| `praisonai_bot/bots/*` | 平台适配器、BotOS、注册表 |
| `praisonai_bot/gateway/*` | WebSocket 网关、配对、推送 |
| `praisonai_bot/daemon/*` | OS 服务生成器 |
| `praisonai_bot/integration/*` | gateway_host、host_app、kanban_bridge |
| `praisonai_bot/kanban/*` | 看板调度器的 SQLite 存储 |
| `praisonai_bot/claw/*` | Claw 默认应用 |
| `praisonai_bot/tools/audio.py` | Telegram STT/TTS |
| `praisonai_bot/scheduler/*` | 网关定时任务 tick（`ScheduledAgentExecutor`） |

### CLI

| 路径 | 说明 |
|------|------|
| `praisonai_bot/cli/commands/*` | bot、gateway、pairing、identity、onboard、kanban、claw、mint_link |
| `praisonai_bot/cli/features/*` | gateway、bots_cli、onboard、approval、recipe_gateway |

控制台脚本：`praisonai-bot`

## 配套基础设施（包相邻 — 不在 PyPI）

网关 Kubernetes 打包位于 `src/praisonai-bot/infra/`，在 wheel 之外。

| 路径 | 说明 |
|------|------|
| [`../../praisonai-bot/infra/helm/praisonai-gateway/`](../../praisonai-bot/infra/helm/praisonai-gateway/) | 网关 WebSocket + REST（端口 8765）的 Helm chart；使用 GHCR `ghcr.io/mervinpraison/praisonai` 镜像 |
| 安装 | 在 git 检出目录中执行 `helm install praisonai-gateway ./src/praisonai-bot/infra/helm/praisonai-gateway` |
| 运行时 | `praisonai gateway start --host 0.0.0.0`（包装层镜像）或 `praisonai-bot gateway start`（仅 bot 镜像） |
| Python 导入 | **无** — chart 不被 `praisonai_bot` 代码导入 |

编排交叉链接：[`PRAISONAI_DEPLOY_MANIFEST.md`](PRAISONAI_DEPLOY_MANIFEST.md)（C14）记录了 `praisonai deploy helm --chart gateway`。

## 包装层 shim（向后兼容）

| Shim | 目标 |
|------|------|
| `praisonai.bots` | `alias_package` → `praisonai_bot.bots` |
| `praisonai.gateway` | `alias_package` → `praisonai_bot.gateway` |
| `praisonai.daemon` | `alias_package` → `praisonai_bot.daemon` |
| `praisonai.cli.commands.{bot,gateway,...}` | `sys.modules` → `praisonai_bot.cli.commands.*` |
| `praisonai.scheduler.executor` | 重新导出 → `praisonai_bot.scheduler.executor` |

## 保留在 `praisonaiagents`（仅协议）

| 模块 | 位置 |
|------|------|
| `BotOSProtocol`、`BotProtocol` | `praisonaiagents/bots/protocols.py` |
| `GatewayProtocol`、`GatewayConfig` | `praisonaiagents/gateway/` |
| `BotGatewayFacadeProtocol` | `praisonaiagents/cli/protocols.py` |

## 保留在 `praisonai-code`

- `cli/commands/daemon.py`（热运行时）
- 通过 `_bot_bridge` 进行 Doctor 检查
- `_BOT_RESIDENT_COMMANDS` 路由到 `praisonai_bot.cli.commands.*`
- `serve gateway` / `serve ui-gateway` / `serve recipe` 桥接到 bot 包

## 保留在 `praisonai` 包装层

- `cli/commands/dashboard.py`（统一 flow+claw+ui 启动器）
- `cli/features/serve.py`（HTTP agents/mcp/a2a 服务 — 非网关 recipe）
- `scheduler/run_policy.py`（无人值守运行的可选安全门）
- `jobs/*`（异步运行 API — 懒加载 `praisonai` + recipe 依赖；仅 UI 桥接）
- 框架适配器（部署在 C14 中提取到 `praisonai-deploy`）

## 安装矩阵

| 安装 | Bots/网关 |
|------|-----------|
| `pip install praisonaiagents` | 仅协议 |
| `pip install praisonai-bot[gateway,bot]` | 独立（`praisonai-bot gateway start`） |
| `pip install praisonai` | 通过依赖 + shim 获得完整技术栈 |
| `pip install praisonai[bot]` | 别名 → `praisonai-bot[bot]` |

## 发布顺序

`praisonaiagents` → 第二层包 → `praisonai-sandbox` → `praisonai-deploy` → `praisonai`

参见 `src/praisonai/scripts/publish_all.py` 和 `.github/workflows/pypi-release.yml`。