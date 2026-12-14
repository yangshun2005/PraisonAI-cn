# PraisonAI Docker 配置

本目录包含在容器化环境中运行 PraisonAI 服务的 Docker 配置。该配置解决了目录管理问题，并提供全面的多服务部署选项。

## 🐳 可用服务

### 核心服务
- **UI 服务**（`端口 8082`）- 基于 Chainlit 的 Web 界面
- **Chat 服务**（`端口 8083`）- 专用聊天界面
- **API 服务**（`端口 8080`）- REST API 端点
- **Agents 服务** - 独立的 PraisonAI Agents 运行时

### Docker 文件
- `Dockerfile` - 基础 API 服务
- `Dockerfile.ui` - 带 Web 界面的 UI 服务
- `Dockerfile.chat` - 专注聊天的服务
- `Dockerfile.dev` - 带工具的开发环境
- `Dockerfile.praisonaiagents` - 独立的 agents 框架
- `docker-compose.yml` - 多服务编排

## 🚀 快速开始

### 单服务
```bash
# 运行 UI 服务
docker run -p 8082:8082 -e OPENAI_API_KEY=your_key ghcr.io/mervinpraison/praisonai:ui

# 运行 Chat 服务
docker run -p 8083:8083 -e OPENAI_API_KEY=your_key ghcr.io/mervinpraison/praisonai:chat

# 运行 API 服务
docker run -p 8080:8080 -e OPENAI_API_KEY=your_key ghcr.io/mervinpraison/praisonai:api
```

### 使用 Docker Compose 的多服务
```bash
# 创建环境文件
cat > .env << EOF
OPENAI_API_KEY=your_openai_api_key_here
CHAINLIT_AUTH_SECRET=your_secret_here
EOF

# 启动所有服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down
```

## 📁 目录管理

### 解决的问题
最初的问题是 `chainlit.md`、`.chainlit` 目录和 `public` 文件夹等文件会弄乱根目录。

### 实施的解决方案
所有 PraisonAI 配置和运行时文件现在都存储在 `~/.praison/` 中：

```bash
~/.praison/
├── database.sqlite      # Chainlit 数据库
├── chainlit.md         # Chainlit 配置
├── .chainlit/          # Chainlit 运行时文件
└── config/             # PraisonAI 配置
```

### 环境变量
```bash
PRAISON_CONFIG_DIR=/root/.praison      # 主配置目录
CHAINLIT_CONFIG_DIR=/root/.praison     # Chainlit 配置位置
CHAINLIT_DB_DIR=/root/.praison         # 数据库位置
```

## 🔧 服务配置

### UI 服务（端口 8082）
```yaml
environment:
  - CHAINLIT_PORT=8082
  - CHAINLIT_HOST=0.0.0.0
  - OPENAI_API_KEY=${OPENAI_API_KEY}
  - CHAINLIT_AUTH_SECRET=${CHAINLIT_AUTH_SECRET}
```

### Chat 服务（端口 8083）
```yaml
environment:
  - CHAINLIT_PORT=8083
  - CHAINLIT_HOST=0.0.0.0
  - OPENAI_API_KEY=${OPENAI_API_KEY}
```

### API 服务（端口 8080）
```yaml
environment:
  - OPENAI_API_KEY=${OPENAI_API_KEY}
```

## 🎯 服务端点

| 服务 | 端口 | 端点 | 描述 |
|---------|------|----------|-------------|
| UI | 8082 | http://localhost:8082 | Web 界面 |
| Chat | 8083 | http://localhost:8083 | 聊天界面 |
| API | 8080 | http://localhost:8080 | REST API |
| API 健康检查 | 8080 | http://localhost:8080/health | 健康检查 |

## 🔍 健康检查

所有服务都包含健康检查：
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:PORT"]
  interval: 10s
  timeout: 5s
  retries: 3
```

## 📦 包版本

所有 Docker 镜像使用一致且最新的版本：
- PraisonAI：`>=2.2.95`
- PraisonAI Agents：`>=0.0.92`
- Python：`3.11-slim`

## 🔒 安全特性

- 尽可能以非 root 用户执行
- 最小基础镜像（python:3.11-slim）
- 不安装不必要的包
- 基于环境变量的配置
- 卷挂载以持久化数据

## 🛠 开发

### 开发环境
```bash
# 使用带额外工具的开发 Dockerfile
docker build -f Dockerfile.dev -t praisonai:dev .
docker run -it -v $(pwd):/app praisonai:dev bash
```

### 自定义配置
```bash
# 挂载自定义配置目录
docker run -v ~/.praison:/root/.praison praisonai:ui
```

## 📊 监控

### Docker Compose 监控
```bash
# 查看服务状态
docker-compose ps

# 查看资源使用情况
docker-compose top

# 查看特定服务的日志
docker-compose logs ui
docker-compose logs chat
docker-compose logs api
```

## 🚨 故障排查

### 常见问题

1. **端口冲突**
   ```bash
   # 检查端口占用
   netstat -tlnp | grep :8082
   
   # 使用不同端口
   docker run -p 9082:8082 praisonai:ui
   ```

2. **环境变量未加载**
   ```bash
   # 验证 .env 文件
   cat .env
   
   # 直接设置变量
   docker run -e OPENAI_API_KEY=your_key praisonai:ui
   ```

3. **权限问题**
   ```bash
   # 检查卷权限
   ls -la ~/.praison/
   
   # 修复权限
   sudo chown -R $(id -u):$(id -g) ~/.praison/
   ```

4. **服务无法启动**
   ```bash
   # 检查日志
   docker-compose logs service_name
   
   # 重启服务
   docker-compose restart service_name
   ```

## 🔄 更新

### 拉取最新镜像
```bash
# 拉取最新镜像
docker-compose pull

# 使用新镜像重启
docker-compose up -d
```

### 版本固定
要使用特定版本，请更新 Dockerfile：
```dockerfile
RUN pip install "praisonai==4.9.0" "praisonaiagents==1.9.0"
```

## 🌐 生产部署

### 推荐的生产配置
```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  ui:
    image: ghcr.io/mervinpraison/praisonai:ui
    restart: unless-stopped
    environment:
      - CHAINLIT_HOST=0.0.0.0
      - CHAINLIT_PORT=8082
    volumes:
      - praison_data:/root/.praison
    networks:
      - praison_network
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
```

### 负载均衡器配置
对于生产环境，考虑使用 nginx 或类似工具：
```nginx
upstream praisonai {
    server localhost:8082;
    server localhost:8083;
}

server {
    listen 80;
    location / {
        proxy_pass http://praisonai;
    }
}
```

此 Docker 配置提供了一种干净、有序且可扩展的方式来部署 PraisonAI 服务，同时解决了原始请求中提到的目录管理问题。