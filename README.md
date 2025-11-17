```
# 🤖 AI 助手工具

一个基于 Docker 的智能助手系统，集成了大语言模型(LLM)、向量数据库和知识检索功能，为用户提供智能
问答和任务引导服务。

## ✨ 功能特性

- 🧠 智能问答：基于 RAG (检索增强生成) 的知识问答系统
- 📋 任务引导：结构化的操作步骤指导，支持图片展示
- 🔍 意图识别：自动识别用户意图，智能路由到相应功能
- 💬 对话界面：现代化的 Web 聊天界面
- 🐳 容器化部署：完全基于 Docker 的一键部署
- 🔄 实时响应：支持流式对话和实时状态更新


### 核心组件

- 前端：React + Nginx（生产构建，静态资源）
- 后端：Flask API，处理意图识别、任务路由和数据管理
- Ollama：本地 LLM 服务（如 Qwen2.5），用于生成与向量化
- PostgreSQL：存储任务数据、步骤信息和用户界面元素
- Weaviate：向量数据库，支持语义搜索和 RAG 功能

## 🚀 快速开始

### 前置条件

- Windows 安装并启动 Docker Desktop
- 至少 8GB 内存（推荐 16GB）
- 10GB 可用磁盘空间（首次拉取镜像与模型较慢）

### 一键启动（Windows，一行命令）

在项目根目录执行这一行命令，完成构建、启动、拉模型与导入数据：

```bash
docker-compose up -d --build && timeout /t 30 /nobreak >nul && docker exec -i ollama_host ollama pull qwen2.5:3b-instruct && docker exec -i ollama_host ollama pull bge-m3 && docker exec -i ai_assistant_backend python ingest_data_simple.py
```

说明：
- 构建并启动所有服务（前端、后端、Ollama、Postgres、Weaviate）
- 等待约 30 秒，确保服务就绪（首次启动可能更长）
- 拉取对话与向量模型（`qwen2.5:3b-instruct` 与 `bge-m3`）
- 在后端容器内导入初始数据（避免宿主环境差异）

成功后访问：
- 前端界面: `http://localhost:3300`
- 后端 API: `http://localhost:18000`
- Weaviate 控制台: `http://localhost:8080`

### 常用部署命令（Windows）

- 构建镜像：
```bash
docker-compose build
```

- 启动服务：
```bash
docker-compose up -d
```

- 查看状态：
```bash
docker-compose ps
```

- 停止并清理容器与网络：
```bash
docker-compose down
```

## 🌐 异地部署（对接总系统数据库与 Ollama）

> 目标：在异地仅部署本项目的前端与后端，直接对接“已存在”的总系统 PostgreSQL 与 Ollama（以及可选的 Weaviate）。

### 部署概览（建议使用 Docker Compose）
- 仅启动本项目的 `backend` 与 `frontend` 两个服务。
- 将后端环境变量指向总系统的数据库与 Ollama 地址。
- 前端通过 Nginx `/api` 反向代理到后端，无需前端代码改动。

### 1. 准备与清理
- 不需要启动本地 Postgres/Ollama/Weaviate。
- 如本机曾启动过这些依赖，先停掉并删除：
```bash
docker-compose stop weaviate ollama_service postgres
docker-compose rm -f weaviate ollama_service postgres
```

### 2. 配置环境变量（.env 或 .env.docker）
- 必填：
```
DATABASE_URL=postgresql://<user>:<pass>@<总系统DB主机或域名>:<端口>/<数据库名>
OLLAMA_API_URL=http://<总系统Ollama主机或域名>:11434
PUBLIC_BACKEND_URL=http://<本项目后端对外可访问的地址>:<端口>
```
- 可选（如总系统提供 Weaviate，开启 RAG）：
```
WEAVIATE_URL=http://<总系统Weaviate主机或域名>:8080
WEAVIATE_RAG_CLASS=AssistantKnowledge
WEAVIATE_AUTO_VECTORIZE=true
```
- 前端（构建时注入）：
```
REACT_APP_BACKEND_URL=/api
```
说明：
- 后端会用 `PUBLIC_BACKEND_URL` 生成图片的绝对地址，供前端直接展示。
- `vector_repo.py` 支持 `WEAVIATE_URL` 或 `WEAVIATE_HOST`，任选其一；未配置时默认尝试 `http://weaviate:8080` 并自动回退到 `localhost`。
- 若无法直接解析总系统服务名，可改为宿主机端口：
```
extra_hosts:
  - "host.docker.internal:host-gateway"
```
并将 URL 写为 `http://host.docker.internal:<端口>`。

### 3. 网络与启动
- 确保 `docker-compose.yml` 中 `frontend` 与 `backend` 均加入外部网络（示例：`dhcf-poc-fixed_core-net`）：
```
networks:
  dhcf-poc-fixed_core-net:
    external: true
```
- 构建并重启前后端：
```bash
docker-compose build frontend backend
docker-compose up -d --force-recreate frontend backend
```

### 4. 图片与数据目录
- 后端统一从 `data/images` 提供图片：
```yaml
services.backend.volumes: ./data/images:/app/data/images
```
- 请确保仓库根目录的 `data/images` 目录存在且已包含所需图片；目录为空会导致被空挂载覆盖，从而前端图片 404。

### 5. 连通性验证（容器内建议）
```bash
# 查看关键配置
docker exec -it ai_assistant_backend python -c "import os; print(os.getenv('DATABASE_URL'), os.getenv('OLLAMA_API_URL'), os.getenv('WEAVIATE_URL'), os.getenv('PUBLIC_BACKEND_URL'))"

# Ollama 测试
docker exec -it ai_assistant_backend python -c "import requests,os; print(requests.get(os.environ['OLLAMA_API_URL']+'/api/tags',timeout=5).status_code)"

# Weaviate（如使用）就绪检查
docker exec -it ai_assistant_backend python -c "import requests,os; url=os.getenv('WEAVIATE_URL','http://weaviate:8080'); print(requests.get(url+'/v1/.well-known/ready',timeout=5).status_code)"

# 图片路由检查（宿主机访问）
curl -I http://localhost:18000/images/btn_add_2d_graph.png
```

### 6. RAG 数据导入（如接入总系统 Weaviate）
```bash
docker exec -it ai_assistant_backend python -c "from db.vector_repo import initialize_weaviate; initialize_weaviate()"
docker exec -it ai_assistant_backend python -c "from ingest_data import DataIngester; DataIngester().ingest_rag_data()"
# 统计验证
docker exec -it ai_assistant_backend python -c "from db.vector_repo import get_knowledge_count; print(get_knowledge_count())"
```

### 7. 故障排除（异地对接常见）
- 无法解析总系统容器名：改用宿主机端口并配置 `extra_hosts`。
- 前端图片 404：检查 `data/images` 是否为空挂载；确认 `PUBLIC_BACKEND_URL` 为前端可达的后端地址。
- 生成接口 404：总系统 Ollama 未拉取模型；使用 `ollama pull` 拉取或用更小型号。
- 生成接口 500：资源不足；设置 `LLM_MODEL_NAME` 为更小模型并重启。

## 📖 使用指南

- 在前端界面进行提问或任务指导：
  - 示例提问：“如何进行 FFT 分析？”
  - 示例任务：“请给我从采集到 FFT 分析的全流程”
- 前端通过 Nginx 提供静态资源，所有对后端的请求统一走 `/api` 代理（已在 `frontend/nginx.conf` 配置），避免跨域与 `localhost` 硬编码。

## 🔧 配置说明

- `.env` 支持自定义端口（如冲突可调整）：
  - `FRONTEND_PORT=3300`
  - `BACKEND_PORT=18000`
  - `OLLAMA_PORT=11434`
  - `WEAVIATE_PORT=8080`
- Weaviate 连接回退逻辑：
  - 后端的 `backend/db/vector_repo.py` 已增加 HTTP 回退机制。当容器域名（如 `weaviate:8080`）不可达时，会自动尝试 `http://localhost:8080`。
  - 在容器模式下无需手动配置；若在宿主机直接运行 Python 脚本，可将 `.env` 的 `WEAVIATE_URL` 或 `WEAVIATE_HOST` 改为 `localhost:8080`。

### 环境变量速览
- `DATABASE_URL`：PostgreSQL 连接串（示例：`postgresql://user:pass@host:5432/db`）
- `OLLAMA_API_URL`：Ollama API 地址（示例：`http://ollama-host:11434`）
- `WEAVIATE_URL` / `WEAVIATE_HOST`：Weaviate 地址（可选，启用 RAG 时使用）
- `LLM_MODEL_NAME` / `EMBEDDING_MODEL_NAME`：LLM 与向量模型名称
- `PUBLIC_BACKEND_URL`：后端对外基础地址（用于生成图片绝对 URL）
- `IMAGE_STORAGE_PATH`：后端图片目录（默认 `/app/data/images`）
- `REACT_APP_BACKEND_URL`：前端 API 前缀（默认 `/api`，由 Nginx 代理到后端）

## 🔍 API 接口

主要端点：
- `POST /assistant`：智能助手对话接口
- `GET /tasks`：获取任务列表
- `GET /tasks/screenshots/<filename>`：获取任务截图

请求示例：
```json
POST /assistant
{
  "query": "用户问题或指令",
  "conversation_id": "会话ID"
}
```

响应示例：
```json
{
  "response": "助手回复内容",
  "intent": "识别的意图类型",
  "confidence": 0.85,
  "conversation_id": "会话ID"
}
```

## 🐛 故障排除

- 容器启动失败：
  - 检查 Docker 服务是否运行、端口是否被占用
  - 查看编排状态：`docker-compose ps`
- 数据导入失败：
  - 确认 `ai_assistant_backend`、`ai_assistant_weaviate`、`ai_assistant_postgres`、`ollama_host` 容器已启动
  - 重新执行导入：`docker exec -i ai_assistant_backend python ingest_data_simple.py`
- Python 报错：`cannot import name '__version__' (weaviate-client)`：
  - 宿主机直接运行 Python 可能因环境不兼容导致该错误。建议使用容器内导入。
  - 如需本机修复：`python -m pip install --upgrade --force-reinstall weaviate-client`

## 🤝 贡献指南

1. Fork 项目
2. 创建功能分支：`git checkout -b feature/new-feature`
3. 提交更改：`git commit -am 'Add new feature'`
4. 推送分支：`git push origin feature/new-feature`
5. 创建 Pull Request

## 📄 许可证

本项目采用 MIT 许可证。

## 📞 支持

如有问题或建议：
- 提交 Issue
- 或联系项目维护者

---
提示：首次构建和拉取模型耗时较长，请耐心等待。