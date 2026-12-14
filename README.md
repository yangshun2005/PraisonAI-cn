

> **[中文化] PraisonAI**
>
> 此项目是 [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) 的中文翻译版本。
> - 原项目 Stars: 10373
> - 主语言: Python
> - 许可证: MIT
> - 翻译日期: 2026-12-14
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

PraisonAI 是一个 Python 的 AI Agent 框架，核心卖点是「AI agents that run on your own computers, even fully offline」——即可以在自己的机器上、甚至完全离线运行 AI 智能体。它提供 Agents（团队、工作流、记忆、工具）、Bot（接入 Telegram/Discord/Slack/WhatsApp）、Code（终端里读写代码的 agent）、MCP（接入 Cursor、Claude Desktop 等 MCP 客户端）、Train（在自有 GPU 上微调开源模型）等模块，解决的是「想用 AI agent 但希望数据留在本地、不依赖云端 API」的需求。

### 快速上手（最短路径）

1. 安装完整包（含本地模型支持）：
   ```bash
   pip install praisonai
   ```
   若只要轻量核心库，改用 `pip install praisonaiagents`，代码里写 `from praisonaiagents import Agent`。
2. 二选一配置模型来源：
   - 用云端模型（以 OpenAI 为例）：`export OPENAI_API_KEY="your-api-key"`
   - 或完全离线：先启动 Ollama（应用，或在另一终端 `ollama serve`），再 `ollama pull llama3.2`，并 `export DO_NOT_TRACK=true`（保持遥测关闭）。
3. 写第一个 agent（离线版示例，云端版去掉 `model=` 参数即可）：
   ```python
   from praisonai import Agent

   agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
   print(agent.start("Why is the sky blue?"))
   ```
4. 运行该 Python 文件，观察输出。
5. （可选）想用一行脚本安装独立 CLI，README 给出：`curl -fsSL https://raw.githubusercontent.com/MervinPraison/PraisonAI/main/install.sh | sh`，它会通过 `uv tool` 或 `pipx` 装到隔离环境并暴露全局 `praisonai` 命令。

### 环境要求

- **操作系统**：原文未明确列出支持的系统；`install.sh` 通过 `uname -s` / `uname -m` 检测平台，说明面向类 Unix 环境（具体支持范围原文未说明）。
- **硬件**：无特殊硬件要求；若要本地跑模型，需能运行 Ollama 的机器（原文未给出具体配置门槛）。Train 模块需自有 GPU（原文提及「on your own GPUs」，未给具体型号）。
- **依赖**：Python（版本要求原文未说明）；离线方案需安装 [Ollama](https://ollama.com)；独立 CLI 安装方式依赖 `uv` 或 `pipx`（脚本会自动检测/引导）。
- **网络**：离线运行需在仍有网络时先 `pip install` 并 `ollama pull` 模型，之后可完全断网。国内网络环境可能需要为 pip / Ollama 模型下载更换镜像源或加速。

### 常见坑与注意事项

- **离线 ≠ 零准备**：必须在有网时先装包、先 `ollama pull` 模型，之后才能断网运行；漏了这步会失败。
- **API Key 与本地模型二选一**：用云端 provider 需设置对应 key（如 `OPENAI_API_KEY`）；用 Ollama 则无需 key，但模型名要写成 `ollama/llama3.2` 这种带前缀的形式。
- **远程 Ollama 要指定地址**：Ollama 跑在局域网另一台机器时，需传 `base_url`（或设 `OLLAMA_API_BASE`），否则默认连本机。vLLM / LM Studio 同理，分别用 `hosted_vllm/`、`lm_studio/` 前缀加 `base_url`。
- **包名别搞混**：`praisonai` 是完整包，`praisonaiagents` 是轻量核心；只装核心库时，本地模型支持需额外 `pip install "praisonaiagents[llm]"`。

---



---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/images/logo_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset=".github/images/logo_light.png" />
    <img alt="PraisonAI Logo" src=".github/images/logo_light.png" width="250" />
  </picture>
</p>

<!-- mcp-name: io.github.MervinPraison/praisonai -->

<p align="center">
<a href="https://github.com/MervinPraison/PraisonAI"><img src="https://static.pepy.tech/badge/PraisonAI" alt="总下载量" /></a>
<a href="https://github.com/MervinPraison/PraisonAI"><img src="https://img.shields.io/github/v/release/MervinPraison/PraisonAI" alt="最新稳定版本" /></a>
<a href="https://github.com/MervinPraison/PraisonAI"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="许可证" /></a>
</p>

# PraisonAI

**运行在你自己的电脑上的 AI 智能体，甚至完全离线。**

[200 万+ 下载量](https://pepy.tech/projects/praisonai) · [9.3K stars](https://github.com/MervinPraison/PraisonAI) · [过去一年 600+ 个发布版本](https://github.com/MervinPraison/PraisonAI/releases) · [80+ 贡献者](https://github.com/MervinPraison/PraisonAI/graphs/contributors) · MIT

<table>
<tr>
<td colspan="3">
<b>私有 AI</b> <i>（早期访问）</i><br />
私有 AI，靠一个个任务赢得信任。每个任务只有通过测试后才会迁移到你自己的 AI。如果质量下滑，会自动迁回，每一步都有记录可供监管机构查验。面向银行、保险公司和医院。<br />
<a href="https://praison.ai/enterprise/"><img src=".github/images/readme/talk-to-us.svg" alt="联系我们" width="168" height="40" align="right" /></a>
<a href="#交接如何运作早期访问">交接如何运作</a> · <a href="#最新动态">最新动态</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="src/praisonai-agents"><b>Agents</b></a><br />
<sub>Python 智能体框架：团队、工作流、记忆、工具。</sub><br />
<code>pip install praisonaiagents</code><br />
<a href="#快速开始">你的第一个智能体</a>
</td>
<td width="33%" valign="top">
<a href="src/praisonai-bot"><b>Bot</b></a><br />
<sub>你的智能体在 Telegram、Discord、Slack 和 WhatsApp 上 7×24 小时运行。</sub><br />
<code>pip install "praisonai-bot[gateway,bot]"</code><br />
<code>praisonai-bot onboard</code>
</td>
<td width="33%" valign="top">
<a href="src/praisonai-code"><b>Code</b></a><br />
<sub>终端里的智能体，可读取和编辑你的代码。</sub><br />
<code>pip install praisonai-code</code><br />
<code>praisonai-code code</code>
</td>
</tr>
<tr>
<td valign="top">
<a href="src/praisonai-mcp"><b>MCP</b></a><br />
<sub>在 Cursor、Claude Desktop 等 MCP 客户端中使用你的智能体和工具。</sub><br />
<code>pip install praisonai-mcp</code><br />
<code>praisonai-mcp connect cursor</code>
</td>
<td valign="top">
<a href="src/praisonai-train"><b>Train</b></a><br />
<sub>在你自己的 GPU 上微调开源模型，并用历史运行记录训练智能体。</sub><br />
<code>pip install "praisonai-train[llm]"</code><br />
<code>praisonai-train --help</code>
</td>
<td valign="top">
<b>全部功能</b><br />
<sub>CLI、机器人、仪表盘和集成，一次安装。</sub><br />
<code>pip install "praisonai[dashboard]"</code><br />
<code>praisonai setup</code>
</td>
</tr>
</table>

<p align="center">
  <img src=".github/images/readme/offline-ollama.gif" alt="一个终端：offline.py 用模型 ollama/llama3.2 创建 Agent，API key 显示为 none，智能体在三秒内回答了天空为什么是蓝色" width="800" />
  <br />
  <sub>用 <code>pip install praisonai</code> 的真实运行：通过 Ollama 使用本地 Llama 3.2 模型，未设置 API key。</sub>
</p>

## 各部分如何协同

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/images/readme/architecture-dark.svg" />
    <img src=".github/images/readme/architecture-light.svg" alt="左侧是聊天应用和你的工具，连接到中间的 PraisonAI：Agents 核心，以及 Bot、Code、MCP 和 Train。右侧是云端模型或完全离线运行的你自己的模型。底层是面向受监管团队的私有 AI：监控、测试、交接、回滚、记录。" width="880" />
  </picture>
</p>

## 快速开始

为任意受支持的提供商设置密钥（此处以 OpenAI 为例），或跳过密钥，像下一节那样使用本地模型。

```bash
pip install praisonai
export OPENAI_API_KEY="your-api-key"
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.")
print(agent.start("In two sentences, why do some companies keep their data on their own computers?"))
```

只想要轻量核心？`pip install praisonaiagents`，然后写 `from praisonaiagents import Agent`；其余代码相同。

## 完全离线运行

用 [Ollama](https://ollama.com) 在你自己的电脑上运行同一个智能体。无需 API key，提示词和回答都留在本机。

在有网络时安装包并拉取模型；之后智能体完全无需网络即可运行。`pip install praisonai` 已包含本地模型支持；如果只用核心库，请用 `pip install "praisonaiagents[llm]"`。

```bash
# 先启动 Ollama（应用，或在另一个终端运行 "ollama serve"）
ollama pull llama3.2
export DO_NOT_TRACK=true   # 关闭遥测（除非你主动开启，PraisonAI 不会发送任何遥测）
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
print(agent.start("Why is the sky blue?"))
```

如果 Ollama 运行在局域网内的另一台电脑上，传入 `base_url`（或设置 `OLLAMA_API_BASE`）：

```python
agent = Agent(instructions="...", model="ollama/llama3.2", base_url="http://192.168.1.10:11434")
```

vLLM 和 LM Studio 用法相同：使用 `hosted_vllm/`（vLLM）或 `lm_studio/`，并传入你服务器的 `base_url`。更多内容见 [Ollama 指南](https://praison.ai/docs/models/ollama) 和 [模型文档](https://praison.ai/docs/models)。

## 你可以构建什么

<table>
<tr>
<td width="33%" valign="top">
<a href="https://praison.ai/docs/cli/bot"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/images/ui/bot-desktop-dark.webp" /><img src=".github/images/ui/bot-desktop-light.webp" alt="PraisonAI Bot 报告 Telegram 和 Slack 已连接" /></picture></a><br />
<b>机器人</b><br /><sub>Telegram、Discord、Slack 和 WhatsApp，带记忆。<a href="https://praison.ai/docs/features/bot-gateway">网关</a></sub>
</td>
<td width="33%" valign="top">
<a href="https://praison.ai/docs/concepts/claw"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/images/ui/claw-desktop-dark.webp" /><img src=".github/images/ui/claw-desktop-light.webp" alt="PraisonAI 仪表盘，左侧是聊天，右侧是画布" /></picture></a><br />
<b>仪表盘</b><br /><sub>聊天、智能体、记忆、知识和渠道，一个应用全搞定。</sub>
</td>
<td width="33%" valign="top">
<a href="https://praison.ai/docs/cli/mcp"><img src=".github/images/readme/mcp-connect.gif" alt="一个终端：praisonai-mcp connect cursor 写入 Cursor MCP 配置，并报告 praisonai 的 85 个工具已就绪" /></a><br />
<b>在 Cursor 中使用你的智能体</b><br /><sub><code>praisonai-mcp connect cursor</code>：85 个工具，一条命令。真实运行。</sub>
</td>
</tr>
<tr>
<td valign="top"><b><a href="https://praison.ai/docs/concepts/agentflow">多智能体团队</a></b><br /><sub>交接、路由、并行、循环和重复。</sub></td>
<td valign="top"><b><a href="https://praison.ai/docs/concepts/memory">记忆与 RAG</a></b><br /><sub>记忆、知识和会话，起步零额外依赖。</sub></td>
<td valign="top"><b><a href="https://praison.ai/docs/tools/tools">工具与 MCP</a></b><br /><sub>你自己的 <code>@tool</code> 或任意 MCP 服务器。</sub></td>
</tr>
<tr>
<td valign="top"><b><a href="https://praison.ai/docs/cli/code">编码智能体</a></b><br /><sub>终端中的 <code>praisonai code</code>、<code>run</code> 和 <code>chat</code>。</sub></td>
<td valign="top"><b><a href="https://praison.ai/docs/features/browser-agent">浏览器自动化</a></b><br /><sub>替你使用网站的智能体。</sub></td>
<td valign="top"><b><a href="https://praison.ai/docs/features/sandbox">沙箱</a></b><br /><sub>在 Docker、E2B、Modal 等中运行工具。</sub></td>
</tr>
<tr>
<td valign="top"><b><a href="https://praison.ai/docs/train">微调</a></b><br /><sub>用你自己的历史工作训练开源模型。</sub></td>
<td valign="top"><b><a href="#使用-yaml无需代码">YAML，无需代码</a></b><br /><sub>用一个文件定义智能体和工作流。</sub></td>
<td valign="top"><b><a href="https://praison.ai/docs/deploy">部署</a></b><br /><sub>将智能体作为 API 发布或部署到云端。</sub></td>
</tr>
</table>

> **开源产品** — 直接构建在 PraisonAI 之上，零重复代码：
> **[PraisonAI Ship](products/openship/)** *(OpenShip)* — 开源 PR 交付、自审、PR Steward，以及在任何 LLM 或本地 Ollama 上使用声明式 `.praisonai/approvals.yml`（仅创建草稿 PR；绝不合并）。浏览全部 [`products/`](products/)。

## 五层智能体栈

大多数框架只给你一两层，其余留作课后作业。PraisonAI 覆盖**全部五层**——外加决定智能体实际*在哪里*运行的外层。

每一层包裹内层。当智能体行为异常时，这一层会告诉你该往哪里查。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/images/readme/stack-dark.svg" />
    <img src=".github/images/readme/stack-light.svg" alt="五个嵌套层：Prompt 在 Context 内，Context 在 Harness 内，Harness 在 Loop 内，Loop 在 Graph 内，全部在 Managed Agents 内" width="880" />
  </picture>
</p>

| 层 | 它回答的问题 | PraisonAI |
|:--|:--|:--|
| **1 · Prompt** | 我说清楚了吗？ | `instructions=`、`role`/`goal`/`backstory`、`output=`、`templates=` |
| **2 · Context** | 窗口里是正确的内容吗？ | `memory=`、`knowledge=`、`context=`、交接 `ContextPolicy` |
| **3 · Harness** | 它能行动，并能被检查吗？ | `tools=`、`MCP()`、`guardrails=`、`approval=`、`hooks=`、`sandbox=` |
| **4 · Loop** | 什么时候停止？ | `execution=ExecutionConfig(...)`、`reflection=`、`autonomy=`、死循环检测 |
| **5 · Graph** | 谁在何时运行，谁检查谁？ | `AgentFlow`、`route()`、`parallel()`、`loop()`、`repeat()` |
| **⬡ Managed** | *它实际在哪里运行？* | `tools_run_on="docker"`——工具共用一个沙箱，或 `run_on="anthropic"` 让整个智能体迁移 |

<details>
<summary><strong>查看每一层和 Managed Agents 的示例</strong></summary>

### 第 1 层 · Prompt — *我说清楚了吗？*

角色、指令、示例、输出格式。

```python
from praisonai import Agent

agent = Agent(
    role="Senior Data Analyst",
    goal="Turn raw numbers into decisions",
    output="verbose",              # markdown-formatted output
)
agent.start("Summarise Q3 revenue trends")
```

### 第 2 层 · Context — *窗口里是正确的内容吗？*

写入、选择、压缩、隔离——四种上下文操作，各一个参数。

```python
from praisonai import Agent

agent = Agent(
    instructions="You are a support engineer.",
    memory={"user_id": "u-42"},    # write    — persists across runs (needs a user_id)
    knowledge=["docs/"],           # select   — retrieves only what's relevant
    context="summarize",           # compress — auto-compacts before the limit
)
```

> **隔离**是 `handoffs=[specialist]`——子智能体继承最近几条消息和工具的交集，而不是你的完整对话记录。[📖 交接](https://praison.ai/docs/concepts/handoffs)

### 第 3 层 · Harness — *它能行动，并能被检查吗？*

*智能体 = 模型 + Harness。* 工具调度，加上行动前引导的指南和行动后观察的传感器。

```python
from praisonai import Agent, MCP, tool

@tool
def deploy(env: str) -> str:
    """Deploy the current build to an environment."""
    return f"Deployed to {env}"

agent = Agent(
    name="ReleaseEngineer",
    instructions="You are a release engineer.",
    tools=[deploy, MCP("npx -y @modelcontextprotocol/server-filesystem /tmp")],
    approval=True,                 # guide — human gate before risky tools run
)
agent.start("Deploy to staging, then list the files you can read")
```

### 第 4 层 · Loop — *什么时候停止？*

硬性迭代上限、预算上限、无进展检测和完成检查——每个刹车都是显式的。

```python
from praisonai import Agent, ExecutionConfig

agent = Agent(
    instructions="Fix the failing tests.",
    execution=ExecutionConfig(max_iter=30, max_budget=0.50, on_budget_exceeded="stop"),
    autonomy=True,                 # required to drive the loop with run_autonomous()
)
result = agent.run_autonomous("Refactor the auth module", max_iterations=5)

print(result.completion_reason)
# goal | no_tool_calls | max_iterations | timeout | doom_loop | needs_help | error
# (with on_budget_exceeded="stop", hitting the cap raises BudgetExceededError,
#  surfaced here as completion_reason="error")
```

> **死循环检测默认开启。** 重复的相同工具调用和 A→B→A→B 振荡会被捕获——而输出持续变化的轮询器则不会。[📖 死循环检测](https://praison.ai/docs/features/doom-loop-detection)

### 第 5 层 · Graph — *谁在何时运行，谁检查谁？*

拓扑作为可版本化的构建产物：提示链、路由、并行化、编排者-工作者。

```python
from praisonai import AgentFlow
from praisonai import route, parallel, repeat

flow = AgentFlow(steps=[
    classifier,
    route({"bug": [bug_agent], "feature": [feature_agent], "default": [triage]}),
    parallel([reviewer, tester]),                      # fan out, join automatically
    repeat(editor, until=lambda ctx: "approved" in ctx.previous_result.lower(),
           max_iterations=3),                          # evaluator–optimizer
])
flow.run("Ticket #123: login fails on Safari")
```

> 同一个图完全可以用 YAML 表达，无需任何 Python。[📖 AgentFlow](https://praison.ai/docs/concepts/agentflow)

### ⬡ 栈之外：Managed Agents — *