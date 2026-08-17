# AgentChat v2.5.0 项目全景图

> 一个基于大模型的现代化智能对话系统 · 前后端分离 · 支持多 Agent / 工具调用 / RAG / MCP

---

## 一、技术栈

### 后端

```
Python >=3.12
├── Web 框架     → FastAPI 0.121 · uvicorn
├── AI 编排      → LangChain 1.2.15 · LangGraph
├── LLM 接口     → LangChain-OpenAI · DashScope SDK
├── 数据库       → MySQL 8.0 · SQLModel (ORM)
├── 缓存         → Redis 7.0
├── 向量库       → ChromaDB 1.3 · Milvus
├── 搜索         → Tavily · SerpAPI · Bocha
├── MCP 协议     → MCP SDK 1.27
├── 对象存储     → MinIO · 阿里云OSS
└── 其他         → loguru · PyMySQL · arxiv · pdf2docx
```

### 前端

```
Vue 3.4+ · Vite 5 · TypeScript
├── UI 库        → Element Plus 2.7+
├── 状态管理     → Pinia 2.1
├── 路由         → Vue Router 4.3
├── 流式通信     → fetch-event-source (SSE)
├── Markdown     → md-editor-v3
├── 图表         → ECharts 6
└── HTTP         → Axios
```

---

## 二、项目目录结构

```
                            ┌─ docker-compose.yml       ← 容器编排
                            ├─ Dockerfile               ← 后端镜像
         ┌─ docker/ ────────├─ Dockerfile.frontend      ← 前端镜像
         │                  ├─ docker_config.yaml       ← ★ 部署配置
         │                  ├─ mysql/init/              ← 数据库初始化
         │                  └─ start_linux.sh / .bat
         │
         │                  ┌─ main.py                  ← ★ 应用入口
         │                  ├─ settings.py              ← ★ 配置加载器
         │                  ├─ config.yaml              ← ★ 开发配置
         │                  │
         │                  ├─ api/ ─────────────────── ★ API层
         │                  │    ├─ router.py            ← 路由汇总
         │                  │    ├─ v1/ ──────────       ← 业务接口
         │                  │    │   ├── completion.py   ← ★ 对话(SSE)
         │                  │    │   ├── workspace.py    ← ★ 日常对话
         │                  │    │   ├── user.py         ← 登录注册
         │                  │    │   ├── agent.py        ← Agent管理
         │                  │    │   ├── llm.py          ← 模型管理
         │                  │    │   ├── knowledge.py    ← 知识库
         │                  │    │   ├── lingseek.py     ← 任务规划
         │                  │    │   └── ...15+文件
         │                  │    ├── services/           ← ★ 业务逻辑
         │                  │    └── responses/          ← 响应格式
         │                  │
         │                  ├─ core/ ────────────────── ★ 核心引擎
         │    ┌─ src/ ──────┤    ├─ agents/ ─────────── ★ Agent实现
         │    │   backend/  │    │   ├── general_agent.py  ← ★ 通用Agent
         │    │   agentchat/│    │   ├── react_agent.py    ← ReAct模式
         │    │             │    │   ├── mcp_agent.py      ← MCP集成
         │    │             │    │   ├── skill_agent.py    ← 技能绑定
         │    │             │    │   ├── plan_execute_agent.py
         │    │             │    │   ├── structured_response_agent.py
         │    │             │    │   ├── codeact_agent.py
         │    │             │    │   └── text2sql_agent.py
         │    │             │    └─ models/ ──────────── ★ 模型管理
         │    │             │        ├── manager.py      ← ★ 模型工厂
         │    │             │        ├── tool_call.py    ← 工具调用模型
         │    │             │        └── reason_model.py ← 推理模型
         │    │             │
         │    │             ├─ services/ ─────────────── 业务服务
         │    │             │    ├─ workspace/           ← ★ 工作区Agent
         │    │             │    ├─ memory/              ← ★ 记忆系统
         │    │             │    ├─ rag/                 ← ★ RAG知识库
         │    │             │    ├─ mcp/                 ← MCP管理
         │    │             │    └─ storage/             ← MinIO/OSS
         │    │             │
         │    │             ├─ tools/ ────────────────── ★ 内置工具
         │    │             │    ├── get_weather/        ← 天气查询
         │    │             │    ├── web_search/         ← 联网搜索x3
         │    │             │    ├── send_email/
         │    │             │    ├── arxiv/              ← 论文检索
         │    │             │    ├── delivery/           ← 快递查询
         │    │             │    ├── text2image/         ← 文生图
         │    │             │    ├── image2text/         ← 图片转文字
         │    │             │    ├── docx_to_pdf/        ← 文档转换
         │    │             │    ├── pdf_to_docx/
         │    │             │    ├── crawl_web/
         │    │             │    ├── resume_optimizer/
         │    │             │    └── openapi_tool/       ← 自定义工具
         │    │             │
         │    │             ├─ database/ ─────────────── 数据层
         │    │             ├─ mcp_servers/ ──────────── 内置MCP
         │    │             ├─ prompts/      ← Prompt模板
         │    │             ├─ schemas/      ← Pydantic模型
         │    │             ├─ middleware/   ← 中间件
         │    │             ├─ auth/         ← JWT
         │    │             └─ utils/        ← 工具函数
         │    │
         │    └─ frontend/ ───────────────── 前端源码
         │
         ├─ docs/     ← 文档
         └─ README.md
```

> ★ = 重点学习文件

---

## 三、架构分层

### 请求处理流程

```
                          浏览器
                             |
                    ┌────────▼────────┐
                    │  FastAPI 中间件   │
                    │  ① CORS         │ ← 跨域
                    │  ② TraceID      │ ← 追踪
                    │  ③ Whitelist    │ ← 白名单
                    └────────┬────────┘
                             |
                    ┌────────▼────────┐
                    │  路由 (router)   │
                    │  /api/v1/*      │
                    └────────┬────────┘
                             |
           ┌─────────────────┼─────────────────┐
           ▼                 ▼                  ▼
    ┌─────────────┐ ┌──────────────┐ ┌──────────────┐
    │ API Service │ │ Core 引擎    │ │ 数据层        │
    │ user/llm/   │ │ Agent/Model  │ │ DAO → MySQL  │
    │ dialog/...  │ │ Tool/Memory  │ │ ChromaDB     │
    └─────────────┘ └──────────────┘ └──────────────┘
```

### 各层职责

| 层级 | 目录 | 一句话职责 |
|:---:|:---|:---|
| ① API 层 | `api/v1/` | 接收请求、参数校验、统一响应 |
| ② 业务服务 | `api/services/` | 编排业务，组合 DAO + 第三方 |
| ③ 核心引擎 | `core/` | Agent 决策 + 模型管理 + 工具执行 |
| ④ 数据层 | `database/` | ORM 模型 + SQL 操作 |
| ⑤ 基础设施 | `services/` | 记忆/MCP/RAG/存储 |

---

## 四、核心模块

### 4.1 Agent 系统

```
                        GeneralAgent
                             |
               ┌─────────────┼──────────────┐
               ▼             ▼               ▼
        ┌──────────┐ ┌────────────┐ ┌──────────────┐
        │ 对话模型  │ │ 工具调用模型 │ │ Agent中间件   │
        │ 生成回复  │ │ 意图识别    │ │ 事件推送/选择 │
        └──────────┘ └────────────┘ └──────────────┘
               |
               ▼
        ┌──────────────────────────────────────────┐
        │              工具列表                      │
        │  ┌──────┐ ┌──────┐ ┌──────┐ ┌─────────┐  │
        │  │内置   │ │ MCP  │ │Skill │ │知识库检索│  │
        │  │x10   │ │外部  │ │子Agent│ │         │  │
        │  └──────┘ └──────┘ └──────┘ └─────────┘  │
        └──────────────────────────────────────────┘
```

**9 种 Agent 类型：**

| Agent | 文件 | 场景 |
|:---|:---|:---|
| GeneralAgent | core/agents/general_agent.py | 通用对话 |
| WorkSpaceSimpleAgent | services/workspace/simple_agent.py | 日常轻量 |
| MCPAgent | core/agents/mcp_agent.py | MCP 服务器集成 |
| SkillAgent | core/agents/skill_agent.py | 技能绑定 |
| ReActAgent | core/agents/react_agent.py | 思考-行动-观察 |
| PlanExecuteAgent | core/agents/plan_execute_agent.py | 规划->分步执行 |
| StructuredResponseAgent | core/agents/structured_response_agent.py | 结构化输出 |
| CodeActAgent | core/agents/codeact_agent.py | 代码执行 |
| Text2SQLAgent | core/agents/text2sql_agent.py | NL->SQL |

---

### 4.2 工具系统

```python
# tools/get_weather/action.py
@tool("get_weather")
def get_weather(city: str):
    ...

# tools/__init__.py 注册中心
WorkSpacePlugins = {
    "get_weather": get_weather,
    ...
}
```

工具 = @tool 装饰的 Python 函数，自动生成 OpenAI Function Calling Schema

---

### 4.3 日常对话流程

```
你输入"太原天气"
      |
      ▼
workspace_simple_chat()          ← api/v1/workspace.py
      |
WorkSpaceSimpleAgent.astream()   ← services/workspace/simple_agent.py
 ├── setup_plugin_tools()        ← 加载天气工具
 ├── setup_mcp_tools()           ← 加载MCP工具
 └── create_react_agent()        ← 创建ReAct Agent
      |
react_agent.ainvoke()            ← LangChain执行
 ├── LLM -> 调用 get_weather()
 ├── 执行高德API -> 返回结果
 └── LLM -> 生成回复
      |
model.astream() -> SSE 流式返回
 └── 保存会话 + 生成标题
```

---

### 4.4 三层记忆系统

```
       用户消息
          |
    ┌─────┴─────┐
    ▼           ▼
┌────────┐ ┌────────┐
│ 短期   │ │ 长期   │
│ MySQL  │ │ChromaDB│
│ 最近   │ │跨会话   │
│3000tok │ │持久化   │
└───┬────┘ └────────┘
    ▼
┌────────┐
│ 历史   │
│ 摘要   │
│ MySQL  │
│ 自动   │
│ 压缩   │
└────────┘
```

---

### 4.5 SSE 流式通信

```
前端 fetchEventSource
  | POST /api/v1/workspace/simple/chat
  ▼
后端 StreamingResponse
  ├── {"type":"event","data":{"status":"START","title":"天气预报"}}
  ├── {"type":"response_chunk","data":{"chunk":"太原"}}
  ├── {"type":"response_chunk","data":{"chunk":"今天晴,23C..."}}
  ├── {"type":"event","data":{"status":"END","title":"天气预报"}}
  └── [连接关闭]
```

---

### 4.6 配置体系

```
docker/docker_config.yaml    ← 部署用
        |
   (构建时复制到容器)
        ▼
config.yaml                  ← 开发用
        |
   settings.py -> init_app_settings()
        |
        ▼
   app_settings (全局单例)
```

---

## 五、Docker 架构

```
┌────────────────────────────────────────────────────┐
│              agentchat-network (bridge)             │
│                                                    │
│  ┌──────────┐     ┌──────────┐                     │
│  │ Frontend │────>│ Backend  │                     │
│  │ :8090    │     │ :7860    │                     │
│  │          │     │          │                     │
│  │ /api ────┼────>│ (代理)   │                     │
│  └──────────┘     └────┬─────┘                     │
│                        │                           │
│        ┌───────────────┼───────────────┐           │
│        ▼               ▼               ▼           │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐       │
│  │  MySQL   │   │  Redis   │   │  MinIO   │       │
│  │  :3306   │   │  :6379   │   │ :9000    │       │
│  └──────────┘   └──────────┘   └──────────┘       │
└────────────────────────────────────────────────────┘
```

容器间通过服务名通信: backend -> mysql:3306 / redis:6379

---

## 六、核心数据流

### 对话请求

```
POST /api/v1/completion (SSE)
 │
 ├─ 获取Agent配置
 ├─ 加载短期记忆(MySQL)
 ├─ 加载历史摘要(MySQL)
 ├─ 加载长期记忆(ChromaDB)
 ├─ 构建Prompt -> 创建GeneralAgent
 │
 ├─ Agent执行
 │   ├─ react_agent 判断是否调工具
 │   ├─ 是 -> 执行工具 -> 结果回LLM
 │   └─ 否 -> 直接生成
 │
 └─ SSE 流式返回
    完成后异步:
     ├─ 保存历史
     ├─ 更新摘要
     └─ 存储长期记忆
```

---

## 七、设计模式

| 模式 | 位置 | 说明 |
|:---|:---|:---|
| 工厂模式 | core/models/manager.py | 统一创建 LLM 实例 |
| 策略模式 | core/agents/* | 8 种 Agent 策略 |
| 中间件 | middleware/ | FastAPI 洋葱模型 |
| 观察者 | SSE 流式 | 前端订阅事件 |
| DAO | database/dao/ | 数据访问分离 |
| 配置驱动 | config.yaml | 全部可配置 |
| DI | FastAPI Depends | 认证等切面 |

---

## 八、快速启动

```bash
cd docker
vim docker_config.yaml             # 修改 API Key
docker-compose up --build -d       # 启动
```

| 服务 | 地址 |
|:---|:---|
| 前端 | http://localhost:8090 |
| 后端 | http://localhost:7860 |
| API 文档 | http://localhost:7860/docs |
| 日志 | docker-compose logs -f backend |
