# PraisonAI Ship (OpenShip) — 开源 PR 审查、管家与审批

[![Star PraisonAI](https://img.shields.io/github/stars/MervinPraison/PraisonAI?style=social)](https://github.com/MervinPraison/PraisonAI)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../../LICENSE)
[![Python 3.10–3.14](https://img.shields.io/badge/python-3.10--3.14-blue.svg)](https://www.python.org/downloads/)

> **喜欢 PraisonAI Ship？** 给 **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)** 点个 Star — MIT 开源，可在 GitHub Actions 或终端中原生运行，支持任意 LLM 或本地 Ollama。

**PraisonAI Ship** *（演示中显示为 OpenShip）* 审查 Pull Request，通过 PR Steward 修复失败的 CI 检查和行内讨论串，并校验仓库自有的审批规则 — 支持任意 LLM 或本地 Ollama — 同时把每个合并决策都留给维护者。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg" />
    <img src="images/architecture-light.svg" alt="PraisonAI Ship 架构" width="880" />
  </picture>
</p>

## 在 GitHub 中观看 PraisonAI Ship 实况

| 1. 安装与初始化（`1:56`） | 2. 从推送到合并的完整演示（`2:39`） |
|---|---|
| [![PraisonAI Ship GitHub 安装与初始化](https://mer.vin/wp-content/uploads/openship/openship-github-setup-guide-thumb.jpg)](https://mer.vin/wp-content/uploads/openship/openship-github-setup-guide.mp4) | [![PraisonAI Ship GitHub 实况演示：从推送到完整合并](https://mer.vin/wp-content/uploads/openship/openship-github-full-push-to-merge-thumb.jpg)](https://mer.vin/wp-content/uploads/openship/openship-github-full-push-to-merge.mp4) |
| 运行 `praisonai-code ship init --github` 生成工作流、策略、审查指南，并同步你的 LLM 密钥。 | 观看真实 PR 从 CI 失败 → 行内发现 → PR Steward 修复并回复讨论串 → 人工合并到 `main`。 |

---

## 选择你的使用方式

PraisonAI Ship 内置于 **`praisonai-code`**（Python `3.10–3.14`，也包含在 `pip install praisonai` 中）。选择你的上手方式：

| 方式 | 安装 | 首个命令 | 跳转到 |
|---|---|---|---|
| **1. GitHub Actions（零服务器）** | `pip install praisonai-code` | `praisonai-code ship init --github` | [GitHub 安装](#1-add-praisonai-ship-to-any-github-repo) |
| **2. 本地终端与任意 CI Runner** | `pip install praisonai-code` | `praisonai-code ship review --dry-run` | [本地与 CI](#2-local-terminal--any-ci-runner) |
| **3. 可视化 Web UI（PraisonAIUI）** | `pip install "praisonai-code[ui]"` | `praisonai-code ship ui` | [可视化 Web UI](#3-visual-web-ui-built-into-praisonai-code) |

<details>
<summary><strong>想用隔离的虚拟环境（macOS Homebrew / Linux PEP 668 / Windows）？</strong></summary>

```bash
# Option A: uv (fastest, works on macOS, Linux, Windows)
uv tool install praisonai-code

# Option B: standard venv (create outside your repo)
python3 -m venv ~/.venvs/openship
source ~/.venvs/openship/bin/activate   # Windows PowerShell: ~\.venvs\openship\Scripts\Activate.ps1
python -m pip install praisonai-code
```

</details>

---

## 1. 将 PraisonAI Ship 添加到任意 GitHub 仓库

**前提条件：** 已登录 GitHub CLI（`gh auth login`），并在 shell 中导出一个 LLM API 密钥（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`GEMINI_API_KEY` 或 `OPENROUTER_API_KEY`）。

```bash
# 1. Install the lean CLI (or `pip install praisonai` for the full suite)
pip install praisonai-code

# 2. Preview locally first (optional): `praisonai-code ship init --dry-run`
#    Scaffold .github/workflows/openship.yml, .praisonai/approvals.yml, and REVIEW.md,
#    AND sync your detected LLM API key secret + OPENSHIP_MODEL to GitHub:
praisonai-code ship init --github
# Custom model/tier: praisonai-code ship init --github --model claude-sonnet-4-6 --effort deep

# 3. Stage the generated files explicitly, inspect the staged diff, then commit and push to main
git add .github/workflows/openship.yml .praisonai/approvals.yml
if [ -f REVIEW.md ]; then git add REVIEW.md; fi
git diff --cached --stat
git commit -m "chore: enable PraisonAI Ship" && git push
```

<p align="center">
  <img src="https://mer.vin/wp-content/uploads/openship/steps/step-00-init.jpg" alt="praisonai-code ship init 就绪输出" width="860" />
</p>

> [!TIP]
> **推送到 `main` 后 GitHub Actions 如何触发**
> 一旦 `.github/workflows/openship.yml` 进入默认分支（`main`），GitHub 会在 **Actions** 标签页中使用内置的 `GITHUB_TOKEN` 启用它（所需的 `permissions:` 已在工作流中声明 — 无需安装 GitHub App 或外部服务器）。
> 每个作业在**符合条件的同仓库 Pull Request 事件**上运行：Fork 和标记为 `openship-stop` 的 PR 会被跳过，草稿可通过 `OPENSHIP_SKIP_DRAFTS=true` 跳过，PR Steward 会监视 `on.workflow_run.workflows` 中配置的 CI 工作流名称（默认为 `CI`、`Tests`、`Smoke`）的失败运行。

<details>
<summary><strong>可选的 GitHub Actions 设置</strong></summary>

1. **Steward 推送修复后自动重跑 CI：** GitHub 内置的 `GITHUB_TOKEN` 会刻意阻止一个工作流触发另一个工作流。如果你希望 PR Steward 推送修复提交后仓库的 `CI` 工作流自动重跑，请添加一个名为 `OPENSHIP_GH_TOKEN` 的可选仓库密钥（一个仓库 Personal Access Token）。
2. **自定义 CI 工作流名称：** `openship.yml` 默认监听名为 `CI`、`Tests` 或 `Smoke` 的工作流失败。如果你的测试工作流名称不同（例如 `Build & Test`），请将其添加到 `.github/workflows/openship.yml` 的 `on.workflow_run.workflows` 中。
3. **跳过草稿 PR：** 如果你希望 OpenShip 等你点击 **Ready for review** 后再运行，请设置仓库变量 `OPENSHIP_SKIP_DRAFTS=true`。

</details>

---

## PraisonAI Ship 在 GitHub 中的工作方式：推送 → 完整合并

在下面的录制演示中，PraisonAI Ship *（显示为 OpenShip）* 审查了一个失败的 PR，推送了针对性修复，并将合并决策留给维护者。

### 第 1 步 · 推送功能分支，GitHub Actions 自动触发

你照常在功能分支上工作并打开 PR（通过 `git push` + GitHub UI 或 `praisonai-code ship --post-review`）。几秒后，仓库的 **Actions** 标签页会运行你的 CI 以及 **OpenShip (Review, Steward & Policy)**：

<p align="center">
  <img src="https://mer.vin/wp-content/uploads/openship/steps/step-01-actions.jpg" alt="GitHub Actions 自动启动 CI 和 OpenShip Review, Steward & Policy" width="860" />
</p>

---

### 第 2 步 · 支柱 1（行内审查）与支柱 3（实时审批表）

打开你的 PR，两样东西已经在等你：
- **支柱 1 — 行内自审查：** 从 `origin/main` 读取 `REVIEW.md`，直接在违规的 diff 行上发布带类型的发现（`important`、`nit`、`pre_existing`）— 此处标记了 `src/calc.py Line 5` 上硬编码的 API token。
- **支柱 3 — 声明式审批：** 从 `origin/main` 评估 `.praisonai/approvals.yml`，并 upsert 一张实时状态表（`observe` 或 `enforce` 模式）以及 `openship/approvals` 提交检查。

| 支柱 1 · 行内 Diff 发现（`REVIEW.md`） | 支柱 3 · 实时审批表（`.praisonai/approvals.yml`） |
|---|---|
| ![支柱 1 在 calc.py 第 5 行的行内审查发现](https://mer.vin/wp-content/uploads/openship/steps/step-02-pillar1-review.jpg) | ![支柱 3 实时 observe 模式审批表](https://mer.vin/wp-content/uploads/openship/steps/step-03-pillar3-approvals.jpg) |

---

### 第 3 步 · 支柱 2（PR Steward）自动修复红色 CI — 附 1 行回滚

当 `CI / unit-tests` 因计算错误而失败时，**PR Steward** 会自动唤醒，检查失败的测试日志，修复 bug，将提交 `da86644` 直接推送到你的 PR 分支，并打印精确的一行 `git revert` 命令，让你始终掌控局面：

<p align="center">
  <img src="https://mer.vin/wp-content/uploads/openship/steps/step-04-steward-ci-fix.jpg" alt="支柱 2 PR Steward 自动修复失败的 CI 并发布 1 行 git revert 命令" width="860" />
</p>

---

### 第 4 步 · PR Steward 修复行内审查讨论串并直接回复

PR Steward 还会解决行内审查讨论串 — 在提交 `1c01022` 中将硬编码 token 替换为 `os.getenv("SHIPPING_API_TOKEN")`，并在原始发现下方的**确切行内讨论串中直接发布 GraphQL 回复**：

<p align="center">
  <img src="https://mer.vin/wp-content/uploads/openship/steps/step-05-inline-reply.jpg" alt="PR Steward 用 os.getenv 替换硬编码密钥并在行内审查讨论串中回复" width="860" />
</p>

---

### 第 5 步 · 你验证、标记就绪并点击合并

OpenShip **从不自行合并，也从不自行批准**。你审查完自动修复后，将 PR 从 **Draft → Open** 翻转并点击 **Merge pull request** — 干净地落入 `main`，带有紫色 **Merged** 徽章和完整的 GitHub 审计轨迹：

| 就绪审查（`Draft → Open`）与合并按钮 | 完整合并到 `main`（`Merged` 徽章） |
|---|---|
| ![人工点击 Merge pull request 按钮](https://mer.vin/wp-content/uploads/openship/steps/step-06-ready-merge.jpg) | ![PR #4 干净合并到 main，带紫色 Merged 徽章](https://mer.vin/wp-content/uploads/openship/steps/step-07-merged.jpg) |

---

## PR 评论控制（随时在任何 PR 上使用）

直接从任意 GitHub Pull Request 评论控制 OpenShip：

| 在 PR 上评论 | OpenShip 执行的操作 |
|---|---|
| `@praisonai review` | 对最新 diff 重新运行支柱 1 行内自审查 |
| `@praisonai steward` | 触发一次新的 PR Steward 检查（检查、冲突、讨论串） |
| `@praisonai <instruction>` | 运行 PR Steward 应用你请求的更改并推送提交 |
| `@praisonai stop` *（或标签 `openship-stop`）* | 暂停该 PR 上的自动化 OpenShip 运行 |
| `@praisonai resume` | 恢复 PR Steward 并清除熔断暂停 |

---

## 2. 本地终端与任意 CI Runner

在推送前于任意 Git 工作树上本地运行 OpenShip — `--dry-run` 期间零 API 调用：

```bash
# Check git, gh auth, LLM keys / Ollama, UI, and repo workflow files in one command
praisonai-code ship check

# Preview the changed files without calling any LLM
praisonai-code ship review --dry-run

# Option A — Cloud LLM (uses OPENAI_API_KEY, ANTHROPIC_API_KEY, GEMINI_API_KEY, or OPENROUTER_API_KEY):
praisonai-code ship review

# Option B — 100% Local Ollama (free, offline after one-time pull):
ollama pull qwen3.5:9b && praisonai-code ship review --model ollama/qwen3.5:9b --effort low

# Commit, push, open a draft PR, and post inline self-review (never merges)
praisonai-code ship --dry-run         # preview plan first
praisonai-code ship --post-review     # execute
```

- **交互式斜杠命令**（在 `praisonai code` / `praisonai chat` 中）：`/ship --dry-run`、`/ship check`、`/steward`、`/approvals --json`。
- **任意 CI Runner（GitHub Actions、GitLab CI、CircleCI、Buildkite、Jenkins）：**
  ```bash
  praisonai-code ship "$PR_NUMBER" --effort deep --post-review      # inline diff review
  praisonai-code steward "$PR_NUMBER" --once                        # single CI/thread fix cycle
  praisonai-code approvals "$PR_NUMBER" --enforce --json            # declarative policy gate
  ```

---

## 3. 可视化 Web UI（内置于 `praisonai-code`）

无需单独构建前端或仓库 — `praisonai-code` 自带原生 `praisonaiui.plugins` 入口点，支持自动浅色/深色模式和移动端布局：

```bash
pip install "praisonai-code[ui]"
praisonai-code ship ui
```

打开 **http://127.0.0.1:8765**，包含 4 个聚焦页面：**Overview**（PR 队列、4 阶段流水线步骤条、严重性图表、时间线）、**Self-Review**（diff 查看器 + 任意 LLM/Ollama 上的实时 AI 审查）、**PR Steward**（检查、讨论串、3 次尝试熔断器、回滚助手）和 **PR Policy**（`.praisonai/approvals.yml` 裁决 + observe 审计）。自定义端口/主机/聊天选项：`aiui openship serve --port 9000 --with-chat`。

---

## PraisonAI Ship vs Claude Ship

| 能力 | PraisonAI Ship（`praisonai-code`） | Claude Ship |
|---|---|---|
| **支柱 1 — 自审查** | **行内 PR diff 评论**、来自基础分支的仓库 `REVIEW.md`、对抗性验证（`deep`/`high`+）、带类型的严重性（`important` / `nit` / `pre_existing`）、**`quick` / `standard` / `deep`（`low`..`max`）层级**、`@praisonai review` | 内置行内审查 + `REVIEW.md` + Quick/Standard/Deep |
| **支柱 2 — PR Steward** | 修复失败的 CI（`workflow_run`）、合并冲突（`pull_request_target`）、**行内审查讨论串（含直接讨论串回复）** 和 `@praisonai` 指令；**无状态 3 次尝试熔断器**；`@praisonai stop` / `resume` / `steward` / `openship-stop`；`git revert <sha>` 评论；可选 `OPENSHIP_SKIP_DRAFTS=true` | 内置 PR steward |
| **支柱 3 — 声明式审批** | `.praisonai/approvals.yml`（`observe` / `enforce` 模式、`protected_paths`、路径范围规则，严格从 `origin/<base>` 加载，**upsert 实时 PR 状态评论** + `openship/approvals` 检查） | 声明式审批（允许机器人自动批准） |
| **直接在 GitHub 中运行** | **免费 1 命令 GitHub Actions 安装**（`praisonai-code ship init --github` — 零外部服务器、零厂商费用，支持 ZDR/私有 runner） | 托管 Claude GitHub App（Team/Enterprise 付费） |
| **LLM 支持** | **任意 LLM**（OpenAI、Anthropic、Gemini、OpenRouter、vLLM、LM Studio、**100% 本地 Ollama**） | 仅 Anthropic Claude |
| **可视化 Web UI** | **内置 PraisonAIUI 插件**（`praisonai-code ship ui` — Overview、Self-Review、PR Steward、PR Policy） | claude.ai Web 设置 |
| **许可证** | **MIT 开源**（可检查、自托管、扩展 — 直接内置于 `praisonai-code`） | 专有 |
| **人在回路** | **默认草稿 PR；从不合并、批准或强制推送** | 人工合并 |

## Python API

参见 [`examples/ship_python.py`](examples/ship_python.py