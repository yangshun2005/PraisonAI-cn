# Agent 指令

你正在参与 PraisonAI 项目。

## 项目准则
- 遵循现有代码风格和约定
- 回复简洁、有帮助
- 充分测试实现
- 确保与现有 API 向后兼容
- 遵循协议驱动设计。使用路由表找到所属包，依赖方向见 [ARCHITECTURE.md](ARCHITECTURE.md) §2。
- 在包之间移动代码时，保留旧的 `praisonai.*` 导入和 CLI 入口点。参见 [Python SDK 指南](src/praisonai-agents/AGENTS.md) §2.3 和 [shim 辅助工具](src/praisonai/praisonai/cli/_shim.py)。
- 审查 PR 或 Issue 时，评估改动针对的是框架关注点还是用户目标，并据此设计其接口（参数、命名、默认值）
- 本包的目标是保持**轻量且强大**。在每个阶段做批判性审查——分诊 Issue 时、规划修复时、审查/实现 PR 时。拒绝为加功能而扩大范围：如果某项能力已存在（例如通过现有 Agent 参数如 `instructions`/`backstory`/`tools`/`hooks`/`memory`），优先使用它而非新增 API 接口。改动必须真正增强 SDK（更简单、更健壮、更易用）——不要添加没有实际使用者的开关、参数、模块或导出，也不要添加仅重复现有行为的代码。

## Issue 与 PR 路由

Python 改动请阅读 [Python SDK 指南](src/praisonai-agents/AGENTS.md)；涉及包边界时阅读链接的清单文件。在所列包目录下运行以下命令，并对任何改动的旧入口点运行包装器兼容性测试。测试隔离和实时测试要求见 Python SDK 指南 §9。

| 领域 | 源码 | 包指南与验证 |
|------|--------|---------------------------------|
| Python 核心 SDK 与协议（`praisonaiagents`） | [src/praisonai-agents/](src/praisonai-agents/) | `pytest tests/unit/` |
| 包装器、经典 CLI、集成、serve 与 dashboard（`praisonai`） | [src/praisonai/](src/praisonai/) | `pytest tests/unit/` 或受影响的测试套件 |
| Agentic 终端 CLI 与 OpenShip 运行时（`praisonai-code`） | [src/praisonai-code/](src/praisonai-code/) | Python SDK 指南 §2.3 和 `pytest tests/unit/` |
| Bot 与网关（`praisonai-bot`） | [src/praisonai-bot/](src/praisonai-bot/) | Python SDK 指南 §12、[C9 清单](src/praisonai/tests/PRAISONAI_BOT_MANIFEST.md)、`pytest tests/unit/` |
| 微调与 Agent 训练（`praisonai-train`） | [src/praisonai-train/](src/praisonai-train/) | [C10 清单](src/praisonai/tests/PRAISONAI_TRAIN_MANIFEST.md)、`pytest tests/unit/` |
| 浏览器自动化（`praisonai-browser`） | [src/praisonai-browser/](src/praisonai-browser/) | [C11 清单](src/praisonai/tests/PRAISONAI_BROWSER_MANIFEST.md)、`pytest tests/browser/` |
| MCP 服务器宿主（`praisonai-mcp`） | [src/praisonai-mcp/](src/praisonai-mcp/) | [C12 清单](src/praisonai/tests/PRAISONAI_MCP_MANIFEST.md)、`pytest tests/unit/ tests/mcp_server/` |
| 沙箱后端（`praisonai-sandbox`） | [src/praisonai-sandbox/](src/praisonai-sandbox/) | [C13 清单](src/praisonai/tests/PRAISONAI_SANDBOX_MANIFEST.md)、`pytest tests/ -m 'not network and not local_service'` |
| 部署（`praisonai-deploy`） | [src/praisonai-deploy/](src/praisonai-deploy/) | [C14 清单](src/praisonai/tests/PRAISONAI_DEPLOY_MANIFEST.md)、`pytest tests/ -m 'not network and not local_service'` |
| TypeScript 与 JavaScript SDK（npm `praisonai`） | [src/praisonai-ts/](src/praisonai-ts/) | [TypeScript SDK 指南](src/praisonai-ts/AGENTS.md)、`npm run build && npm test` |
| Rust SDK 与 CLI | [src/praisonai-rust/](src/praisonai-rust/) | [Rust SDK 指南](src/praisonai-rust/AGENTS.md)、`cargo test --workspace` |
| 桌面应用 | [src/praisonai-desktop/](src/praisonai-desktop/) | [桌面 CI](.github/workflows/desktop.yml) 和 [发布检查](.github/workflows/desktop-release.yml) |
| 移动应用 | [src/praisonai-mobile/](src/praisonai-mobile/) | [移动 CI](.github/workflows/mobile.yml)，包括应用使用的 TypeScript SDK 构建 |
| Agent 可调用工具与新增厂商 `*_tools.py` | [PraisonAI-Tools](https://github.com/MervinPraison/PraisonAI-Tools) | 在 PraisonAI-Tools 中添加新厂商工具。现有核心工具为遗留代码。运行仓库测试。 |
| 生命周期插件与可选沙箱扩展 | [PraisonAI-Plugins](https://github.com/MervinPraison/PraisonAI-Plugins) | 生命周期 Hook 使用 `praisonai.plugins`，可选沙箱后端使用 `praisonai.sandbox`。参见 Python SDK 指南 §6.2 并运行插件仓库测试。 |
| 远程 MCP 连接器预设 | [PraisonAI-Connectors](https://github.com/MervinPraison/PraisonAI-Connectors) | 在此编写端点清单。将校验过的快照同步到 `praisonai-mcp`，后者负责配置、传输和原生认证。 |
| 可移植 Agent Skills 内容 | [PraisonAI-Skills](https://github.com/MervinPraison/PraisonAI-Skills) | 在此编写并校验 `SKILL.md` 文件夹。核心负责发现和校验。`praisonai-code` 负责 skills CLI。 |
| 文档 | [PraisonAIDocs](https://github.com/MervinPraison/PraisonAIDocs) | `nav-check` |

TS/JS 的 Issue 和 PR，务必阅读 TypeScript SDK 指南。在本 monorepo 中实现修复。**Sync to praisonai-js** 工作流会从此处更新 [npm 镜像](https://github.com/MervinPraison/praisonai-js)。改动应用使用的 SDK 导出时，需包含移动 CI。

## 审查 Pull Request

- 每小时队列审查和合并验证使用 [PR 维护手册](.github/PR_MAINTENANCE.md)。
- 使用 `main` 上的审查说明，并记录你审查的 PR head SHA。阅读完整 diff 及受影响各包的指南。
- 追踪对公共 API、依赖、入口点或共享协议的改动，到消费它们的包和遗留路径。
- 报告可操作的发现，附文件和行号引用。列出运行了哪些测试、结果及任何不可用的检查。绿色分片只覆盖其收集的测试。
- SDK 价值评级：**Strong** 表示所属包有实质性、有证据的用户或框架收益；**Marginal** 表示收益有限或证据不足；**Insufficient** 表示重复行为、API 接口不合理或改错了包。合并就绪状态与 SDK 价值分开报告。
- 仅审查的请求保持只读。仅在要求时应用或推送修复。
- **Claude Assistant** 自动分诊首次外部报告者新开的 Issue（`NONE`，只读），使用 `main` 上的根指南和包指南，并发布 Actions 运行摘要链接。已建立贡献者（`OWNER`/`MEMBER`/`COLLABORATOR`/`CONTRIBUTOR`）开的 Issue 或被所有者标记 `claude` 的 Issue 自动运行 `fix-issue` 并开启待审查 PR。同仓库非草稿 PR 指向 `main` 时，使用 `main` 的可信策略自动运行只读 `review-pr`；所有者在同仓库开放 PR 上的 `@claude` 评论会在 PR 分支上运行 `fix-pr`。每日 UTC 默认上限为 20 次自动 Issue 运行（`vars.CLAUDE_MAX_DAILY_RUNS`）和 50 次自动 PR 审查运行（`vars.CLAUDE_MAX_DAILY_PR_REVIEWS`）。较早的活跃 PR 运行在设置阶段预留名额。已完成的运行若其 `Run Claude` 步骤已启动则计一次。手动 `workflow_dispatch` 和所有者 `@claude` 评论不受上限限制。
- 所有者也可从 `main` 手动派发 `triage-issue`、`review-pr`（对特定 PR 提交给出建议性 SDK 价值评级）、`fix-issue` 或 `fix-pr`。提供 `validation` 命令以在发布前运行受影响包的测试。省略该命令时，PR CI 检查会在打开的 PR 上自动运行。

## 构建之前

写代码前先检查这些。任一检查失败，就移动代码或放弃改动。

- **包与层级。** 使用上面的路由表。Tier 1 `praisonaiagents` 仅包含协议、Hook、基类和轻量适配器。重型代码放入 Tier 2 包或包装器。
- **依赖方向。** Tier 2 包只依赖 `praisonaiagents`，绝不依赖 `praisonai` 包装器或其他 Tier 2 包。通过惰性 `_*_bridge` 模块访问其他层级。`src/praisonai/tests/unit/test_tier_dependencies.py` 强制执行此规则。
- **先复用再新增。** 是否已有 Agent 参数、配置对象、Hook 或工具实现该功能？有则不要新增参数、模块或导出。
- **新扩展点。** 先在该模块的 `protocols.py` 中编写 `XProtocol`，再写适配器。
- **新 Agent 参数。** 在 `config/agent_init.py` 中解析（`resolve_agent_<param>`），使用 `False` / `True` / `XConfig`。
- **导入。** 模块级不得有可选依赖，`__init__.py` 中不得有重型内容。
- **速度。** 改动 `Agent.__init__` 或 `config/agent_init.py` 时，前后各运行 `benchmarks/simple_benchmark.py` 和 `benchmarks/import_time.py`。两者均不得变慢。

## Pull Request 规则

- 每个 PR 都基于 `main`。绝不要基于另一个 PR 的分支：合并到父分支的子 PR 不会到达 `main`。
- PR 保持小而可独立测试。目标为最多 5 个非测试文件，新增或删除的非测试行总计少于 100 行。
- 编辑相同行的 PR（例如同一个排序导入）合并为一个 PR 或逐个合入。
- 维护者在合并前验证当前 head SHA 的检查和审查。以草稿形式开启以保留 PR 供人工审查。
- 一起合并多个 PR 前，先在临时 worktree 中合并并运行每个受影响的测试文件；两个绿色 PR 一起可能破坏 `main`。
- 没有弃用周期不得移除功能。优先使用委托、shim 或别名。
- 守卫和棘轮测试（`tests/unit/named_loggers/`、`test_silent_except_ratchet.py`、`tests/unit/contract/`、`tests/unit/security/`、`tools/test_outbound_fetch_guard.py`、`test_tier_dependencies.py`）编码了决策。修代码，不修守卫。

## 安全

- 仅通过私有安全公告报告和讨论漏洞，如 `SECURITY.md` 所述。不要在公开 Issue、PR 标题、PR 正文或提交信息中描述未修复的漏洞；使用中性标题。
- 修复整类问题，而非单个输入：路径检查、URL 检查、绑定默认值或审批门应放在一个共享辅助函数中，并配覆盖所有调用方的测试。
- 新网络服务器默认绑定回环地址（`127.0.0.1`）；非回环绑定需要认证。

每个关注点使用共享辅助函数；不要写一次性检查：

| 关注点 | `praisonaiagents` 中的共享辅助函数 |
|---|---|
| 服务器绑定与令牌 | `require_bind_token`、`token_matches`（`agent/launch_security.py`） |
| 来自模型、对端或项目文件的路径 | `resolve_inside`（`tools/path_safety.py`） |
| 来自模型或对端的出站 URL | `safe_fetch`、`safe_stream`（`tools/url_safety.py`） |
| 从项目文件夹读取的设置 | `key_allowed`、`drop_project_trust_keys`（`config/trust.py`） |
| 项目文件中指定的 MCP 服务器 | `mcp/trust.py`（用户配置中的 `mcp.trusted_servers`） |
| 有外部副作用的工具 | 声明其需要审批；`tests/unit/approval/test_side_effect_tools_require_approval.py` 列出所有此类工具 |