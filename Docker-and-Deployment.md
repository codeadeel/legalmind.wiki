LegalMind runs entirely via Docker Compose. Two containers are started: the FastAPI backend and the nginx frontend. No other services are required.

---

## Services

```yaml
services:
  backend    # FastAPI + FAISS + Python pipeline
  frontend   # nginx serving index.html + proxying /api/*
```

### backend

| Property | Value |
|---|---|
| Build context | `./backend` |
| Internal port | `8000` (uvicorn) |
| External port | `5185` |
| Command | `uvicorn main:app --host 0.0.0.0 --port 8000` |
| Volumes | `app_data:/app/data`, `uploaded_docs:/app/uploads` |

### frontend

| Property | Value |
|---|---|
| Build context | `./frontend` |
| Internal port | `80` (nginx) |
| External port | `5186` |
| Depends on | `backend` |

---

## Volumes

Two named volumes provide persistent storage:

| Volume | Mount point | Contents |
|---|---|---|
| `app_data` | `/app/data` | `faiss.index` + `metadata.json` — the vector index and all chunk metadata |
| `uploaded_docs` | `/app/uploads` | Original uploaded PDF files |

These volumes survive `docker compose down` and `docker compose restart`. Data is only lost when you explicitly remove volumes with `docker compose down -v`.

---

## Common Commands

```bash
# First build and start
docker compose up --build

# Start (no rebuild)
docker compose up

# Start in background
docker compose up -d

# Stop (preserve volumes)
docker compose down

# Stop and wipe all data (fresh start)
docker compose down -v

# Rebuild backend only (after code changes)
docker compose build backend && docker compose up -d

# Restart backend only (after config changes)
docker compose restart backend

# View live logs
docker compose logs -f

# View backend logs only
docker compose logs -f backend

# Open a shell in the backend container
docker compose exec backend bash
```

---

## Backend Dockerfile

```dockerfile
FROM python:3.11-slim

# Tesseract OCR + Poppler (for pdfplumber page rendering)
RUN apt-get update && apt-get install -y \
    tesseract-ocr \
    poppler-utils \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

EXPOSE 8000
```

**Why `python:3.11-slim`?** Slim images exclude most system tools, keeping the image small. Tesseract and Poppler are installed explicitly as they are required for OCR and PDF page rendering respectively.

---

## Deploying on a Remote Server

1. Install Docker and Docker Compose on the server
2. Clone the repository
3. Set your OpenAI key in `docker-compose.yml`
4. Run `docker compose up --build -d`
5. Open port `5186` in the server's firewall

The UI is then accessible at `http://<server-ip>:5186`. For HTTPS, place a reverse proxy (e.g., nginx or Caddy) in front of port `5186`.

---

## Scaling Considerations

The current setup is single-instance and designed for a team of legal professionals sharing one deployment. For larger scale:

- **FAISS index size:** `IndexFlatIP` performs exhaustive search and scales linearly. For collections above ~1M chunks, switch to `IndexIVFFlat` or `IndexHNSWFlat` for approximate search with much faster query times.
- **BM25 rebuild:** The BM25 index is rebuilt from `metadata.json` on every query. For very large metadata files (100MB+), consider caching the BM25 index in memory between requests.
- **Concurrent uploads:** FAISS index read/write is not thread-safe. For concurrent ingestion from multiple users, add a file lock around the `embed_and_store()` function.
