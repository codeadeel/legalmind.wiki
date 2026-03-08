The LegalMind backend exposes a FastAPI REST API. It is accessible directly on port `5185`, or via the nginx proxy at `/api/*` on port `5186` (used by the frontend).

Interactive API docs (Swagger UI) are available at: `http://localhost:5185/docs`

---

## Endpoints

### GET /health

Returns the service health status. Use this to check that the backend is running.

**Request:** No body required.

**Response:**
```json
{
  "status": "ok"
}
```

**Example:**
```bash
curl http://localhost:5185/health
```

---

### POST /ingest

Upload a PDF file. The backend parses, chunks, embeds, and stores it in the FAISS index.

**Request:** Multipart form upload with a single field named `file`.

**Response:**

```json
{
  "doc_id": "3f7a9c12-4e8b-4a1c-9f2d-1b2c3d4e5f6a",
  "filename": "contract.pdf",
  "chunks_stored": 42
}
```

| Field | Type | Description |
|---|---|---|
| `doc_id` | string | UUID assigned to this document. Stored in every chunk's metadata. |
| `filename` | string | The original filename of the uploaded PDF. |
| `chunks_stored` | integer | Total number of chunks written to the FAISS index. |

**Example:**
```bash
curl -X POST http://localhost:5185/ingest \
  -F "file=@/path/to/contract.pdf"
```

**Notes:**
- Only PDF files are supported
- Maximum upload size is 100MB (set in `nginx.conf` via `client_max_body_size`)
- Multiple files can be ingested — each appends to the shared FAISS index
- Ingesting the same file twice will create duplicate chunks — there is no deduplication

---

### POST /query

Ask a natural-language question. Returns an answer grounded in the ingested documents, with source citations.

**Request body (JSON):**

```json
{
  "question": "What are the termination clauses?"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `question` | string | Yes | The natural-language question to answer. |

**Response:**

```json
{
  "answer": "The agreement may be terminated by either party upon thirty (30) days written notice [SOURCE: contract.pdf, page 3]. All payment obligations under Section 5 survive termination [SOURCE: contract.pdf, page 7].",
  "citations": [
    {
      "filename": "contract.pdf",
      "page": 3,
      "chunk_index": 5
    },
    {
      "filename": "contract.pdf",
      "page": 7,
      "chunk_index": 11
    }
  ],
  "from_cache": false
}
```

| Field | Type | Description |
|---|---|---|
| `answer` | string | The generated answer with inline `[SOURCE: filename, page X]` citations. |
| `citations` | array | List of source chunks used as context. Each entry has `filename`, `page`, and `chunk_index`. |
| `from_cache` | boolean | `true` if this answer was returned from the semantic cache; `false` if the full pipeline ran. |

**Example:**
```bash
curl -X POST http://localhost:5185/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the indemnification obligations?"}'
```

**Unanswerable questions:**

If no ingested document contains relevant information, the answer will be:

```json
{
  "answer": "I don't know based on the provided documents.",
  "citations": [],
  "from_cache": false
}
```

---

## Via the nginx Proxy

When using the frontend proxy (port `5186`), prefix all paths with `/api/`:

```bash
# Health check via proxy
curl http://localhost:5186/api/health

# Ingest via proxy
curl -X POST http://localhost:5186/api/ingest \
  -F "file=@contract.pdf"

# Query via proxy
curl -X POST http://localhost:5186/api/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the payment terms?"}'
```

---

## Error Responses

FastAPI returns standard HTTP error responses:

| Status | Cause |
|---|---|
| `422 Unprocessable Entity` | Missing or invalid request body field |
| `500 Internal Server Error` | OpenAI API failure, FAISS read error, or unhandled exception |

For `500` errors, check the backend logs:
```bash
docker compose logs backend
```
