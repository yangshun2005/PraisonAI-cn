# 安全策略

PraisonAI 重视安全。我们感谢研究者和用户负责任地披露问题。

本页说明如何报告漏洞，以及我们认定哪些问题属于漏洞。
[威胁模型](https://docs.praison.ai/docs/features/threat-model)详细说明了信任边界。

## 支持的包

| 包 | 仓库 | 源码路径 |
|---------|----------|-------------|
| `praisonaiagents` | [PyPI](https://pypi.org/project/praisonaiagents/) | `src/praisonai-agents/` |
| `praisonai` | [PyPI](https://pypi.org/project/praisonai/) | `src/praisonai/` |
| `praisonai-code` | [PyPI](https://pypi.org/project/praisonai-code/) | `src/praisonai-code/` |
| `praisonai-bot` | [PyPI](https://pypi.org/project/praisonai-bot/) | `src/praisonai-bot/` |
| `praisonai-train` | [PyPI](https://pypi.org/project/praisonai-train/) | `src/praisonai-train/` |
| `praisonai-browser` | [PyPI](https://pypi.org/project/praisonai-browser/) | `src/praisonai-browser/` |
| `praisonai-mcp` | [PyPI](https://pypi.org/project/praisonai-mcp/) | `src/praisonai-mcp/` |
| `praisonai-sandbox` | [PyPI](https://pypi.org/project/praisonai-sandbox/) | `src/praisonai-sandbox/` |
| `praisonai-deploy` | [PyPI](https://pypi.org/project/praisonai-deploy/) | `src/praisonai-deploy/` |
| `praisonai` | [npm](https://www.npmjs.com/package/praisonai) | `src/praisonai-ts/` |
| PraisonAI Desktop | [GitHub releases](https://github.com/MervinPraison/PraisonAI/releases/latest) | `src/praisonai-desktop/` |

安全修复会随受影响包的新版本发布。仅支持最新版本：报告前请先在最新版本上复现，并升级以获取修复。

请针对漏洞所在的**具体包**报告问题。仅平台层的问题不一定影响核心 SDK，反之亦然。

### 在各自仓库中维护的包

这些包独立于 SDK 进行版本管理和发布。请在其各自的仓库中报告漏洞，而不是在这里：

- `praisonai-platform`：
  [MervinPraison/praisonai-platform](https://github.com/MervinPraison/praisonai-platform)
  （[报告](https://github.com/MervinPraison/praisonai-platform/security/advisories/new)）
- PraisonAI UI（`aiui`）：
  [MervinPraison/PraisonAIUI](https://github.com/MervinPraison/PraisonAIUI)
  （[报告](https://github.com/MervinPraison/PraisonAIUI/security/advisories/new)）

## 信任边界

**可信：** 运行 PraisonAI 的操作者、其用户级配置和环境变量，以及操作者选择安装或注册的代码（包、插件、工具、Hook）。

**不可信：** 模型输出、工具结果、抓取的网页内容、操作者未编写的仓库中的项目文件（例如克隆的仓库），以及连接到 PraisonAI 服务器的网络对端。

漏洞是指不可信输入在未经操作者同意的情况下越过信任边界进入可信侧：例如执行代码、读写操作者允许范围之外的文件、访问密钥，或未经授权通过服务器执行操作。

## 非安全边界

以下机制用于减少意外。它们无法隔离恶意代码，绕过它们不构成漏洞：

- **内置 Python 代码执行**（`ExecutionConfig(code_mode="safe" | "unsafe" | "isolated")`）。
  三种模式均以同一操作系统用户在主机上运行代码，或在 Agent 进程中，或在本地子进程中。受限 builtins、导入过滤器和资源限制是防护栏，不是隔离。
  `PythonTools` 以及作业工作流（`praisonai-code`）中的内联 Python 步骤同理：它们以操作者身份在主机上运行。
- **TypeScript 的 `codeMode` 工具**，它在 Node.js `vm` 上下文中运行代码。
- **基于字符串的 shell 命令过滤器**（对命令行进行允许或拒绝模式匹配）。包括 `praisonai-code` 和 TypeScript SDK 中的 CLI `SandboxExecutor`：其所有模式（`basic`、`strict`、`network-isolated`）都只检查命令文本，然后在主机上执行。模式名称描述的是过滤哪些命令，而非隔离。

要运行不可信或模型编写的代码，请使用 [`praisonai-sandbox`](src/praisonai-sandbox/) 中的隔离后端：Docker、Sandlock（Linux）、E2B、Modal、Daytona 或 Novita。其 `subprocess` 后端和 `local` 计算提供方（`LocalCompute`）在主机上运行，同样不是隔离。

绕过上述防护栏属于加固缺陷。请为其提交普通的公开 Issue。

## 网络服务器

Agent 可通过 HTTP、MCP、A2A 和 AG-UI 提供服务。各入口的绑定地址不同，部分默认绑定所有接口。我们建议：

- 除非服务器必须从其他机器访问，否则绑定到 `127.0.0.1`。
- 在任何对外暴露的服务前加上认证：令牌，或进行认证的反向代理。
- 通过 HTTP 的 `Agent.launch()` 默认绑定到 `127.0.0.1`。绑定其他地址时要求 bearer 令牌：设置 `PRAISONAI_LAUNCH_AUTH_TOKEN`，否则会在启动时生成并打印一个。

## 范围内

- 认证、授权和多租户隔离（例如工作区边界）
- 不可信输入（见[信任边界](#trust-boundaries)）在未经操作者同意的情况下导致代码执行、文件访问或密钥泄露
- 从隔离的 `praisonai-sandbox` 后端逃逸
- 已发布代码中的 SSRF、注入和不安全反序列化
- MCP、网关以及 bot/webhook 集成
- 密钥处理、JWT/会话配置和默认凭据
- 已发布包构建产物中的供应链问题

## 范围外

- 绕过[非安全边界](#not-a-security-boundary)中所列防护栏的方式（请提交公开 Issue）
- 不在 [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) 中维护的 Fork 或部署中的问题
- 需要物理访问或操作者机器完全被攻陷的漏洞
- 针对已不再发布的版本或没有受支持升级路径的版本的报告
- 在已记录、受支持的配置中没有实际影响的理论性问题
- 已有明确记录的退出选项所涵盖的行为（例如仅开发用的环境变量）

## 如何报告

**首选：** 提交**私密**安全公告：

[https://github.com/MervinPraison/PraisonAI/security/advisories/new](https://github.com/MervinPraison/PraisonAI/security/advisories/new)

请包含：

1. 受影响的包和版本
2. 清晰的复现步骤
3. 影响评估（机密性、完整性、可用性）
4. 建议的修复方案（可选）

请在公开披露前，给予合理的分类和修复版本发布时间。

### 报告的要求

- **针对最新版本默认配置的可运行概念验证**。如果需要在非默认设置下运行，请说明是哪项设置，以及用户为何会设置它。
- **每个根因一份报告。** 多个入口点触发同一缺陷应合并为一份报告。
- **绕过先前修复的方式**应作为原公告的评论，而非新报告。
- 仅复述扫描器或 AI 工具输出、没有经过测试的概念验证的报告将被关闭。

## 预期流程

响应目标：

| 步骤 | 目标 |
|------|--------|
| 确认收到报告 | 2 个工作日 |
| 决定（接受、重复、范围外或需要更多信息） | 14 天 |
| 为确认的高危或严重问题发布修复 | 30 天 |

1. **分类**：我们验证报告并给出处置结论（`real`、`duplicate`、`wontfix` 等）
2. **严重性**：由维护者使用 CVSS 3.1 针对默认配置评分
3. **修复**：在 `main` 上提交最小化、向后兼容的补丁（如适用）
4. **发布**：修复版本在公告发布**之前**发布到 PyPI/npm
5. **公告**：GitHub 安全公告，注明报告者并附 CVE（如适用）

## 资源

- **威胁模型：** https://docs.praison.ai/docs/features/threat-model
- **仓库：** https://github.com/MervinPraison/PraisonAI
- **文档：** https://docs.praison.ai
- **网站：** https://praison.ai
- **安全公告：** https://github.com/MervinPraison/PraisonAI/security/advisories

## 维护者工作流

处理审计的贡献者和 Agent 应遵循：

`src/praisonai-agents/.agent/workflows/security-audit.md`