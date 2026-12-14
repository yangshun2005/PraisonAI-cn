# praisonai-train 边界清单（C10 — 已实现）

> **状态：** 已在 C10 中实现。PyPI 包 `praisonai-train`（0.0.1+）。包装层 shim 保留 `praisonai.train.*`、`praisonai.train_vision`、`praisonai.upload_vision` 和 `praisonai.cli.commands.train` 的导入。

## 五包栈

```
praisonaiagents → praisonai-code + praisonai-bot + praisonai-train → praisonai（包装层）
```

## 两种训练模式（均在 `praisonai-train` 中）

| 模式 | 入口 | 重型依赖？ |
|------|-------|-------------|
| LLM 微调 | `praisonai train llm` / `python -m praisonai_train.train.llm.trainer` | 是 — 懒加载；`pip install "praisonai-train[llm]"` 或 `praisonai_train/setup/setup_conda_env.sh` |
| Agent 训练 | `praisonai train agents`（LLM-as-judge / `--human`） | 否 — 仅需 `praisonaiagents` |

## 由 `praisonai-train` 拥有（`praisonai_train/`）

### 运行时

| 路径 | 说明 |
|------|-------|
| `praisonai_train/train/llm/trainer.py` | Unsloth LLM 微调器（`TrainModel`）；ML 依赖懒加载 |
| `praisonai_train/train/agents/*` | `AgentTrainer`、评分器、模型、Hook、存储 |
| `praisonai_train/train/_ollama.py` | Ollama 模型创建/推送辅助 |
| `praisonai_train/train_vision.py` | 视觉语言微调器（以脚本方式调用） |
| `praisonai_train/upload_vision.py` | 视觉模型的 HF/Ollama 上传 |
| `praisonai_train/setup/*` | Conda 训练环境安装器 + `config.yaml` 模板 |
| `praisonai_train/cli/commands/train.py` | Typer 组：`llm`、`agents`、`list`、`show`、`apply` |
| `praisonai_train/cli/output/console.py` | 回退输出控制器（同时安装时委托给 code 层） |
| `praisonai_train/_code_bridge.py` / `_wrapper_bridge.py` | 懒加载跨层访问（绝不作为 PyPI 依赖） |

### 控制台脚本

`praisonai-train = praisonai_train.__main__:main` — 独立 CLI 直接暴露 train Typer 组。

## 包装层 shim（向后兼容）

| Shim | 目标 |
|------|--------|
| `praisonai/train/__init__.py` | `alias_package("praisonai.train", "praisonai_train.train")` |
| `praisonai/cli/commands/train.py` | `sys.modules[__name__] = praisonai_train.cli.commands.train` |
| `praisonai/train_vision.py` | `sys.modules[__name__] = praisonai_train.train_vision` |
| `praisonai/upload_vision.py` | `sys.modules[__name__] = praisonai_train.upload_vision` |
| `praisonai/setup/setup_conda_env.py` | 重新导出 `praisonai_train.setup.setup_conda_env.main`（保留 `setup-conda-env` 入口点） |
| `praisonai/train.py` | 原有的仅脚本影子模块；通过包 shim 解析 |

## 保留在 `praisonaiagents` 中

| 路径 | 说明 |
|------|-------|
| `praisonaiagents.eval.grader` | `BaseLLMGrader`、`GradeResult`（供 train 评分器使用） |
| `praisonaiagents.storage.*` | `TrainingStorage` 使用的存储后端 |

## 保留在 `praisonai-code` 中

- `praisonai_code/cli/app.py` — `_TRAIN_RESIDENT_COMMANDS = {"train"}` 路由（加载 `praisonai_train.cli.commands.train`；当 `train_package_available()` 为 false 时隐藏）
- `praisonai_code/_train_bridge.py` — 懒加载 code→train 访问
- `praisonai_code/cli/legacy/praison_ai.py` — 旧版 `train` 分发（优先 `praisonai_train`，回退到包装层 shim）

## 保留在 `praisonai` 包装层中

- `praisonai/inc/config.py::generate_config` — 旧版训练配置生成器（与 `agents_generator` / `inbuilt_tools` 共享；候选在后续 C10.x 中迁移）
- `praisonai` pyproject 额外项 `train = ["praisonai-train[llm]"]`
- 包装层基础依赖：`praisonai-train>=0.0.1`

## 安装矩阵

| 安装方式 | `praisonai train` | `praisonai-train` 脚本 | 说明 |
|---------|-------------------|--------------------------|-------|
| `pip install praisonai` | ✅（通过路由） | ✅ | 完整栈 |
| 仅 `pip install praisonai-code` | 从 `--help` 中隐藏 | — | `train_package_available()` 为 false |
| 仅 `pip install praisonai-train` | — | ✅ | Agent 训练可用；`train llm` 旧版分发需要 praisonai-code |
| `pip install "praisonai[train]"` / `"praisonai-train[llm]"` | ✅ | ✅ | 拉取 ML 栈用于微调 |

## 发布顺序

`praisonaiagents` → `praisonai-code` → `praisonai-bot` → `praisonai-train` → `praisonai`（包装层固定 `praisonai-train>=X`）。参见 `src/praisonai/scripts/publish_all.py` 和 `.github/workflows/pypi-release.yml`。

## 门禁

- `src/praisonai/tests/unit/test_c10_train_backward_compat.py` — 模块/类标识、懒加载、路由
- `scripts/check_c10_train_imports.sh` — 导入方向门禁
- `src/praisonai-train/tests/unit/train/` — 单元测试（使用 `PYTHONPATH=../praisonai-agents` 独立运行）
- `.github/workflows/test-optimized.yml` 中的独立冒烟测试（venv：仅 agents + train）