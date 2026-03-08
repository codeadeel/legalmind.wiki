Welcome to the legalmind wiki!
# LegalMind Wiki

Welcome to the LegalMind wiki. LegalMind is a self-hosted Retrieval-Augmented Generation (RAG) system that lets lawyers and legal professionals upload PDF documents and ask natural-language questions, receiving precise answers with exact source citations — powered entirely by OpenAI and running locally via Docker.

---

## Wiki Pages

| Page | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | How the system works end-to-end, component diagram, data flows |
| [Getting Started](Getting-Started) | Prerequisites, setup, and first run |
| [Configuration](Configuration) | All environment variables and tuning parameters |
| [Ingestion Pipeline](Ingestion-Pipeline) | How PDFs are parsed, chunked, embedded, and stored |
| [Retrieval Pipeline](Retrieval-Pipeline) | Hybrid search, RRF fusion, and GPT reranking |
| [Answer Generation](Answer-Generation) | System prompt design, citation rules, LLM settings |
| [Semantic Cache](Semantic-Cache) | How repeated questions are served instantly |
| [API Reference](API-Reference) | All endpoints with request/response examples |
| [Frontend](Frontend) | UI overview and nginx proxy configuration |
| [Docker & Deployment](Docker-and-Deployment) | Docker Compose setup, volumes, ports |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |

---

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-username/legalmind-rag.git
cd legalmind-rag

# 2. Set your OpenAI key in docker-compose.yml
#    Replace: OPENAI_API_KEY=sk-your-openai-key-here

# 3. Build and run
docker compose up --build

# 4. Open the UI
open http://localhost:5186
```

---

## Key Facts

- **No external vector database** — uses FAISS, which runs inside the backend container
- **No Cohere / no extra paid APIs** — reranking is done by GPT itself
- **Two services only** — `backend` (FastAPI) and `frontend` (nginx)
- **Fully persistent** — FAISS index and uploaded PDFs survive container restarts via Docker volumes
- **Semantic cache** — identical or near-identical questions skip the full pipeline and return instantly
