# AI Daily News Brief

一份面向中文读者的 AI 新闻杂志页，收录并整理 2026 年 7 月 17 日的重要人工智能动态。

## 本地浏览

直接用浏览器打开：

```text
ai-news-2026-07-17.html
```

## Docker 运行

```bash
docker compose up -d
```

默认访问地址：

- 页面：<http://localhost:8081>
- 健康检查：<http://localhost:8081/health>

如需更换端口：

```bash
APP_PORT=9000 docker compose up -d
```

停止服务：

```bash
docker compose down
```

## 项目结构

```text
.
├── ai-news-2026-07-17.html
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── README.md
```

新闻摘要均附有原始来源链接。用于决策或转载前，请再次核验来源页面。

