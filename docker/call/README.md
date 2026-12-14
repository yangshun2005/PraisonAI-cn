# Praison AI Call Docker

1. 构建 Docker 镜像：
```
docker build -t praisonai-call .
```

2. 运行容器：
```
docker run -d -p 8090:8090 praisonai-call -e OPENAI_API_KEY=your_api_key_here
```

请将 your_api_key_here 替换为你的实际 OpenAI API 密钥。