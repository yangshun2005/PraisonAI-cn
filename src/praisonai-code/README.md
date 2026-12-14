# praisonai-code

PraisonAI 的 Agent 终端 CLI —— 终端原生 Agent 产品
（`run`、`chat`、`code`、热运行时、CLI 后端），从 `praisonai` 包装器中提取而来。

**同类产品：** opencode、codex、gemini-cli。

## 状态

**C0–C5 已完成。** C6 集成门禁已验证 —— 见
`src/praisonai/tests/C6_VERIFICATION.md`。

| 步骤 | 范围 | 状态 |
|------|-------|--------|
| C0 | 脚手架 | 完成 |
| C1 | `runtime/` + `cli_backends/` | 完成 |
| C2 | `interactive/`、`execution/`、`ui/`、`output/`、`state/` | 完成 |
| C3 | Agent 命令 | 完成 |
| C4 | Agent 特性 | 完成 |
| C5 | `main.py`、`app.py`、config/session/utils + 兼容层 | 完成 |
| C6 | 集成门禁 + 签核 | 完成 |
| C7 | 热路径独立运行（Agent CLI 无需导入包装器） | 完成 |

- `praisonai_code.runtime` —— 热本地运行时（守护进程 + 轻量客户端）。
- `praisonai_code.cli_backends` —— CLI 后端实现（如 Claude Code）。
- `praisonai_code.llm` —— 端点解析、凭据、模型目录。
- `praisonai_code.tool_resolver` —— YAML 工具名解析。

热路径签核清单见 `src/praisonai/tests/C7_VERIFICATION.md`。

## 依赖规则

```
praisonai (main)  →  依赖  praisonai-code
praisonai-code    →  依赖  praisonaiagents（核心 SDK）
```

`praisonai-code` 还引入自身的第三方运行时依赖（rich、typer、
click、textual、PyYAML、python-dotenv、litellm、mcp、pydantic —— 见
`pyproject.toml`）。上述规则约束的是**包间**依赖方向。

> **C7（热路径完成）：** 独立安装 `pip install praisonai-code` 即可支持
> 核心 Agent 终端命令，热路径无需导入包装器。
> 审批后端通过
> `praisonai_code.cli.features._approval_bridge` 在本地解析（渠道机器人委托给
> 包装器）。可选特性（可观测性接收器、框架适配器、
> 机器人/网关）仍仅通过 `praisonai_code._wrapper_bridge` 由包装器提供。

### 独立运行限制（仅 `pip install praisonai-code`）

终端原生命令（`run`、`chat`、`code`、`doctor`、`daemon`）位于
`praisonai_code.cli.commands.*`，通过 `LazyCommandGroup` 解析，无需
导入包装器。仅 `_WRAPPER_RESIDENT_COMMANDS` 中的命令（见
`praisonai_code/cli/app.py`）需要 `pip install praisonai`。

| 命令 | 可独立运行？ | 说明 |
|---------|-------------------|-------|
| `praisonai-code --version` | 是 | |
| `run --help`、`config`、`doctor` | 是 | |
| `run --output actions "…"` | 是 | 进程内 `Agent`（结构化事件）。`run` 模式：`silent`（默认）、`plain`、`actions`、`verbose`、`json`、`stream`、`stream-json` |
| `run --output json/stream/stream-json "…"` | 是 | 进程内 `Agent`。`json` 对每种结果（ok、failed、blocked、truncated）在 stdout 打印单行 `{result, status}` 信封；`stream` 打印答案；`stream-json` 在 stdout 激活 NDJSON 事件 |
| `run "…"`（默认） | 是 | 独立运行时进程内渲染（人类可读文本，退出码契约同 `--output actions`）；已安装包装器时委托给其 `handle_direct_prompt`。`--image` 仍需 `praisonai` |
| `run --output plain/verbose/silent "…"` | 是 | 独立运行时同样进程内文本渲染；已安装时委托给包装器 |
| `chat --output plain "…"` | 是 | 一次性；交互式 REPL 也在代码包中。`chat` 模式：`actions`（默认）、`plain`、`verbose`、`json`、`silent` |
| `code --help` | 是 | 已注册完整代码助手命令 |
| `daemon start`（前台） | 是 | |
| `daemon start --background` | 是 | 启动 `python -m praisonai_code.runtime` |
| `batch`、`docs`、`langfuse`、`flow`、`n8n`、`train`、… | 否 | `_WRAPPER_RESIDENT_COMMANDS` —— 需要 `pip install praisonai` |
| `bot`、`gateway`、`pairing`、… | 否 | 需要 `praisonai` 机器人包 |

**已知限制：**
- `praisonai-code --help` 在 Windows（cp1252）上可能因命令描述中的 emoji
  而崩溃 —— 另行跟踪。
- Windows 上尚不支持管道 stdin（`file | run`）。

如需机器人、网关、batch、可观测性接收器及上述包装器常驻命令，
请安装完整包装器：`pip install praisonai`。

已完成的 C7 步骤：
- `praisonai_code._registry` —— 内置插件注册表（不导入包装器）
- `praisonai_code._version` / `runtime/descriptor.py` —— 版本来自 `praisonai-code`
- `praisonai_code.__main__` + `praisonai-code` 控制台脚本 —— 独立入口
- `praisonai_code._logging` —— CLI 日志，无包装器依赖
- `praisonai_code.llm.*` —— 环境、凭据、目录、配置
- `praisonai_code._framework_availability`、`_safe_loader`、`tool_resolver` —— 执行辅助
- 命名空间清理 —— Agent 路径上 `praisonai_code.cli.features.*` 本地导入

向后兼容通过旧 `praisonai.*` 导入路径上的 PEP 562 兼容层保留，
因此 `pip install praisonai` 和
`from praisonai.cli.main import PraisonAI` 保持原样可用。

## 安装

**推荐（含包装器 + 机器人/网关）：**

```bash
pip install praisonai
```

**独立代码包（仅 Agent CLI）：**

```bash
pip install praisonai-code
praisonai-code --version
python -m praisonai_code --help
```

**开发 / 单仓库：**

```bash
pip install -e src/praisonai-agents
pip install -e src/praisonai-code
pip install -e src/praisonai
python -c "import praisonai_code; print(praisonai_code.__version__)"
```

**PyPI：** 按三包发布顺序在 `praisonaiagents` 之后以 `praisonai-code`
发布（见 `pypi-release.yml`）。

## Shell 执行（`PRAISON_SHELL`）

`execute_command` 直接运行 argv（`shell=False`），作为提示注入
防御。因此 Shell 操作符 —— `&&`、`||`、`|`、`>`、`>>`、`;`、`` ` ``、`$(` ——
**不会**被解释，包含操作符的命令会被拒绝，而非静默丢弃操作符后运行。
（丢弃操作符并返回退出码 0 会让模型无从纠正；未创建文件的重定向不得
报告成功。）

| `PRAISON_SHELL` | 行为 |
|---|---|
| 未设置 / `off`（默认） | Shell 语法被拒绝并给出说明。普通命令照常运行。 |
| `sandboxed` | 在操作系统原生隔离中运行真实的 `/bin/sh -c` —— macOS 上为 Seatbelt（`sandbox-exec`），Linux 上为 bubblewrap —— 限制在工作区加临时目录，禁止网络。 |
| `unsafe` | 运行真实的 `/bin/sh -c`，无隔离。仅限主动选择；绝不作为回退。 |

`sandboxed` 模式在信任前会**测量**执行情况：运行一个探测子进程尝试写入
可写集之外，若写入成功则完全拒绝运行。它绝不会静默降级为无隔离 Shell。
审批不变 —— 真实 Shell 路径由相同的
`require_approval(risk_level="critical")` 守卫控制，处于相同的
`execute_command` 工具身份下。

## 会话命令

| 命令 | 作用 |
|---|---|
| `/compact [strategy]` | 压缩对话上下文（释放 token）。会话接近模型预算时在轮次边界自动运行。 |
| `/compact-display`（`/dense`） | 切换紧凑*输出*渲染 —— `/compact` 的旧含义。 |
| `/map [path]` | 仓库排名地图（tree-sitter 符号提取）。 |
| `/git-status`、`/git-diff`、`/git-log [n]`、`/git-commit [msg]`、`/git-undo` | 在会话内执行 Git。未提供消息时，`/git-commit` 根据暂存差异生成消息。 |

项目配置中 `mcp.servers` 下声明的 MCP 服务器会加载到
代码会话的工具集中。可通过 `PRAISON_TOOLS_DISABLE=mcp` 禁用。

**信任门禁。** 项目声明的**本地（stdio）** MCP 服务器会在主机上启动
子进程，因此克隆的仓库可能在会话打开时运行仓库控制的
脚本。因此它们**不会**自动启动：设置 `PRAISONAI_MCP_TRUST=1` 以允许当前工作区
启动其本地 MCP 子进程。远程（URL）服务器不启动本地进程，
不受影响。配置从选定的 `--workspace` 解析，而非
进程工作目录。