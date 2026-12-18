# Zhanggui Knowledge Base (knowledge_base)

> A Retrieval-Augmented Generation (RAG) knowledge base built with LangGraph and FastAPI. It supports PDF / Markdown ingestion, multi-route retrieval fusion, re-ranking, and SSE streaming chat.

English | [简体中文](README.md)

---

## Overview

Zhanggui Knowledge Base (`knowledge_base_0525`) is an intelligent knowledge base designed for **product manual / merchandise** scenarios. Batch-upload product manuals (PDF / Markdown) and the system automatically parses, splits, recognizes product names, embeds, and stores them in Milvus. When a user asks about a product in natural language — including colloquial questions — the system retrieves from **local vector search, HyDE semantic search, and web search** in parallel, fuses the results with Reciprocal Rank Fusion (RRF), re-ranks them, and lets an LLM generate the answer, streamed back in real time over SSE.

Two independent FastAPI services handle ingestion and querying:

- **Ingestion service** (`web/api/import_service.py`) — listens on `127.0.0.1:8000`
- **Query service** (`web/api/query_service.py`) — listens on `127.0.0.1:8001`

> This document is written against the actual code structure of the `master` branch.

## Features

- **Document ingestion pipeline**: MinerU PDF parsing → image processing → document splitting → product name recognition → BGE-M3 embedding → Milvus import
- **Multi-route retrieval fusion**: parallel vector search, HyDE search, and web search (MCP), combined via RRF and a re-ranking model
- **Streaming answers**: real-time SSE answer delivery with chat history persisted in MongoDB
- **Async task tracking**: each upload returns a task ID; the frontend polls `/status/{task_id}` for per-node progress
- **Object storage**: original uploads are persisted to MinIO; local temp files and results are isolated by `date / task_id`
- **LangGraph orchestration**: one workflow for ingestion and one for querying, with modular nodes that are easy to extend
- **Ready-to-use UI**: auto-generated Swagger docs plus two frontend pages, `chat.html` and `import.html`

## Architecture

```mermaid
flowchart LR
    U["User / Browser"] -->|upload| IMP["Ingestion API :8000"]
    U -->|ask| QRY["Query API :8001"]
    IMP --> MF["MinerU PDF parsing"]
    MF --> SPLIT["Split · product recognition · BGE-M3 embedding"]
    SPLIT --> MIL[("Milvus")]
    IMP --> MIN[("MinIO")]
    QRY --> RET["Multi-route recall: vector / HyDE / Web MCP"]
    RET --> RRF["RRF fusion + re-ranking"]
    RRF --> LLM["DashScope LLM"]
    LLM -->|SSE stream| U
    QRY --> MON[("MongoDB chat history")]
```

### Ingestion workflow (`processor/import_processor/main_graph.py`)

```mermaid
flowchart TD
    A["a_node_entry<br/>entry"] --> B{"File type?"}
    B -->|PDF| C["b_node_pdf_to_md<br/>MinerU to Markdown"]
    B -->|Markdown| D["c_node_md_img<br/>image processing"]
    C --> D
    D --> E["d_node_document_split<br/>document splitting"]
    E --> F["e_node_item_name_recognition<br/>product name recognition"]
    F --> G["f_node_bge_embedding<br/>BGE-M3 embedding"]
    G --> H["g_node_import_milvus<br/>write to Milvus"]
```

### Query workflow (`processor/query_processor/main_graph.py`)

```mermaid
flowchart TD
    A["a_node_item_name_confirm<br/>product confirmation"] --> B{"Answer already set?"}
    B -->|Yes| G["g_node_answer_output<br/>answer generation"]
    B -->|No| C1["b_node_search_embedding<br/>vector search"]
    B -->|No| C2["c_node_search_embedding_hyde<br/>HyDE search"]
    B -->|No| C3["d_node_web_search_mcp<br/>web search"]
    C1 --> E["e_node_rrf<br/>RRF fusion"]
    C2 --> E
    C3 --> E
    E --> F["f_node_rerank<br/>re-ranking"]
    F --> G
    G --> END(["End"])
```

## Tech Stack

| Layer | Choice | Notes |
| --- | --- | --- |
| Language / runtime | Python 3.11 (conda or venv) | NVIDIA GPU required for embedding and re-ranking |
| Workflow | LangGraph | Two StateGraph workflows: ingestion and query |
| Web framework | FastAPI + Uvicorn | Ingestion `:8000`, query `:8001` |
| PDF parsing | MinerU | API or local pipeline backend |
| Embedding / reranking | BGE-M3, BGE-reranker-large, FlagEmbedding | Models downloaded via ModelScope |
| Vector database | Milvus | `kb_chunks` and `kb_item_names` collections |
| Document database | MongoDB | Sessions and message history |
| Object storage | MinIO | Persistent original files |
| LLM | DashScope OpenAI-compatible API | `qwen-flash`, `qwen3-vl-flash`, etc. |
| Retrieval enhancements | HyDE, RRF, Web Search MCP | Multi-route recall and fusion |
| Dependencies / acceleration | pip / uv, PyTorch CUDA, Docker mirrors | `daemon.json` provides registry mirrors |

## Project Structure

```text
knowledge_base/
├── config/                      # Component configs (from environment variables)
│   ├── bailian_mcp_config.py    # Baichuan / Bailian web search MCP
│   ├── embedding_config.py      # Embedding model
│   ├── lm_config.py             # LLM / vision-language model
│   ├── milvus_config.py         # Vector database
│   ├── mineru_config.py         # PDF parsing
│   ├── minio_config.py          # Object storage
│   └── reranker_config.py       # Re-ranking model
├── finetune/                    # Model fine-tuning
├── processor/                   # LangGraph business workflows
│   ├── import_processor/        # Ingestion workflow
│   │   ├── base.py, exceptions.py, import_config.py, state.py, main_graph.py
│   │   └── nodes/               # entry → PDF → images → split → product recognition → embedding → import
│   └── query_processor/         # Query workflow
│       ├── base.py, state.py, main_graph.py
│       ├── prompt/              # Prompt templates
│       └── nodes/               # confirm → vector/HyDE/web search → RRF → rerank → answer
├── tool/                        # Utility scripts (download_bgem3.py, logger.py)
├── utils/                       # Shared helpers
│   ├── embedding_utils.py, llm_utils.py
│   ├── milvus_utils.py, minio_utils.py
│   ├── mongo_history_utils.py, mongo_test_utils.py
│   ├── reranker_http_utils.py, sse_utils.py, task_utils.py
│   └── ...
├── web/                         # Web layer
│   ├── api/
│   │   ├── import_service.py    # Ingestion API (:8000)
│   │   └── query_service.py     # Query API (:8001)
│   └── page/
│       ├── chat.html            # Chat UI
│       └── import.html          # Upload UI
├── test/                        # Tests
├── .env.example                 # Environment variable template
├── daemon.json                  # Docker registry mirrors
└── trimming.md                  # Development notes
```

## Getting Started

### Prerequisites

- Python 3.11, preferably in an isolated conda or venv environment
- NVIDIA GPU with matching CUDA drivers (BGE-M3 / re-ranker default to `cuda:0`)
- A valid MinerU API token (or local MinerU models)
- An Alibaba Cloud DashScope API key
- Running Milvus, MongoDB, and MinIO instances (Docker works well; `daemon.json` includes China mirror sources)

### 1. Clone and create the environment

```bash
git clone https://github.com/Neptune668/knowledge_base.git
cd knowledge_base

conda create -n py311 python=3.11
conda activate py311
# Or with venv:
# python -m venv kb311
# Windows: .\kb311\Scripts\activate
# Linux/Mac: source kb311/bin/activate
```

### 2. Install PyTorch (pick one matching your CUDA version)

```bash
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
# CUDA 12.4 / 12.6
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
# RTX 5090 (CUDA 12.8 nightly)
pip install --pre torch torchvision --index-url https://download.pytorch.org/whl/nightly/cu128
```

Verify:

```bash
python -c "import torch; print('CUDA Available:', torch.cuda.is_available(), torch.version.cuda)"
```

### 3. Install MinerU (PDF parsing)

```bash
pip install -i https://mirrors.aliyun.com/pypi/simple uv
uv pip install -U "mineru[all]" -i https://mirrors.aliyun.com/pypi/simple
mineru --version

# Configure the model cache (Windows PowerShell example)
$env:MODELSCOPE_CACHE="D:\ai_models\modelscope_cache"
mineru-models-download          # download MinerU models
mineru -p xxx.pdf -o output --backend pipeline   # smoke test
```

### 4. Install BGE-M3 and the re-ranking model

```bash
pip install "pymilvus[model]" transformers FlagEmbedding modelscope
python tool/download_bgem3.py   # downloads BAAI/bge-m3 via ModelScope
```

### 5. Install API dependencies

```bash
pip install fastapi "uvicorn[standard] python-multipart" python-dotenv langgraph pymilvus pymongo minio
```

### 6. Configure environment variables

Copy `.env.example` to `.env` and fill in at least the following keys and endpoints:

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

| Variable | Description | Example |
| --- | --- | --- |
| `MINERU_API_TOKEN` / `MINERU_BASE_URL` | MinerU API token and endpoint | `https://mineru.net/api/v4` |
| `OPENAI_API_KEY` / `OPENAI_API_BASE` | DashScope OpenAI-compatible API | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `MODELSCOPE_CACHE` / `HF_HOME` | Model cache directories | `D:/ai_models/modelscope_cache` |
| `BGE_M3_PATH` / `BGE_RERANKER_LARGE` | Local embedding and re-ranking model paths | `.../models/BAAI/bge-m3` |
| `BGE_DEVICE` / `BGE_RERANKER_DEVICE` | Inference devices | `cuda:0` |
| `MILVUS_URL` | Milvus endpoint | `http://localhost:19530` |
| `MONGO_URL` / `MONGO_DB_NAME` | MongoDB URL and database | `mongodb://localhost:27017` / `kb001` |
| `MINIO_ENDPOINT` / `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` / `MINIO_BUCKET_NAME` | MinIO credentials | `localhost:9000` / `minioadmin` |
| `MCP_DASHSCOPE_BASE_URL` | Web search MCP service | DashScope WebSearch SSE endpoint |

See `.env.example` for the full list of variables and default values.

### 7. Start the services

Run these in two separate terminals:

```bash
# Terminal 1: ingestion service
python web/api/import_service.py     # http://127.0.0.1:8000/import.html

# Terminal 2: query service
python web/api/query_service.py      # http://127.0.0.1:8001/chat.html
```

Swagger docs: `http://127.0.0.1:8000/docs` and `http://127.0.0.1:8001/docs`.

## API Reference

### Ingestion service (`:8000`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/import.html` | File upload UI |
| `POST` | `/upload` | Multi-file upload (`multipart/form-data`); returns `task_ids` and starts the ingestion workflow asynchronously |
| `GET` | `/status/{task_id}` | Task state: `pending` / `processing` / `completed` / `failed`, plus completed and running node lists |

### Query service (`:8001`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/chat.html` | Chat UI |
| `POST` | `/query` | Submit a query with body `{"query", "session_id", "is_stream"}`; non-streaming returns the answer directly, streaming returns a "started" message |
| `GET` | `/stream/{session_id}` | Stream the answer over SSE (`text/event-stream`) |
| `GET` | `/history/{session_id}` | Retrieve chat history; supports `limit` (default 50) |

### Usage examples

```bash
# Upload documents (repeat -F "files=@..." for multiple files)
curl -X POST http://127.0.0.1:8000/upload -F "files=@manual.pdf"

# Poll ingestion progress
curl http://127.0.0.1:8000/status/<task_id>

# Non-streaming query
curl -X POST http://127.0.0.1:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query": "How do I power on the B530?", "session_id": "demo-001", "is_stream": false}'

# Streaming query: submit first, then subscribe to SSE
curl -X POST http://127.0.0.1:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query": "How do I pair the B530 via Bluetooth?", "session_id": "demo-002", "is_stream": true}'
curl -N http://127.0.0.1:8001/stream/demo-002
```

## Contributing

1. Fork this repository
2. Create a feature branch `Feat_xxx`
3. Commit and push your changes
4. Open a Pull Request

Contributions are welcome — documentation improvements, more tests, better retrieval strategies, or new processing nodes.

## License

No open-source license is specified yet. Please contact the author before commercial use or redistribution.

## Acknowledgements

This project builds on LangGraph, FastAPI, MinerU, Milvus, MongoDB, MinIO, FlagEmbedding, and Alibaba Cloud DashScope. Thanks to all of them.
