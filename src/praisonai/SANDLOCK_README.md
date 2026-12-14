# SandlockSandbox：内核级代码隔离

SandlockSandbox 为 Linux 系统上的代码执行提供最高安全级别，通过 **Landlock** 和 **seccomp-bpf** 实现内核级隔离。

## 🔒 安全特性

### 子进程沙箱的当前问题
- ❌ 可读取任意文件（`/etc/passwd`、SSH 密钥、`.aws` 凭据）
- ❌ 可建立网络连接（数据外泄）
- ❌ 可导入危险的 Python 模块（`os.system`、`subprocess`）
- ❌ 可访问 `/proc`、`/sys` 内核接口
- ❌ 仅进程级隔离

### SandlockSandbox 解决方案
- ✅ **Landlock**：内核强制的文件系统允许列表
- ✅ **seccomp-bpf**：内核级系统调用过滤
- ✅ **网络隔离**：阻止未授权连接
- ✅ **资源限制**：内存、CPU、进程、文件描述符限制
- ✅ **约 5ms 开销**：比 Docker 容器更快
- ✅ **无需 root**：用户空间安全

## 🚀 安装

```bash
# Install with sandbox support
pip install "praisonai[sandbox]"

# Or install sandlock directly
pip install sandlock
```

## 📖 用法

### 基本用法

```python
import asyncio
from praisonai.sandbox import SandlockSandbox
from praisonaiagents.sandbox import ResourceLimits

async def main():
    # Create sandbox with strict security
    sandbox = SandlockSandbox()
    await sandbox.start()
    
    # Execute code with kernel-level isolation
    result = await sandbox.execute(
        "print('Hello from secure sandbox!')",
        limits=ResourceLimits.minimal()  # Strict limits for untrusted code
    )
    
    print(f"Output: {result.stdout}")
    print(f"Secure: {result.metadata['landlock_enabled']}")
    
    await sandbox.stop()

asyncio.run(main())
```

### 高级配置

```python
from praisonaiagents.sandbox import SandboxConfig
from praisonai.sandbox import SandlockSandbox

# Create native sandbox with specific allowed paths
config = SandboxConfig.native(
    writable_paths=["./workspace", "./output"],
    network=False,  # Block all network access
)

sandbox = SandlockSandbox(config)
```

### 资源限制

```python
from praisonaiagents.sandbox import ResourceLimits

# Minimal limits for untrusted code
limits = ResourceLimits.minimal()  # 128MB, 5 processes, 30s timeout

# Standard limits
limits = ResourceLimits.standard()  # 512MB, 10 processes, 60s timeout

# Custom limits
limits = ResourceLimits(
    memory_mb=256,
    max_processes=3,
    timeout_seconds=15,
    network_enabled=False,
)
```

## 🛡️ 安全保障

### 文件系统隔离（Landlock）
```python
# ✅ Allowed: Read Python libraries
# ✅ Allowed: Write to workspace directory  
# ❌ Blocked: Read /etc/passwd, ~/.ssh, ~/.aws
# ❌ Blocked: Write to system directories

await sandbox.execute("""
# This will be blocked at kernel level
with open('/etc/passwd', 'r') as f:
    print(f.read())
""")
```

### 网络隔离
```python
# ❌ Blocked: All network connections when network=False
await sandbox.execute("""
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('evil.com', 80))  # Blocked by kernel
""")
```

### 系统调用过滤（seccomp-bpf）
```python
# ❌ Blocked: Dangerous system calls
await sandbox.execute("""
import subprocess
subprocess.run(['rm', '-rf', '/'])  # Blocked by seccomp
""")
```

## 🔄 与现有代码集成

SandlockSandbox 实现与其他沙箱类型相同的 `SandboxProtocol`，可直接替换：

```python
from praisonai.sandbox import SubprocessSandbox, SandlockSandbox

# Easy migration - same API
# old_sandbox = SubprocessSandbox()
new_sandbox = SandlockSandbox()  # Much more secure!

# All methods work the same
result = await new_sandbox.execute("print('hello')")
result = await new_sandbox.run_command(["python", "--version"])
await new_sandbox.write_file("test.txt", "content")
content = await new_sandbox.read_file("test.txt")
```

## 🎯 使用场景

### 1. Agent 代码执行
```python
from praisonaiagents import Agent
from praisonai.sandbox import SandlockSandbox

# Secure agent that can execute user/LLM-generated code
agent = Agent(
    name="code_agent",
    instructions="Execute code securely",
    execution=ExecutionConfig(
        code_execution=True,
        sandbox=SandlockSandbox(),  # Kernel-level isolation
    )
)
```

### 2. 不可信代码评估
```python
async def evaluate_untrusted_code(user_code: str):
    sandbox = SandlockSandbox()
    await sandbox.start()
    
    # User code cannot escape sandbox
    result = await sandbox.execute(
        user_code,
        limits=ResourceLimits.minimal(),  # Strict limits
    )
    
    return result.success, result.output
```

### 3. 多租户代码运行器
```python
async def run_tenant_code(tenant_id: str, code: str):
    # Each tenant gets isolated workspace
    config = SandboxConfig.native(
        writable_paths=[f"./tenants/{tenant_id}"],
        network=False,
    )
    
    sandbox = SandlockSandbox(config)
    return await sandbox.execute(code)
```

## ⚡ 性能

| 特性 | SubprocessSandbox | SandlockSandbox | Docker |
|---------|------------------|-----------------|--------|
| 启动 | ~1ms | ~5ms | ~100ms |
| 安全 | ⚠️ 仅进程级 | ✅ 内核级 | ✅ 内核级 |
| 需要 root | ❌ 否 | ❌ 否 | ✅ 是（通常） |
| 依赖 | 无 | sandlock | Docker 守护进程 |

## 🐛 故障排查

### ImportError: No module named 'sandlock'
```bash
pip install "praisonai[sandbox]"
# or
pip install sandlock
```

### 不支持 Landlock
```python
from praisonai.sandbox import SandlockSandbox

sandbox = SandlockSandbox()
if not sandbox.is_available:
    print("Landlock not supported - using fallback")
    # Automatically falls back to SubprocessSandbox
```

### 权限拒绝错误
```python
# Make sure writable paths exist and are accessible
config = SandboxConfig.native(
    writable_paths=["/absolute/path/to/workspace"],  # Must be absolute
    network=False,
)
```

## 🏗️ 架构

SandlockSandbox 遵循 PraisonAI 的协议驱动设计：

- **核心 SDK**（`praisonaiagents`）：仅包含 `SandboxProtocol`
- **封装层**（`praisonai`）：包含 `SandlockSandbox` 实现
- **可选依赖**：`sandlock` 懒加载，不会拖慢导入

这保持了轻量协议与重型实现之间的清晰分离。

## 🤝 贡献

SandlockSandbox 实现位于：
- 实现：`src/praisonai/praisonai/sandbox/sandlock.py`
- 测试：`src/praisonai/tests/unit/sandbox/test_sandlock_sandbox.py`  
- 协议：`src/praisonai-agents/praisonaiagents/sandbox/protocols.py`

贡献时：
1. 遵循现有的 `SandboxProtocol` 接口
2. 为安全特性添加全面的测试
3. 确保 sandlock 不可用时优雅降级
4. 用新能力更新文档