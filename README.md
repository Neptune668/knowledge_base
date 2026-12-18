# 掌柜智库（knowledge_base）

> 基于 LangGraph + FastAPI 的检索增强生成（RAG）知识库问答系统：支持 PDF / Markdown 文档导入、多路检索融合、重排序与 SSE 流式问答。

[English](README.en.md) | 简体中文

---

## 项目简介

掌柜智库（`knowledge_base_0525`）是一个面向**商品 / 产品手册**场景的智能知识库。你可以批量上传产品说明书（PDF / Markdown），系统会自动完成解析、切分、商品名识别、向量化并写入 Milvus；随后用户以自然语言（包括口语化提问）询问某个商品的使用方法时，系统会同时从**本地向量库、HyDE 语义检索、Web 搜索**多路召回，经 RRF 融合与重排序后交由大模型生成答案，并通过 SSE 实时流式返回。

两个独立的 FastAPI 服务分别承担导入与查询：

- **导入服务**（`web/api/import_service.py`）— 监听 `127.0.0.1:8000`
- **查询服务**（`web/api/query_service.py`）— 监听 `127.0.0.1:8001`

> 本文档依据 `master` 分支的实际代码结构整理。

## 核心特性

- **文档导入流水线**：MinerU 解析 PDF → 图片处理 → 文档切分 → 商品名识别 → BGE-M3 嵌入 → Milvus 入库
- **多路检索融合**：向量检索、HyDE 检索、Web 搜索（MCP）三路召回，RRF 倒数排名融合 + 重排序模型精排
- **流式问答**：基于 SSE 的实时答案推送，配合 MongoDB 保存会话历史
- **异步任务追踪**：上传后返回任务 ID，前端轮询 `/status/{task_id}` 获取各节点进度
- **对象存储**：上传的原始文件持久化到 MinIO，本地临时文件与结果按 `日期 / 任务ID` 分层隔离
- **LangGraph 编排**：导入与查询各一条工作流，节点化设计便于扩展与替换
- **在线文档**：FastAPI 自动生成 Swagger 文档，附带 `chat.html` / `import.html` 两个前端页面

## 系统架构

```mermaid
flowchart LR
    U["用户 / 浏览器"] -->|上传文档| IMP["导入服务 :8000"]
    U -->|提问| QRY["查询服务 :8001"]
    IMP --> MF["MinerU 解析 PDF"]
    MF --> SPLIT["切分 · 商品识别 · BGE-M3 向量化"]
    SPLIT --> MIL[("Milvus 向量库")]
    IMP --> MIN[("MinIO 对象存储")]
    QRY --> RET["多路召回：向量 / HyDE / Web MCP"]
    RET --> RRF["RRF 融合 + 重排序"]
    RRF --> LLM["DashScope LLM"]
    LLM -->|SSE 流式| U
    QRY --> MON[("MongoDB 会话历史")]
```

### 导入工作流（`processor/import_processor/main_graph.py`）

```mermaid
flowchart TD
    A["a_node_entry<br/>入口"] --> B{"文件类型？"}
    B -->|PDF| C["b_node_pdf_to_md<br/>MinerU 转 Markdown"]
    B -->|Markdown| D["c_node_md_img<br/>图片处理"]
    C --> D
    D --> E["d_node_document_split<br/>文档切分"]
    E --> F["e_node_item_name_recognition<br/>商品名识别"]
    F --> G["f_node_bge_embedding<br/>BGE-M3 嵌入"]
    G --> H["g_node_import_milvus<br/>写入 Milvus"]
```

### 查询工作流（`processor/query_processor/main_graph.py`）

```mermaid
flowchart TD
    A["a_node_item_name_confirm<br/>商品名确认"] --> B{"已直接给出答案？"}
    B -->|是| G["g_node_answer_output<br/>答案生成"]
    B -->|否| C1["b_node_search_embedding<br/>向量检索"]
    B -->|否| C2["c_node_search_embedding_hyde<br/>HyDE 检索"]
    B -->|否| C3["d_node_web_search_mcp<br/>Web 搜索"]
    C1 --> E["e_node_rrf<br/>RRF 融合"]
    C2 --> E
    C3 --> E
    E --> F["f_node_rerank<br/>重排序"]
    F --> G
    G --> END(["结束"])
```

## 技术栈

| 层次 | 选型 | 说明 |
| --- | --- | --- |
| 语言 / 环境 | Python 3.11（conda 或 venv） | 需要 NVIDIA GPU 进行嵌入与重排序推理 |
| 流程编排 | LangGraph | 导入、查询两条 StateGraph 工作流 |
| Web 框架 | FastAPI + Uvicorn | 导入服务 `:8000`，查询服务 `:8001` |
| PDF 解析 | MinerU | 支持 API 与本地 Pipeline 两种后端 |
| 嵌入 / 重排 | BGE-M3、BGE-reranker-large、FlagEmbedding | 通过 ModelScope 下载模型 |
| 向量数据库 | Milvus | `kb_chunks` 切片集合、`kb_item_names` 商品名集合 |
| 文档数据库 | MongoDB | 会话历史与消息记录 |
| 对象存储 | MinIO | 原始文件持久化 |
| 大模型 | DashScope OpenAI 兼容接口 | `qwen-flash`、`qwen3-vl-flash` 等 |
| 检索增强 | HyDE、RRF、Web Search MCP | 多路召回与融合精排 |
| 依赖 / 加速 | pip / uv、PyTorch CUDA、Docker 镜像源 | `daemon.json` 提供镜像加速配置 |

## 目录结构

```text
knowledge_base/
├── config/                      # 各组件配置（从环境变量读取）
│   ├── bailian_mcp_config.py    # 百炼 Web 搜索 MCP
│   ├── embedding_config.py      # 嵌入模型
│   ├── lm_config.py             # 大语言模型 / 视觉语言模型
│   ├── milvus_config.py         # 向量库
│   ├── mineru_config.py         # PDF 解析
│   ├── minio_config.py          # 对象存储
│   └── reranker_config.py       # 重排序模型
├── finetune/                    # 模型微调相关
├── processor/                   # LangGraph 业务处理流程
│   ├── import_processor/        # 导入工作流
│   │   ├── base.py, exceptions.py, import_config.py, state.py, main_graph.py
│   │   └── nodes/               # 入口 → PDF 解析 → 图片 → 切分 → 商品识别 → 嵌入 → 入库
│   └── query_processor/         # 查询工作流
│       ├── base.py, state.py, main_graph.py
│       ├── prompt/              # 提示词模板
│       └── nodes/               # 商品确认 → 向量/HyDE/Web 检索 → RRF → 重排 → 答案
├── tool/                        # 工具脚本（download_bgem3.py、logger.py）
├── utils/                       # 通用工具
│   ├── embedding_utils.py, llm_utils.py
│   ├── milvus_utils.py, minio_utils.py
│   ├── mongo_history_utils.py, mongo_test_utils.py
│   ├── reranker_http_utils.py, sse_utils.py, task_utils.py
│   └── ...
├── web/                         # Web 层
│   ├── api/
│   │   ├── import_service.py    # 导入 API（:8000）
│   │   └── query_service.py     # 查询 API（:8001）
│   └── page/
│       ├── chat.html            # 聊天界面
│       └── import.html          # 导入界面
├── test/                        # 测试代码
├── .env.example                 # 环境变量模板
├── daemon.json                  # Docker 镜像加速配置
└── trimming.md                  # 开发笔记
```

## 快速开始

### 前置要求

- Python 3.11，建议使用 conda 或 venv 隔离环境
- NVIDIA GPU 与匹配的 CUDA 驱动（BGE-M3 / Reranker 默认使用 `cuda:0`）
- 可用的 MinerU API Token（或使用本地模型）
- 阿里云百炼（DashScope）API Key
- 已启动的 Milvus、MongoDB、MinIO 服务（可用 Docker 部署，`daemon.json` 中附有国内镜像源）

### 1. 克隆仓库并创建环境

```bash
git clone https://github.com/Neptune668/knowledge_base.git
cd knowledge_base

conda create -n py311 python=3.11
conda activate py311
# 或者使用 venv：
# python -m venv kb311
# Windows: .\kb311\Scripts\activate
# Linux/Mac: source kb311/bin/activate
```

### 2. 安装 PyTorch（按 CUDA 版本选择一条）

```bash
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
# CUDA 12.4 / 12.6
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
# RTX 5090（CUDA 12.8 预览版）
pip install --pre torch torchvision --index-url https://download.pytorch.org/whl/nightly/cu128
```

验证：

```bash
python -c "import torch; print('CUDA Available:', torch.cuda.is_available(), torch.version.cuda)"
```

### 3. 安装 MinerU（PDF 解析）

```bash
pip install -i https://mirrors.aliyun.com/pypi/simple uv
uv pip install -U "mineru[all]" -i https://mirrors.aliyun.com/pypi/simple
mineru --version

# 配置模型缓存（Windows PowerShell 示例）
$env:MODELSCOPE_CACHE="D:\ai_models\modelscope_cache"
mineru-models-download          # 下载 MinerU 模型
mineru -p xxx.pdf -o output --backend pipeline   # 冒烟测试
```

### 4. 安装 BGE-M3 与重排序模型

```bash
pip install "pymilvus[model]" transformers FlagEmbedding modelscope
python tool/download_bgem3.py   # 通过 ModelScope 下载 BAAI/bge-m3
```

### 5. 安装 API 依赖

```bash
pip install fastapi "uvicorn[standard] python-multipart" python-dotenv langgraph pymilvus pymongo minio
```

### 6. 配置环境变量

复制 `.env.example` 为 `.env`，并至少填写以下密钥与地址：

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

| 配置项 | 说明 | 示例 |
| --- | --- | --- |
| `MINERU_API_TOKEN` / `MINERU_BASE_URL` | MinerU API 凭据与地址 | `https://mineru.net/api/v4` |
| `OPENAI_API_KEY` / `OPENAI_API_BASE` | DashScope OpenAI 兼容接口 | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `MODELSCOPE_CACHE` / `HF_HOME` | 模型缓存目录 | `D:/ai_models/modelscope_cache` |
| `BGE_M3_PATH` / `BGE_RERANKER_LARGE` | 本地嵌入与重排序模型路径 | `.../models/BAAI/bge-m3` |
| `BGE_DEVICE` / `BGE_RERANKER_DEVICE` | 推理设备 | `cuda:0` |
| `MILVUS_URL` | Milvus 地址 | `http://localhost:19530` |
| `MONGO_URL` / `MONGO_DB_NAME` | MongoDB 地址与库名 | `mongodb://localhost:27017` / `kb001` |
| `MINIO_ENDPOINT` / `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` / `MINIO_BUCKET_NAME` | MinIO 连接信息 | `localhost:9000` / `minioadmin` |
| `MCP_DASHSCOPE_BASE_URL` | Web 搜索 MCP 服务 | DashScope WebSearch SSE 地址 |

完整变量及默认值见 `.env.example`。

### 7. 启动服务

在两个终端中分别运行：

```bash
# 终端 1：导入服务
python web/api/import_service.py     # http://127.0.0.1:8000/import.html

# 终端 2：查询服务
python web/api/query_service.py      # http://127.0.0.1:8001/chat.html
```

Swagger 文档：`http://127.0.0.1:8000/docs`、`http://127.0.0.1:8001/docs`。

## API 接口

### 导入服务（`:8000`）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/import.html` | 文件导入前端页面 |
| `POST` | `/upload` | 多文件上传（`multipart/form-data`），返回 `task_ids`，并异步启动导入工作流 |
| `GET` | `/status/{task_id}` | 查询任务状态：`pending` / `processing` / `completed` / `failed`，以及已完成、运行中节点列表 |

### 查询服务（`:8001`）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/chat.html` | 聊天前端页面 |
| `POST` | `/query` | 发起查询，请求体 `{"query", "session_id", "is_stream"}`；非流式直接返回答案，流式返回任务已启动提示 |
| `GET` | `/stream/{session_id}` | 以 SSE（`text/event-stream`）流式获取答案 |
| `GET` | `/history/{session_id}` | 获取会话历史，支持 `limit` 参数（默认 50） |

### 调用示例

```bash
# 上传文档（可同时指定多个 -F "files=@..."）
curl -X POST http://127.0.0.1:8000/upload -F "files=@manual.pdf"

# 轮询导入进度
curl http://127.0.0.1:8000/status/<task_id>

# 非流式提问
curl -X POST http://127.0.0.1:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query": "B530 这个设备怎么开机？", "session_id": "demo-001", "is_stream": false}'

# 流式提问：先发起请求，再订阅 SSE
curl -X POST http://127.0.0.1:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query": "B530 怎么连接蓝牙？", "session_id": "demo-002", "is_stream": true}'
curl -N http://127.0.0.1:8001/stream/demo-002
```

## 参与贡献

1. Fork 本仓库
2. 新建分支 `Feat_xxx`
3. 提交代码并推送
4. 创建 Pull Request

欢迎改进文档、补充测试、优化检索策略或扩展新的处理节点。

## 许可证

本项目暂未指定开源许可证；如需在项目中商用或二次分发，请先联系作者确认。

## 致谢

项目依赖 LangGraph、FastAPI、MinerU、Milvus、MongoDB、MinIO、FlagEmbedding 及阿里云百炼等开源组件与云服务，特此感谢。
