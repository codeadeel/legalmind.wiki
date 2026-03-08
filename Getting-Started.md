This page walks you through running LegalMind for the first time.

---

## Prerequisites

| Requirement | Minimum version | Check |
|---|---|---|
| Docker | 24.x | `docker --version` |
| Docker Compose | v2 (included with Docker Desktop) | `docker compose version` |
| OpenAI API key | — | [platform.openai.com](https://platform.openai.com/api-keys) |

No Python, no Node.js, no other tools needed on the host machine — everything runs inside containers.

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/legalmind-rag.git
cd legalmind-rag
```

---

## Step 2 — Set Your OpenAI API Key

Open `docker-compose.yml` and find this line under the `backend` service environment:

```yaml
- OPENAI_API_KEY=sk-your-openai-key-here
```

Replace the placeholder with your real key. Save the file.

> **Security note:** Never commit your real API key to version control. For production use, pass the key via a `.env` file or a secrets manager rather than hardcoding it in `docker-compose.yml`.

---

## Step 3 — Build and Start

```bash
docker compose up --build
```

This will:
1. Build the backend image (installs Python deps, Tesseract OCR, Poppler)
2. Build the frontend image (copies `index.html` into nginx)
3. Start both containers

First build takes 2–4 minutes depending on your internet speed. Subsequent starts are fast.

You should see:

```
backend-1   | INFO:     Application startup complete.
backend-1   | INFO:     Uvicorn running on http://0.0.0.0:8000
```

---

## Step 4 — Open the UI

```
http://localhost:5186
```

The frontend is served by nginx on port 5186. The backend API is on port 5185 (also accessible directly if needed).

---

## Step 5 — Ingest a PDF

1. Click **Choose File** and select a PDF from your computer
2. Click **Upload & Ingest**
3. Wait for the success message — it will show how many chunks were stored

For a 20-page document you should expect 40–80 chunks depending on text density.

---

## Step 6 — Ask a Question

1. Type your question in the text box (e.g. *"What are the termination clauses?"*)
2. Click **Ask**
3. The answer appears with inline citations like `[SOURCE: contract.pdf, page 3]`

Ask the same question again — it will return instantly with a **"from cache"** indicator.

---

## Stopping and Restarting

```bash
# Stop (keeps volumes — your ingested documents are preserved)
docker compose down

# Restart (no rebuild needed)
docker compose up

# Full reset — wipes all ingested documents and the vector index
docker compose down -v
docker compose up --build
```

---

## Running in the Background

```bash
docker compose up --build -d
```

View logs:

```bash
docker compose logs -f backend
```
