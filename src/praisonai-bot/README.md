# praisonai-bot

PraisonAI 的机器人、网关和通道 CLI。

```bash
pip install praisonai-bot[gateway,bot]
praisonai-bot gateway start --config gateway.yaml
praisonai-bot bot start --config bot.yaml
```

协议位于 `praisonaiagents`；本包包含平台适配器和 WebSocket 网关服务器。

本包要求 `praisonaiagents>=1.8.13`。启用 `allow_bots: true` 时，机器人会应用基于配对的循环保护。若 `bot_loop_protection.max_hops` 为正数，且已安装的核心支持该预算，还会限制每个会话中连续的机器人轮次。

### 将房间消息路由到指定代理

在网关房间上设置 `routing: auto`，让配置的辅助模型为未指定接收者的消息选择响应者。例如，以下代理 ID 已在 `gateway.yaml` 的 `agents:` 下声明：

```yaml
rooms:
  desk:
    agents: [researcher, critic, writer]
    routing: auto
```

在 Python 中，使用 `GatewayRoom(RoomConfig("desk", roster), agents, routing="auto")`。选择器会看到消息以及每个可用代理的 ID、角色和目标。它先使用配置的小模型，再使用配置的默认模型。若两者均未设置，则使用 SDK 的辅助模型（依次为 `PRAISONAI_AUXILIARY_MODEL`、`OPENAI_MODEL_NAME`、内置默认值）。

显式 `@mention`、`@all` 或配置的负责人会跳过选择器。默认模式（`mentions`）和选择失败时，对于未指定接收者且无负责人的消息，都会接纳名册。轮次结束后，网关会将选中的代理 ID 与转录一起保存到会话元数据中。重启后，使用默认磁盘存储的自动房间可以重放该已完成的轮次，无需再次调用选择器。每条助手回复保持通常的 `speaker: text` 格式。