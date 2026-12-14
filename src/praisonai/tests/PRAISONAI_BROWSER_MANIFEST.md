# praisonai-browser 边界清单（C11 — 已实现）

> **状态：** 已在 C11 中实现。PyPI 包 `praisonai-browser`（0.0.1+）。包装层 shim 保留 `praisonai.browser.*` 和 `praisonai.cli.commands.browser` 导入。

## 六包栈

```
praisonaiagents → praisonai-code + praisonai-bot + praisonai-train + praisonai-browser → praisonai（包装层）
```

## 三个浏览器层（不要混淆）

| 层 | 包 | 职责 |
|-------|---------|------|
| 协议 | `praisonaiagents/tools/protocols/browser.py` | 语义类型（`BrowserAction`、`BrowserSession` 等） |
| 工具 shim | `praisonai-tools`（`BrowserBaseTool`） | 为 bot 和 `praisonai browser-tool` 提供快照/点击/导航 |
| 重型自动化 | `praisonai-browser` | 扩展桥接、CDP、Playwright、`BrowserAgent`、`BrowserServer` |

## 由 `praisonai-browser` 拥有（`praisonai_browser/`）

### 运行时

| 路径 | 说明 |
|------|-------|
| `praisonai_browser/server.py` | FastAPI WebSocket 桥接服务器 |
| `praisonai_browser/agent.py` | LLM `BrowserAgent`（使用 `praisonaiagents.Agent`） |
| `praisonai_browser/cdp_agent.py` | CDP/混合自动化 |
| `praisonai_browser/playwright_agent.py` | Playwright 引擎 |
| `praisonai_browser/sessions.py` | SQLite 会话存储 |
| `praisonai_browser/launcher.py` | Chrome + 扩展启动器 |
| `praisonai_browser/diagnostics.py` | 健康/诊断检查 |
| `praisonai_browser/benchmark.py` | 基准测试套件 |
| `praisonai_browser/protocol.py` | WebSocket 线消息（非 agents 协议） |
| `praisonai_browser/cli/commands/browser.py` | Typer 组：`start`、`run`、`doctor`、`benchmark` 等 |

### 控制台脚本

`praisonai-browser = praisonai_browser.__main__:main` — 独立 CLI 直接暴露浏览器 Typer 组。

## 包装层 shim（向后兼容）

| Shim | 目标 |
|------|--------|
| `praisonai/browser/__init__.py` | `alias_package("praisonai.browser", "praisonai_browser")` |
| `praisonai/cli/commands/browser.py` | `sys.modules` → `praisonai_browser.cli.commands.browser` |

`python -m praisonai.browser.server` 通过包别名解析到 `praisonai_browser.server`。

## 保留在 `praisonaiagents`

| 路径 | 说明 |
|------|-------|
| `praisonaiagents/tools/protocols/browser.py` | 轻量浏览器协议 |

## 保留在 `praisonai-code`

| 路径 | 说明 |
|------|-------|
| `praisonai_code/cli/commands/browser_tool.py` | 由 `praisonai_tools.BrowserBaseTool` 支持的轻量 CLI（`praisonai browser-tool`） |
| `praisonai_code/cli/app.py` | `_BROWSER_RESIDENT_COMMANDS = {"browser"}` 路由 |
| `praisonai_code/_browser_bridge.py` | 惰性 code→browser 访问 |
| `praisonai_code/cli/legacy/praison_ai.py` | 通过 `_browser_bridge` 的旧版 `browser` 分发 |

## 保留在外部

| 包 | 说明 |
|---------|-------|
| `praisonai-tools` | 用于 bot `--browser` 和 `browser-tool` CLI 的 `BrowserBaseTool` |
| `praisonai-chrome-extension` | 扩展二进制文件位于 `~/praisonai-chrome-extension/dist` |

## 保留在 `praisonai` 包装层

- `praisonai` pyproject extra `browser = ["praisonai-browser[all]"]`
- 包装层基础依赖：`praisonai-browser>=0.0.1`
- `[chat]`/`[code]`/`[all]`/`[claw]` extras 中分散的 `playwright`（C11 中未变；未来可选合并）

## 安装矩阵

| 安装 | `praisonai browser` | `praisonai browser-tool` | `praisonai-browser` 脚本 | 说明 |
|---------|---------------------|--------------------------|----------------------------|-------|
| `pip install praisonai` | ✅ | ✅ | ✅ | 完整栈 |
| 仅 `pip install praisonai-code` | 隐藏 | ✅ | — | `browser_package_available()` 为 false |
| 仅 `pip install praisonai-browser` | — | — | ✅ | 需要 agents；无伞形路由 |
| `pip install "praisonai[browser]"` | ✅ | ✅ | ✅ | 拉取 server + playwright extras |

## 发布顺序

`praisonaiagents` → `praisonai-code` → `praisonai-bot` → `praisonai-train` → `praisonai-browser` → `praisonai`（包装层固定 `praisonai-browser>=X`）。参见 `src/praisonai/scripts/publish_all.py` 和 `.github/workflows/pypi-release.yml`。

## 回归门禁

- `scripts/check_c11_browser_imports.sh` — `praisonai_browser` 中模块级不得有包装层/code 导入
- `src/praisonai/tests/unit/test_c11_browser_backward_compat.py` — shim 模块身份 + CLI 路由