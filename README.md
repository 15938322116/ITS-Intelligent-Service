# ITS - Intelligent Technical Service

> 基于 OpenAI Agents SDK 的多智能体 IT 智能客服系统

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/FastAPI-0.100+-green?logo=fastapi" />
  <img src="https://img.shields.io/badge/Vue.js-3.x-brightgreen?logo=vue.js" />
  <img src="https://img.shields.io/badge/OpenAI_Agents_SDK-latest-orange" />
  <img src="https://img.shields.io/badge/LangChain-RAG-purple" />
</p>

## 📌 项目简介

ITS（Intelligent Technical Service）是一个面向 IT 技术服务场景的多智能体系统，采用 **Hub-and-Spoke（中心辐射型）** 架构，通过调度器（Orchestrator）协调技术专家和业务专家两个子智能体，实现"怎么修"和"去哪修"两大核心服务闭环。

## 🏗 系统架构

```
┌──────────────────────────────────────────────────────┐
│                     Frontend (Vue.js)                │
│         Agent Web UI  ·  Knowledge Platform UI       │
└────────────────────────┬─────────────────────────────┘
                         │ SSE / REST API
┌────────────────────────┴─────────────────────────────┐
│                  Backend - App (FastAPI)              │
│  ┌─────────────────────────────────────────────────┐ │
│  │            Orchestrator Agent (调度器)            │ │
│  │         意图识别 · 路由分发 · 结果整合            │ │
│  └─────────┬───────────────────────┬───────────────┘ │
│            │ Handoff               │ Handoff          │
│  ┌─────────▼──────────┐  ┌────────▼───────────────┐ │
│  │  Technical Agent    │  │ Comprehensive Agent    │ │
│  │  (技术专家)         │  │ (业务专家)              │ │
│  │  · RAG 知识库查询   │  │ · MySQL 维修站查询     │ │
│  │  · MCP 联网搜索     │  │ · MCP 百度地图导航     │ │
│  └─────────┬──────────┘  └────────┬───────────────┘ │
└────────────┼──────────────────────┼──────────────────┘
             │ REST API             │ SQL + MCP
┌────────────▼──────────┐  ┌────────▼───────────────┐
│  Backend - Knowledge  │  │   MySQL · Baidu Map    │
│  (RAG 知识库平台)      │  │   (外部数据源)          │
│  LangChain · ChromaDB │  │                        │
└───────────────────────┘  └────────────────────────┘
```

## ✨ 核心特性

- **多智能体协作**：基于 OpenAI Agents SDK 实现 Handoff 机制，调度器负责意图识别与路由分发，子智能体各司其职
- **RAG 知识检索**：使用 LangChain + ChromaDB 构建向量知识库，支持 735 篇 IT 技术文档的语义检索，采用 BM25 + 向量混合检索策略
- **MCP 协议集成**：通过 Model Context Protocol 接入百度地图（路径规划）和阿里百炼（联网搜索）两大外部服务
- **三级位置降级**：用户位置解析支持 GPS 坐标 → 自然语言地名 → IP 地址三级降级，确保 100% 请求返回有效坐标
- **SSE 流式响应**：全链路 Server-Sent Events 推送，支持 4 类事件分类（思考中 / 工具调用 / 智能体切换 / 最终回答）
- **会话记忆管理**：基于文件系统的多会话管理，支持 3 轮历史裁剪策略以控制 Token 消耗

## 📁 目录结构

```
ITS-Intelligent-Service/
├── backend/
│   ├── app/                          # 多智能体中枢服务
│   │   ├── api/                      # FastAPI 路由层
│   │   ├── config/                   # 配置管理 (pydantic-settings)
│   │   ├── infrastructure/           # 基础设施层
│   │   │   ├── ai/                   # OpenAI Client & Prompt 加载器
│   │   │   ├── database/             # MySQL 连接池
│   │   │   ├── logging/              # 结构化日志
│   │   │   └── tools/                # 工具注册
│   │   │       ├── local/            # 本地工具 (知识库查询、维修站查询、位置解析)
│   │   │       └── mcp/              # MCP 工具 (百度地图、联网搜索)
│   │   ├── multi_agent/              # 多智能体核心
│   │   │   ├── agent_factory.py      # Agent 工厂 (统一构建)
│   │   │   ├── orchestrator_agent.py # 调度器智能体
│   │   │   ├── technical_agent.py    # 技术专家智能体
│   │   │   └── service_agent.py      # 业务专家智能体
│   │   ├── prompts/                  # Prompt 模板文件
│   │   ├── schemas/                  # 请求/响应模型
│   │   ├── services/                 # 业务逻辑层
│   │   └── repositories/             # 数据访问层 (会话持久化)
│   │
│   └── knowledge/                    # RAG 知识库平台
│       ├── api/                      # FastAPI 路由
│       ├── cli/                      # 爬虫 & 上传 CLI
│       ├── data/crawl/               # 知识文档 (Markdown)
│       ├── repositories/             # ChromaDB 向量存储
│       ├── services/
│       │   ├── crawler/              # 知识爬取 & 解析
│       │   ├── ingestion/            # 文档处理管线 (切分/清洗/入库)
│       │   ├── query_service.py      # RAG 查询服务
│       │   └── retrieval_service.py  # 混合检索 (BM25 + 向量)
│       └── utils/                    # Markdown 处理工具
│
└── frontend/
    ├── agent-web-ui/                 # 智能客服对话界面 (Vue 3)
    └── knowledge-platform-ui/        # 知识库管理平台 (Vue 3)
```

## 🛠 技术栈

| 层级 | 技术 |
|------|------|
| 多智能体编排 | OpenAI Agents SDK (Handoff / function_tool / Runner) |
| RAG 管线 | LangChain · ChromaDB · BM25 · BGE-M3 Embedding |
| 后端框架 | FastAPI · Uvicorn · Pydantic |
| 数据库 | MySQL (维修站) · ChromaDB (向量存储) |
| 外部服务 | MCP (百度地图 · 阿里百炼联网搜索) |
| 前端 | Vue 3 · Vite · Element Plus · SSE |
| LLM | Qwen3-32B (SiliconFlow) · Qwen3-Max (Bailian) |

## 🚀 快速开始

### 环境要求

- Python 3.10+
- Node.js 18+
- MySQL 8.0+

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/ITS-Intelligent-Service.git
cd ITS-Intelligent-Service
```

### 2. 配置后端

```bash
# 安装 App 依赖
cd backend/app
cp .env.example .env
# 编辑 .env 填入 API Key 和数据库配置
pip install -e .

# 安装 Knowledge 依赖
cd ../knowledge
cp .env.example .env
pip install -e .
```

### 3. 初始化数据库

```sql
CREATE DATABASE its DEFAULT CHARSET utf8mb4;
-- 导入 repair_shops 表结构（见 docs/schema.sql）
```

### 4. 构建知识库

```bash
cd backend/knowledge
# 爬取知识文档
python -m cli.crawl_cli
# 向量化入库
python -m cli.upload_cli
```

### 5. 启动服务

```bash
# 终端 1: 启动知识库服务 (端口 8001)
cd backend/knowledge
uvicorn api.main:app --host 0.0.0.0 --port 8001

# 终端 2: 启动 App 服务 (端口 8000)
cd backend/app
uvicorn api.main:app --host 0.0.0.0 --port 8000

# 终端 3: 启动前端
cd frontend/agent-web-ui
npm install && npm run dev
```

### 6. 访问

- 智能客服界面: `http://localhost:5173`
- 知识库管理: `http://localhost:5174`
- App API 文档: `http://localhost:8000/docs`
- Knowledge API 文档: `http://localhost:8001/docs`

## 📄 License

MIT
