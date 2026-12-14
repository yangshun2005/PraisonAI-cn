# PraisonAI 架构

> **最后更新：** 2026-07-31（C14 — 九包分层模型）
>
> PraisonAI 的战略架构文档——一个多智能体 AI 框架。
> 涵盖 **Python 分层包模型（C7.1 + C9 + C10）**、系统设计、运行时
> 架构、数据契约、可靠性、可观测性和路线图。

---

## 目录

1. [执行摘要](#1-executive-summary)
2. [Python 分层包模型（C7.1 + C9 + C10 + C11 + C12 + C13 + C14）](#2-python-tiered-package-model-c71--c9--c10--c11--c12--c13--c14)
3. [系统概览](#3-system-overview)
4. [分层架构](#4-layered-architecture)
5. [核心数据契约](#5-core-data-contracts)
6. [设计上的可靠性](#6-reliability-by-design)
7. [可观测性与遥测](#7-observability--telemetry)
8. [重放与检查点](#8-replay--checkpointing)
9. [实施路线图](#9-implementation-roadmap)
10. [成功指标](#10-success-metrics)

**相关边界文档：** [`src/praisonai/tests/C7.1_BOUNDARIES.md`](src/praisonai/tests/C7.1_BOUNDARIES.md) · [`src/praisonai/tests/C9.1_BOUNDARIES.md`](src/praisonai/tests/C9.1_BOUNDARIES.md) · [`src/praisonai/tests/PRAISONAI_TRAIN_MANIFEST.md`](src/praisonai/tests/PRAISONAI_TRAIN_MANIFEST.md) · [`src/praisonai/tests/PRAISONAI_BROWSER_MANIFEST.md`](src/praisonai/tests/PRAISONAI_BROWSER_MANIFEST.md) · [`src/praisonai/tests/PRAISONAI_MCP_MANIFEST.md`](src/praisonai/tests/PRAISONAI_MCP_MANIFEST.md) · [`src/praisonai/tests/C7_VERIFICATION.md`](src/praisonai/tests/C7_VERIFICATION.md) · [`src/praisonai/tests/C9_VERIFICATION.md`](src/praisonai/tests/C9_VERIFICATION.md) · [`src/praisonai-agents/AGENTS.md`](src/praisonai-agents/AGENTS.md) §2.4

---

## 1. 执行摘要

PraisonAI 是一个多智能体 AI 框架，能力覆盖 Python、TypeScript 和 Rust SDK。
框架的核心优势是功能广度——智能体抽象、集成、工作流和活跃的发布节奏。

未来两个季度的战略押注是构建 **可靠性 + 编排 + 可观测性** 核心，以提升采用率和信任度：

| 维度 | 当前状态 | 目标 |
|-----------|--------------|--------|
| 可靠性 | 跨平台不一致、可选依赖脆弱 | 确定性门控、适配器抽象、一致性 CI |
| 确定性 | 测试不稳定、全局状态冲突 | 隔离的测试夹具、可追踪的租户 ID |
| 开发者体验 | 上手复杂、配置隐式 | 黄金路径 CLI、Doctor 自动修复 |
| 可观测性 | 运行时追踪极少 | 结构化事件总线、重放引擎、失败分类器 |

### 设计原则

- **默认确定性**，按需灵活
- **每层强制执行策略边界**
- **所有生命周期转换使用结构化事件**
- **每个智能体和每个工具能力隔离**

---

## 2. Python 分层包模型（C7.1 + C9 + C10 + C11 + C12 + C13 + C14）

**发布版本：** v4.6.110+ · `praisonaiagents` · `praisonai-code` · `praisonai-bot` · `praisonai-train` · `praisonai-browser` · `praisonai-mcp` · `praisonai-sandbox` · `praisonai-deploy` · `praisonai`

Python 单体仓库以三个层级发布九个包，依赖方向严格。C7 交付了独立的智能体热路径；C7.1 正式化了
代码/包装器归属；C9 将 bots、gateway 和 channel CLI 提取到
`praisonai-bot`；C10 将 LLM 微调和智能体训练提取到
`praisonai-train`；C11 将浏览器自动化提取到 `praisonai-browser`；
C12 将重型 MCP 宿主提取到 `praisonai-mcp`。
C13 将沙箱后端提取到 `praisonai-sandbox`。
C14 将部署（API、Docker、云）提取到 `praisonai-deploy`。

```mermaid
flowchart TB
  subgraph tier1 [Tier 1 — Core SDK]
    Agents["praisonaiagents<br/>Agent, tools, memory, hooks, protocols"]
  end

  subgraph tier2 [Tier 2 — Terminal + Bot + Train + Browser + MCP + Sandbox + Deploy]
    Code["praisonai-code<br/>run, chat, code, Typer, runtime, LLM"]
    Bot["praisonai-bot<br/>bots, gateway, channel CLI, OS daemon"]
    Train["praisonai-train<br/>LLM fine-tuning, agent training"]
    Browser["praisonai-browser<br/>extension bridge, CDP, Playwright"]
    MCP["praisonai-mcp<br/>MCP server host, auth, capability adapters"]
    Sandbox["praisonai-sandbox<br/>Docker, E2B, Modal, Sandlock backends"]
    Deploy["praisonai-deploy<br/>API, Docker, AWS/Azure/GCP deploy"]
  end

  subgraph tier3 [Tier 3 — Wrapper]
    Wrapper["praisonai<br/>framework_adapters, serve, dashboard"]
  end

  Agents --> Code
  Agents --> Bot
  Agents --> Train
  Agents --> Browser
  Agents --> MCP
  Agents --> Sandbox
  Agents --> Deploy
  Agents --> Wrapper
  Code -.->|"lazy _bot_bridge"| Bot
  Code -.->|"lazy _train_bridge"| Train
  Code -.->|"lazy _browser_bridge"| Browser
  Code -.->|"lazy _mcp_bridge"| MCP
  Code -.->|"lazy _sandbox_bridge"| Sandbox
  Code -.->|"lazy _deploy_bridge"| Deploy
  Code -.->|"lazy _wrapper_bridge"| Wrapper
  Bot -.->|"lazy _code_bridge / _wrapper_bridge"| Code
  Bot -.->|"lazy _wrapper_bridge"| Wrapper
  Train -.->|"lazy _code_bridge / _wrapper_bridge"| Code
```

**PyPI 发布顺序：** `praisonaiagents` → `praisonai-code` + `praisonai-bot` + `praisonai-train` + `praisonai-browser` + `praisonai-mcp` + `praisonai-sandbox` + `praisonai-deploy` → `praisonai`

**向后兼容：** `praisonai.bots`、`praisonai.gateway`、`praisonai.train`、
`praisonai.browser`、`praisonai.mcp_server`、`praisonai.sandbox`、`praisonai.deploy` 及相关 CLI 路径保留为
`alias_package` 垫片，指向 `praisonai_bot.*` / `praisonai_train.*` /
`praisonai_browser.*` / `praisonai_mcp.*` / `praisonai_sandbox.*` / `praisonai_deploy.*`。

| 层级 | 包 | 拥有 | 不得依赖 |
|------|---------|------|-------------------|
| 1 | `src/praisonai-agents/` | Agent、工具、记忆、Hook、`frameworks/` 协议、沙箱协议 | `praisonai`、`praisonai-code`、`praisonai-bot`、`praisonai-train`、`praisonai-browser`、`praisonai-mcp`、`praisonai-sandbox`、`praisonai-deploy` |
| 2a | `src/praisonai-code/` | `run`/`chat`/`code`、Typer、运行时、LLM、工具解析 | **`praisonai` 作为 PyPI 依赖**（仅通过 `_wrapper_bridge` 可选懒加载） |
| 2b | `src/praisonai-bot/` | Bots、gateway、channel CLI、OS 守护进程、gateway 调度器 tick | **`praisonai` 作为 PyPI 依赖**（可选懒加载 `_wrapper_bridge` 用于 jobs/UI） |
| 2c | `src/praisonai-train/` | LLM 微调（Unsloth）、智能体训练、`train` CLI、conda 环境设置 | **`praisonai` 作为 PyPI 依赖**（懒加载 `_code_bridge` 用于旧版调度） |
| 2d | `src/praisonai-browser/` | 扩展桥接、CDP/混合自动化、`browser` CLI | **`praisonai` 作为 PyPI 依赖**（无需；仅依赖 `praisonaiagents`） |
| 2e | `src/praisonai-mcp/` | MCP 服务器宿主、认证、传输、`mcp` CLI | **`praisonai` 作为 PyPI 依赖**（懒加载 `_wrapper_bridge` 用于完整能力注册表） |
| 2f | `src/praisonai-sandbox/` | 沙箱后端（Docker、E2B、Modal、Sandlock、SSH）、`SandboxRegistry` | **`praisonai` 作为 PyPI 依赖**（懒加载 `_code_bridge` 用于 `PluginRegistry`） |
| 2g | `src/praisonai-deploy/` | 部署 API/Docker/云、`deploy` CLI、调度器集成 | **`praisonai` 作为 PyPI 依赖**（通过 `_code_bridge` 懒加载 `_plugin_registry`） |
| 3 | `src/praisonai/` | `framework_adapters/`、serve、dashboard、异步任务 API | — |

### 仓库基础设施（非 PyPI）

保留在 git 检出中、不在任何 tier-2 wheel 中的部署打包：

| 路径 | 运行时归属 | 编排 |
|------|---------------|---------------|
| `src/praisonai-bot/infra/helm/praisonai-gateway/` | `praisonai-bot`（gateway） | C14 `deploy helm` 包装器 |
| `src/praisonai-deploy/infra/helm/praisonai-agents-api/` | 由 C14 生成的 API | C14 交叉链接 |
| `src/praisonai-deploy/infra/compose/agents-stack/` | Docker Compose | `praisonai deploy compose up/down` |
| `src/praisonai-deploy/infra/starters/` | 起始脚手架 | `praisonai deploy create --template` |
| `docker/` | 混合（wrapper/bot 开发栈） | 非 C14——参见 bot 清单中的 `docker/bots/` |

与 C14 相同的边界：Helm/K8s 清单是 **仓库基础设施**，不是 `pip install praisonai-deploy` 的内容。

**配置内核：** 阶段 0 `praisonai/common/` 已跳过；共享配置位于
`praisonai_code/cli/configuration/`，bot 层通过懒加载
`_code_bridge` 访问（参见 `src/praisonai/tests/CONFIG_KERNEL.md`）。

### 依赖规则（已验证）

| 问题 | 答案 |
|----------|--------|
| `praisonai-code` 是否在 `pyproject.toml` 中声明 `praisonai`？ | **否**——仅 `praisonaiagents` + CLI/运行时依赖 |
| `praisonai` 是否声明 `praisonai-code`？ | **是**——单向链，无 PyPI 循环 |
| `praisonai-code` 能否在运行时导入 `praisonai.*`？ | **仅懒加载**，通过 `praisonai_code._wrapper_bridge` 用于可选功能；**不在**智能体热路径上 |
| 独立 `pip install praisonai-code` 是否可用？ | **是**——CI 冒烟验证导入 + `praisonai-code run` 无需包装器 |

### CLI 路由

```mermaid
flowchart LR
  User[User] --> Entry{Entry point}
  Entry -->|pip install praisonai-code| CodeCLI["praisonai-code run/chat/code"]
  Entry -->|pip install praisonai| WrapperCLI["praisonai …"]
  WrapperCLI --> Router["praisonai.__main__"]
  Router --> CodePath["praisonai_code.cli.app"]
  Router --> Legacy["praisonai.cli.main"]
  CodePath --> HotPath["run / chat / code"]
  CodePath --> Bridge{"wrapper_available?"}
  Bridge -->|yes| WrapperCmds["bot, gateway, pairing, …"]
  Bridge -->|no| Hidden["Wrapper commands hidden"]
```

### 导入门控（CI 强制执行）

- **热路径：** `main.py`、`app.py`、`run.py`、`chat.py`、`code.py` 中无模块级 `from praisonai`
- **回归基线：** 最多 50 行直接包装器导入（`scripts/check_c7_imports.sh`；C8 达到 **0**）
- **允许列表：** 仅限已审查文件（`scripts/c7_wrapper_import_allowlist.txt`；C8 后为空）
- **混合审计：** `scripts/audit_hybrid_modules.py`——归位跨层导入路径

### C7 / C7.1 / C8 状态

| 里程碑 | 状态 |
|-----------|--------|
| 独立智能体热路径 | **完成** |
| `_wrapper_bridge` 加固 | **完成** |
| 导入门控 + 允许列表 | **完成** |
| 边界测试 + CI 冒烟 | **完成** |
| C8 反向导入消除（225 → 0 直接导入） | **完成**——参见 [`C8_BACKLOG.md`](src/praisonai/tests/C8_BACKLOG.md) |
| C8.4 main.py 物理分解 | **推迟**（独立史诗） |
| PyPI 包拆分（`praisonai-bot` 等） | **不在范围内** |

---

## 3. 系统概览

```
User/SDK/CLI
  → Workflow Compiler (graph + policy + schemas)
    → Execution Orchestrator (state machine, retries, fallbacks)
      → Tool Runtime (sandbox + approval + capability scope)
      → Model Runtime (provider abstraction + rate/timeout policy)
    → Observability Bus (trace events + metrics + cost)
    → Replay Engine (checkpoint + deterministic re-run)
    → Persistence (session, memory, artifacts, run ledger)
```

### 运行时组件

| 组件 | 职责 | 接口 |
|-----------|---------------|-----------|
| API/CLI 网关 | 接受运行请求，验证配置/配置文件 | `RunRequest`、`RunProfile` |
| 工作流编译器 | 将 YAML/DSL 转换为规范化执行图 | `CompiledGraph` |
| 编排器 | 执行图状态机，支持重试/回退 | `ExecutionState`、`StepTransition` |
| 工具运行时 | 按审批/沙箱策略运行工具 | `ToolCall`、`ToolResult` |
| 模型运行时 | 提供商路由、超时、预算控制 | `ModelRequest`、`ModelResponse` |
| 可观测性总线 | 流式传输结构化事件 + 指标 | `RunEvent` Schema |
| 重放引擎 | 从检查点以确定性输入重启 | `ReplayRequest` |

### 现有架构（Python SDK）

Python SDK 组织为三个可发布层级（参见 [§2](#2-python-three-tier-package-model-c71)）：

- `src/praisonai-agents/` — 核心 SDK（`Agent`、工具、记忆、Hook、协议）
- `src/praisonai-code/` — 终端 CLI（`run`、`chat`、`code`、Typer、运行时、LLM）
- `src/praisonai/` — 包装器（gateway、bots、`framework_adapters/`、集成）

核心执行模块位于 `praisonaiagents`：

- `src/praisonai-agents/praisonaiagents/agent/` — Agent 类、交接、自主性
- `src/praisonai-agents/praisonaiagents/llm/` — 模型运行时，含提供商路由、限流、故障转移
- `src/praisonai-agents/praisonaiagents/tools/` — 工具运行时，含沙箱、审批、重试
- `src/praisonai-agents/praisonaiagents/memory/` — 记忆运行时（内存、SQLite、MongoDB、Mem0 适配器）
- `src/praisonai-agents/praisonaiagents/knowledge/` — 知识管理（索引、检索、分块）
- `src/praisonai-agents/praisonaiagents/workflows/` — 工作流引擎（基于 YAML/SDK 的编排）
- `src/praisonai-agents/praisonaiagents/hooks/`、`src/praisonai-agents/praisonaiagents/bus/` — Hook 系统和事件总线
- `src/p