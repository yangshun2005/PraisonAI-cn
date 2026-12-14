# C8 架构待办 — 反向导入消除

**C8** 规划文档：将 `praisonai-code` 中的惰性包装器导入从 225 降至约 40–60，且不新增 PyPI 包。参见 [`C7.1_BOUNDARIES.md`](C7.1_BOUNDARIES.md) 和 [`ARCHITECTURE.md`](../../../ARCHITECTURE.md) §2。

**状态：** **main 分支已完成**（已合并 PR #2590、#2592、#2605）— **0** 行直接反向导入（回归基线 50）。

---

## 阶段跟踪

| 阶段 | 范围 | 基线目标 | 状态 |
|-------|-------|-----------------|--------|
| C8.1 | `_WRAPPER_RESIDENT_COMMANDS`、导入门禁正则、测试 | 50 | 完成 |
| C8.2A–E | 命令回迁 + serve 桥接 | 0 | 完成 |
| C8.3 | cli/features/* 回迁 | 0 | 完成 |
| C8.4 | legacy/ 模块（inbuilt_tools、prompt_dispatch） | 0 | 完成（部分 — 见延期项） |
| C8.5 | 桥接规范化 + SDK 协议 | 0 | 完成 |

**不在范围内：** `praisonai-bot`、`praisonai-frameworks` 的 PyPI 拆分。

**延期（C8.4 后续史诗）：** 将约 6k 行的 `PraisonAI` 类物理迁移至 `praisonai/cli/legacy/praison_class.py`；精简 code 的 `main.py`（≤300 行）。

---

## 当前状态

| 项目 | 值 |
|------|-------|
| 直接包装器导入行数 | 0（受回归门禁保护；基线 50） |
| 桥接调用点（`import_wrapper_module`） | 约 45（设计如此 — 不计入门禁） |
| 允许列表文件 | 0（空 — 仅在评审后添加） |
| 包装器常驻命令 | `_WRAPPER_RESIDENT_COMMANDS` 中 33 个 |
| Agentic 热路径 | 独立 — 无模块级 `praisonai` 导入 |
| 跨层访问 | `praisonai_code._wrapper_bridge` + 混合再导出垫片 |

---

## 混合模块模式（C8 后）

| 模式 | 示例 | 解析方式 |
|---------|---------|------------|
| 仅 code | `mcp`、`doctor`、TUI 组件 | `praisonai.cli.features` 将 `__path__` 扩展至 code |
| 仅包装器 + code 桥接 | `tools`、`workflow`、`core`、`async_tui` | 包装器实现；code 侧 `_wrapper_reexport` 垫片 |
| 拆分混合 | `tui`（应用在包装器，组件在 code） | 包装器 `tui/__init__.py` 将 `__path__` 扩展至 code |

审计：`python scripts/audit_hybrid_modules.py` 或 `pytest test_c7_1_boundaries.py::test_c8_hybrid_module_imports`。

---

## 回迁模式（每个命令/功能）

1. 将实现从 `praisonai_code/...` 移至 `praisonai/...`（替换 C5 垫片）。
2. 删除 code 副本；将命令名加入 `_WRAPPER_RESIDENT_COMMANDS`。
3. 从允许列表中移除路径；在 `check_c7_imports.sh` 中降低基线。
4. 运行门禁：`check_c7_imports.sh`、`audit_hybrid_modules.py`、`test_c7_1_boundaries.py`、`test_c5_backward_compat.py`。

---

## 依赖规则（C8 期间必须保持）

```mermaid
flowchart TB
  Agents[praisonaiagents] --> Code[praisonai-code]
  Agents --> Wrapper[praisonai]
  Code -.->|"lazy bridge only"| Wrapper
```

- **`praisonai-code` 不得在 `pyproject.toml` 中声明 `praisonai`**
- **`praisonaiagents` 不得依赖 `praisonai` 或 `praisonai-code`**
- **包装器可依赖 code + agents**（单向链）

---

## 验证

```bash
bash scripts/check_c7_imports.sh
python scripts/audit_hybrid_modules.py
pytest src/praisonai/tests/unit/test_c7_1_boundaries.py
pytest src/praisonai/tests/unit/test_c5_backward_compat.py
```

---

## 不在范围内（产品缺口）

| Issue | 主题 |
|-------|-------|
| #1328 | 渠道插件包 vs 树内注册 |
| #1325 | Canvas 类 macOS shell vs Claw |
| #1872 | 运行时开放联邦 |