# PraisonAI 测试指南

本指南说明 PraisonAI 的完整测试结构，包括 Mock 测试和真实测试。

## 📂 测试结构

```
tests/
├── unit/                     # 单元测试（快速、隔离）
├── integration/              # Mock 集成测试（免费）
│   ├── autogen/             # AutoGen Mock 测试
│   ├── crewai/              # CrewAI Mock 测试
│   └── README.md            # Mock 测试文档
├── e2e/                     # 真实端到端测试（昂贵！）
│   ├── autogen/             # AutoGen 真实测试
│   ├── crewai/              # CrewAI 真实测试
│   └── README.md            # 真实测试文档
├── test_runner.py           # 通用测试运行器
└── TESTING_GUIDE.md         # 本文件
```

## 🎭 Mock 测试与真实测试

| 测试类型 | 位置 | API 调用 | 成本 | 速度 | 使用场景 |
|-----------|----------|-----------|------|-------|-------------|
| **Mock 测试** | `tests/integration/` | ❌ 已 Mock | 🆓 免费 | ⚡ 快速 | 开发、CI/CD |
| **真实测试** | `tests/e2e/` | ✅ 实际调用 | 💰 付费 | 🐌 缓慢 | 发布前、调试 |

## 🚀 运行测试

### 使用测试运行器（推荐）

**Mock 测试（免费）：**
```bash
# 所有 Mock 集成测试
python tests/test_runner.py --pattern frameworks

# 仅 AutoGen Mock 测试
python tests/test_runner.py --pattern autogen

# 仅 CrewAI Mock 测试  
python tests/test_runner.py --pattern crewai
```

**真实测试（昂贵！）：**
```bash
# 所有真实测试（会提示确认）
python tests/test_runner.py --pattern real

# 仅 AutoGen 真实测试
python tests/test_runner.py --pattern real-autogen

# 仅 CrewAI 真实测试
python tests/test_runner.py --pattern real-crewai
```

**完整执行测试（非常昂贵！）：**
```bash
# AutoGen 实际执行 praisonai.run()
python tests/test_runner.py --pattern full-autogen

# CrewAI 实际执行 praisonai.run()  
python tests/test_runner.py --pattern full-crewai

# 两个框架完整执行
python tests/test_runner.py --pattern full-frameworks
```

### 直接使用 pytest

**Mock 测试：**
```bash
# 所有集成测试
python -m pytest tests/integration/ -v

# 指定框架
python -m pytest tests/integration/autogen/ -v
python -m pytest tests/integration/crewai/ -v
```

**真实测试（仅设置）：**
```bash
# 所有真实测试（需要 API 密钥）
python -m pytest tests/e2e/ -v -m real

# 指定框架真实测试
python -m pytest tests/e2e/autogen/ -v -m real
python -m pytest tests/e2e/crewai/ -v -m real
```

**完整执行测试：**
```bash
# 启用完整执行并实时输出
export PRAISONAI_RUN_FULL_TESTS=true
python -m pytest tests/e2e/autogen/ -v -m real -s
python -m pytest tests/e2e/crewai/ -v -m real -s
```

## 🔐 API 密钥设置

真实测试需要 API 密钥。至少设置一个：

```bash
# 主要（大多数测试需要）
export OPENAI_API_KEY="sk-..."

# 可选替代
export ANTHROPIC_API_KEY="sk-ant-..."
export GOOGLE_API_KEY="..."

# 启用完整执行测试（💰 昂贵！）
export PRAISONAI_RUN_FULL_TESTS=true
```

## 🚨 安全特性

### Mock 测试安全
- ✅ 不发起 API 调用
- ✅ 始终免费运行
- ✅ 快速可靠
- ✅ 适合 CI/CD

### 真实测试安全
- ⚠️ 执行前**成本警告**
- ⚠️ 需要**用户确认**
- ⚠️ 无 API 密钥时**自动跳过**
- ⚠️ **最小化测试设计**以降低成本

### 完整执行测试安全
- 🚨 执行前**双重成本警告**
- 🚨 需要输入 **"EXECUTE" 确认**
- 🚨 **环境变量**保护
- 🚨 **实时输出**查看实际执行
- 🚨 **最小化 YAML 配置**以降低成本

## 📋 测试分类

### 单元测试（`tests/unit/`）
- 核心 Agent 功能
- 任务管理
- LLM 集成
- 配置处理

### Mock 集成测试（`tests/integration/`）
- 框架集成逻辑
- Agent/Crew 创建工作流
- 配置校验
- 错误处理

### 真实端到端测试（`tests/e2e/`）
- **设置测试**：实际 API 设置校验
- **完整执行测试**：使用 praisonai.run() 的完整工作流
- 环境验证
- 真实框架集成

## 🎯 各测试类型的使用场景

### 使用 Mock 测试的场景：
- ✅ 开发新功能
- ✅ 测试集成逻辑
- ✅ 运行 CI/CD 流水线
- ✅ 调试配置问题
- ✅ 日常开发工作

### 使用真实测试（仅设置）的场景：
- ⚠️ 验证 API 连通性
- ⚠️ 测试配置解析
- ⚠️ 校验框架导入
- ⚠️ 快速集成检查

### 使用完整执行测试的场景：
- 🚨 准备重大发布
- 🚨 测试完整工作流
- 🚨 调试实际 Agent 行为
- 🚨 验证生产就绪状态
- 🚨 人工质量保证

## 📊 测试命令速查

| 用途 | 命令 | 成本 | 速度 | 输出 |
|---------|---------|------|-------|--------|
| **开发测试** | `python tests/test_runner.py --pattern fast` | 免费 | 快速 | 基础 |
| **框架集成** | `python tests/test_runner.py --pattern frameworks` | 免费 | 中等 | Mock |
| **真实设置校验** | `python tests/test_runner.py --pattern real-autogen` | 低 | 中等 | 仅设置 |
| **完整执行** | `python tests/test_runner.py --pattern full-autogen` | 高 | 缓慢 | 完整日志 |
| **生产验证** | `python tests/test_runner.py --pattern full-frameworks` | 高 | 缓慢 | 完整日志 |