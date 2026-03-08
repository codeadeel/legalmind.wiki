All configuration is set via environment variables on the `backend` service in `docker-compose.yml`. No config files need to be edited beyond this.

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `OPENAI_API_KEY` | **Yes** | — | Your OpenAI secret key. Used for embeddings and all LLM calls. |
| `EMBED_MODEL` | No | `text-embedding-3-small` | OpenAI embedding model. Changing this invalidates any existing FAISS index — you must wipe volumes and re-ingest. |
| `LLM_MODEL` | No | `gpt-4o-mini` | OpenAI model used for reranking and answer generation. |
| `CHUNK_SIZE` | No | `512` | Maximum number of words per chunk during ingestion. |
| `CHUNK_OVERLAP` | No | `51` | Number of words carried over from the end of one chunk to the start of the next (~10% of `CHUNK_SIZE`). |
| `TOP_K_RETRIEVE` | No | `20` | Number of candidate chunks fetched by each search method (vector search and BM25) before fusion. |
| `TOP_K_RERANK` | No | `5` | Number of chunks passed to the LLM after reranking. These are the only chunks the LLM sees. |
| `DATA_DIR` | No | `/app/data` | Container path where `faiss.index` and `metadata.json` are written. Mapped to the `app_data` Docker volume. |

---

## Editing Configuration

Open `docker-compose.yml` and edit the `environment` block under the `backend` service:

```yaml
services:
  backend:
    environment:
      - OPENAI_API_KEY=sk-your-openai-key-here
      - EMBED_MODEL=text-embedding-3-small
      - LLM_MODEL=gpt-4o-mini
      - CHUNK_SIZE=512
      - CHUNK_OVERLAP=51
      - TOP_K_RETRIEVE=20
      - TOP_K_RERANK=5
      - DATA_DIR=/app/data
```

After changing any variable, restart the backend:

```bash
docker compose restart backend
```

> **Exception:** If you change `EMBED_MODEL`, you must wipe and rebuild the vector index — see below.

---

## Tuning Guide

**Documents have very long clauses and dense paragraphs**
Increase `CHUNK_SIZE` to 768 or 1024. Also increase `CHUNK_OVERLAP` proportionally (keep it ~10%).

**Answers reference the wrong part of the document**
Increase `TOP_K_RETRIEVE` to 30 so more candidates enter the reranking step. Or increase `TOP_K_RERANK` to 7–8 to give the LLM more context.

**Answers are too long or unfocused**
Decrease `TOP_K_RERANK` to 3. Fewer chunks = more focused answers.

**Costs are too high**
Switch `LLM_MODEL` to `gpt-4o-mini` (already the default — cheapest capable model). Reduce `TOP_K_RETRIEVE` to cut the number of embedding API calls per query.

**Changing the embedding model**
If you switch `EMBED_MODEL`, all existing vectors become incompatible with new query embeddings. You must wipe the index and re-ingest all documents:

```bash
docker compose down -v
docker compose up --build
# Then re-upload all PDFs
```

---

## Ports

| Port (host) | Port (container) | Service |
|---|---|---|
| `5185` | `8000` | FastAPI backend (direct API access) |
| `5186` | `80` | nginx frontend (UI + API proxy) |

The frontend proxies `/api/*` requests to the backend, so the UI only ever talks to port `5186`.
