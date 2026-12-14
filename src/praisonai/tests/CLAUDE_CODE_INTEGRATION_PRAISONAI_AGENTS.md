# Claude Code 与 PraisonAI Agents 集成

本文档介绍 Claude Code 与 PraisonAI Agents 的集成，使 AI 智能体能够智能判断何时使用 Claude Code 进行文件修改和编码任务。

## 概述

重构后的实现用 `praisonaiagents` 替代了直接使用 `litellm`，将 Claude Code 变为一个自定义工具，AI 智能体可根据用户请求决定是否使用。这样既提升了智能性和灵活性，又保持了向后兼容性。

## 核心特性

### 🤖 智能体驱动的决策
- AI 智能体智能判断何时使用 Claude Code，何时使用常规回复
- 无需手动检测逻辑——智能体理解上下文
- 根据请求类型自动选择工具

### 🔧 Claude Code 作为自定义工具
- Claude Code 实现为 PraisonAI Agents 的工具函数
- 执行 `claude --dangerously-skip-permissions -p "query"`
- 支持 `--continue` 标志以保持对话连续性
- Git 操作支持自动创建分支和生成 PR URL

### ⚙️ 灵活配置
- CLI 标志：`praisonai code --claudecode`
- UI 开关："Enable Claude Code (file modifications & coding)"
- 环境变量：`PRAISONAI_CLAUDECODE_ENABLED=true`

### 🔄 向后兼容
- 若 `praisonaiagents` 不可用，回退到 `litellm`
- 保留所有现有功能
- 对现有工作流无破坏性变更

## 架构

### 智能体指令

智能体接收以下指令以指导工具使用：

```
You are a helpful AI assistant. Use the available tools when needed to provide comprehensive responses.

If Claude Code tool is available and the user's request involves:
- File modifications, code changes, or implementation tasks
- Creating, editing, or debugging code
- Project setup or development tasks
- Git operations or version control

Then use the Claude Code tool to handle those requests.

For informational questions, explanations, or general conversations, respond normally without using Claude Code.
```

### 工具函数：`claude_code_tool`

```python
async def claude_code_tool(query: str) -> str:
    """
    Execute Claude Code CLI commands for file modifications and coding tasks.
    
    Args:
        query: The user's request that requires file modifications or coding assistance
        
    Returns:
        The output from Claude Code execution
    """
```

**特性：**
- 使用 `--dangerously-skip-permissions` 执行 Claude Code
- 支持 `--continue` 标志以保持对话连续性
- 自动创建和管理 git 分支
- 为 GitHub 仓库生成 PR URL
- 长时间操作 5 分钟超时
- 完善的错误处理

### 可用工具

启用 Claude Code 后，智能体可访问：

1. **Claude Code 工具**——用于文件修改和编码任务
2. **Tavily 网络搜索**——用于互联网研究（若已配置 API 密钥）

智能体根据用户请求决定使用哪个工具。

## 使用

### 命令行界面

```bash
# Enable Claude Code integration
praisonai code --claudecode

# Use regular mode (no Claude Code)
praisonai code
```

### 环境变量

```bash
# Force enable Claude Code (overrides UI setting)
export PRAISONAI_CLAUDECODE_ENABLED=true

# Set repository path (defaults to current directory)
export PRAISONAI_CODE_REPO_PATH=/path/to/your/repo
```

### UI 设置

在 PraisonAI Code UI 中，你可以：
- 切换 "Enable Claude Code (file modifications & coding)" 开关
- 设置保存到数据库以持久化
- CLI 标志优先于 UI 设置

## 示例

### 文件修改请求
**用户：** "Create a new Python function to calculate fibonacci numbers"

**智能体决策：** 使用 Claude Code 工具 → 创建/修改文件 → 返回实现细节

### 信息性请求
**用户：** "How does fibonacci algorithm work?"

**智能体决策：** 正常回复 → 提供解释，不修改文件

### 混合请求
**用户：** "Explain how sorting works and implement quicksort in Python"

**智能体决策：** 可能使用 Claude Code 工具进行实现 → 同时提供解释和代码文件

## Git 集成

当 Claude Code 进行更改且 git 可用时：

1. **自动创建分支：** 创建 `claude-code-YYYYMMDD_HHMMSS` 分支
2. **提交更改：** 以描述性消息提交所有修改
3. **远程推送：** 推送分支到远程仓库（若已配置）
4. **生成 PR URL：** 生成 GitHub PR 创建 URL

示例输出：
```
📋 **Pull Request Created:**
https://github.com/user/repo/compare/main...claude-code-20241210_143022?quick_pull=1
```

## 错误处理

### 优雅降级
- 若 `praisonaiagents` 不可用 → 回退到 `litellm`
- 若 Claude Code CLI 不可用 → 智能体在无该工具的情况下工作
- 若 git 不可用 → 进行代码更改但不执行 git 操作
- 网络问题 → 继续本地操作

### 错误消息
- 在流式响应中清晰报告错误
- 长时间操作超时处理
- 详细日志用于调试

## 实现细节

### 文件结构
```
src/praisonai/praisonai/
├── cli.py                 # Added --claudecode flag
└── ui/
    └── code.py           # Refactored to use praisonaiagents
```

### 关键函数

1. **`handle_with_praisonai_agents()`**——主智能体执行处理器
2. **`handle_with_litellm()`**——向后兼容回退
3. **`claude_code_tool()`**——Claude Code 工具实现
4. **设置管理**——UI 开关和持久化

### 依赖

**必需：**
- `praisonaiagents`——核心智能体框架
- `subprocess`——用于执行 Claude Code CLI
- `chainlit`——UI 框架

**可选：**
- `tavily`——网络搜索能力
- `git`——版本控制操作
- `claude` CLI——文件修改能力

## 测试

使用附带的测试脚本验证集成：

```bash
python test_claude_code_integration.py
```

测试验证：
- 导入功能
- PraisonAI Agents 可用性
- Claude Code CLI 可用性
- 环境变量配置
- 基本工具执行

## 迁移指南

### 从旧实现迁移

旧实现使用直接的 Claude Code 检测逻辑。新实现：

1. **用智能体智能替代检测逻辑**
2. **保持相同的 UI/CLI 接口**，便于迁移
3. **保留所有现有功能**，同时增加灵活性
4. **无需用户更改工作流**

### 升级

1. 确保已安装 `praisonaiagents`
2. 更新 PraisonAI 以包含重构后的代码
3. 像以前一样使用 `--claudecode` 标志或 UI 开关
4. 现有设置和工作流继续有效

## 最佳实践

### 何时启用 Claude Code
- 文件修改项目
- 代码开发工作流
- 仓库维护任务
- 实现和调试会话

### 何时禁用 Claude Code
- 只读分析
- 仅文档会话
- 学习和教育内容
- 通用问答对话

### 配置建议
- 开发会话使用 CLI 标志
- 混合工作流使用 UI 开关
- CI/CD 集成设置环境变量
- 多项目环境配置仓库路径

## 故障排查

### 常见问题

**智能体不使用 Claude Code 工具：**
- 确认 Claude Code 已启用（`--claudecode` 标志或 UI 开关）
- 检查请求是否涉及文件修改
- 确保已安装 `praisonaiagents`

**Claude Code 工具失败：**
- 确认 `claude` CLI 已安装并在 PATH 中
- 检查仓库权限
- 确认 git 仓库状态（若需要 git 操作）

**回退到 litellm：**
- 安装 `praisonaiagents`：`pip install praisonaiagents`
- 检查日志中的导入错误
- 验证 Python 环境兼容性

### 调试信息

启用详细日志：
```bash
export LOGLEVEL=DEBUG
praisonai code --claudecode
```

检查环境：
```python
import os
print("Claude Code enabled:", os.getenv("PRAISONAI_CLAUDECODE_ENABLED"))
print("Repo path:", os.getenv("PRAISONAI_CODE_REPO_PATH"))
```

## 未来增强

### 计划特性
- PraisonAI Agents 的实时流式输出
- 增强的 git 工作流集成
- 多仓库支持
- 高级工具协调
- 性能优化

### 扩展点
- 集成额外编码工具
- 自定义智能体指令
- 工作流模板
- 与其他开发工具集成

---

如需技术支持或有疑问，请参阅 PraisonAI 主文档或向仓库提交 Issue。