# PraisonAI Bot Docker 部署

使用 Docker 部署 Slack、Discord 或 Telegram 机器人。

## 快速开始

```bash
# 1. 复制环境变量模板
cp .env.template .env

# 2. 编辑 .env，填入你的令牌
nano .env

# 3. 运行指定机器人
docker compose up slack-bot -d

# 或运行所有机器人
docker compose up -d
```

## 环境变量

| 变量 | 是否必需 | 说明 |
|----------|----------|-------------|
| `OPENAI_API_KEY` | 是 | LLM API 密钥 |
| `SLACK_BOT_TOKEN` | Slack 需要 | Bot 令牌（xoxb-...） |
| `SLACK_APP_TOKEN` | Slack 需要 | App 令牌（xapp-...） |
| `DISCORD_BOT_TOKEN` | Discord 需要 | Bot 令牌 |
| `TELEGRAM_BOT_TOKEN` | Telegram 需要 | Bot 令牌 |

## Slack 配置

1. 在 https://api.slack.com/apps 创建应用
2. 启用 **Socket Mode** → 生成带 `connections:write` 权限的 App-Level Token
3. 添加 **OAuth Scopes**：`chat:write`、`app_mentions:read`、`im:history`
4. 启用 **Event Subscriptions** → 订阅 `app_mention`、`message.im`
5. **安装到工作区**
6. 将 Bot Token 和 App Token 复制到 `.env`

## 命令

```bash
# 启动 Slack 机器人
docker compose up slack-bot -d

# 查看日志
docker compose logs -f slack-bot

# 停止机器人
docker compose down slack-bot

# 更新后重新构建
docker compose build --no-cache slack-bot
```

## 自定义 Agent 配置

挂载你的 agent 配置：

```yaml
services:
  slack-bot:
    volumes:
      - ./agent.yaml:/app/agent.yaml
    command: ["praisonai", "bot", "slack", "--agent", "/app/agent.yaml"]
```