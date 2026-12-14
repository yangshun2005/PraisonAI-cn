# praisonai-gateway Helm chart

面向 PraisonAI **gateway**（WebSocket + REST）服务的最小化、面向生产的 Helm chart。复用官方 GHCR 镜像，无需新建构建流水线。

## 快速开始

```bash
# 1. Create the auth secret (recommended over inline tokens)
kubectl create secret generic praisonai-gateway-auth \
  --from-literal=GATEWAY_AUTH_TOKEN="$(openssl rand -hex 16)"

# 2. Install from a local checkout
helm install praisonai ./src/praisonai-bot/infra/helm/praisonai-gateway \
  --set auth.existingSecret=praisonai-gateway-auth \
  --set image.tag=latest
```

端口转发测试：

```bash
kubectl port-forward svc/praisonai-praisonai-gateway 8765:8765
curl http://127.0.0.1:8765/health
```

## 配置

| Key | Default | Description |
|-----|---------|-------------|
| `replicaCount` | `1` | Gateway 副本数。扩容前请先看下方 WebSocket 说明。 |
| `image.repository` | `ghcr.io/mervinpraison/praisonai` | 官方 GHCR 镜像。 |
| `image.tag` | `""`（Chart 的 `appVersion`） | 生产环境请固定到已发布的标签。 |
| `command` | `["praisonai","gateway","start","--host","0.0.0.0"]` | 容器入口命令。 |
| `auth.enabled` | `true` | 向 Pod 注入 `GATEWAY_AUTH_TOKEN`。 |
| `auth.existingSecret` | `""` | 引用预先创建的 Secret（推荐 / 适合 GitOps）。 |
| `auth.token` | `""` | 内联 token；chart 会创建 Secret。避免写入 Git。 |
| `service.port` | `8765` | Gateway 监听端口（`GATEWAY_PORT`）。 |
| `ingress.enabled` | `false` | 通过带 WebSocket 注解的 Ingress 暴露。 |
| `probes.path` | `/health` | 存活/就绪探针路径。 |
| `autoscaling.enabled` | `false` | 可选的基于 CPU 的 HPA。 |

完整列表见 [`values.yaml`](./values.yaml)，包括 `env`（例如通过 `secretKeyRef` 设置 `OPENAI_API_KEY`）、ingress 主机/TLS、资源和调度。

## 安全

当 `auth.enabled=true`（默认值）时，chart **拒绝渲染**，除非提供了 token 来源（`auth.existingSecret` 或 `auth.token`）——否则 Pod 会引用一个永远不会被创建的 Secret。如果 gateway 还通过 `ingress.enabled=true` 暴露，失败信息会明确指出安全风险，避免意外暴露未认证的 gateway。

如需无 token 运行（例如在可信网络后做本地测试），设置 `auth.enabled=false`。

## WebSocket ingress

gateway 按连接保持状态。默认 NGINX 注解设置了较长的读/发超时。多副本时请启用**粘性会话**（或共享会话后端）——否则重连的客户端可能落到不同 Pod：

```yaml
ingress:
  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    nginx.ingress.kubernetes.io/affinity: "cookie"
```

## 范围

本 chart 有意只覆盖 **gateway**。其他服务（serve、claw、bots）使用各自的 GHCR 镜像运行，如有需要可参照本 chart 编写模板。