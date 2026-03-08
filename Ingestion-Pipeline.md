The ingestion pipeline converts a raw PDF file into searchable vector embeddings stored in FAISS. It runs when you call `POST /ingest`.

---

## Pipeline Steps

```mermaid
flowchart LR
    A["📄 PDF upload"] --> B["parse_pdf()"]
    B --> C["chunk_pages()"]
    C --> D["embed_and_store()"]
    D --> E[("faiss.index")]
    D --> F[("metadata.json")]
```

---

## Stage 1 — PDF Parsing (`ingestion/parser.py`)

**What it does:** Extracts text from every page of the PDF, page by page.

**Primary method:** `pdfplumber` — reads the PDF's internal text layer directly. Fast and accurate for digitally-created PDFs.

**OCR fallback:** If a page yields fewer than 50 characters (indicating a scanned or image-based page), the parser renders that page to a 200 DPI image and runs `pytesseract` (Tesseract OCR) to extract the text.

**Output:** A list of page dicts:

```python
[
  {"page": 1, "text": "This Agreement is entered into..."},
  {"page": 2, "text": "1. Definitions. For the purposes of..."},
  ...
]
```

Blank pages (after stripping whitespace) are excluded from the output.

---

## Stage 2 — Chunking (`ingestion/chunker.py`)

**What it does:** Splits each page's text into overlapping chunks with sentence-boundary awareness.

**Algorithm:**
1. Split the page text on sentence boundaries (`(?<=[.!?])\s+`)
2. Greedily fill a word buffer until it would exceed `CHUNK_SIZE` words
3. Flush the buffer as a chunk
4. Slide the window: carry the last `CHUNK_OVERLAP` words forward as the seed for the next chunk
5. Repeat until all sentences are consumed
6. Flush any remaining buffer as the final chunk for that page

**Why sentence boundaries?** Cutting mid-sentence makes chunks harder for the LLM to interpret and breaks context. Splitting on sentence boundaries keeps each chunk self-contained.

**Why overlap?** Legal clauses often span multiple chunks. A 51-word overlap (≈10% of 512) ensures that sentences near chunk boundaries appear in both the preceding and following chunk, so retrieval never misses a clause that straddles a boundary.

**Output:** A list of chunk dicts:

```python
[
  {
    "doc_id": "3f7a9c12-...",
    "filename": "contract.pdf",
    "page": 1,
    "chunk_index": 0,
    "text": "This Agreement is entered into as of January 1 2024..."
  },
  ...
]
```

---

## Stage 3 — Embedding and Storage (`ingestion/embedder.py`)

**What it does:** Converts chunks to vectors and writes them to the FAISS index and metadata store.

**Embedding model:** `text-embedding-3-small` via the OpenAI API. Produces 1536-dimensional vectors. Chunks are batched in groups of 100 to stay within API rate limits.

**Normalisation:** Each vector is L2-normalised before being added to FAISS. This lets FAISS's `IndexFlatIP` (inner product) compute exact cosine similarity — no approximate search, no quantisation.

**FAISS index (`faiss.index`):** `IndexFlatIP` — a flat index that stores all vectors and performs exhaustive exact search. Appropriate for collections up to ~1 million chunks. The index is read from disk on each call, updated, and written back. Stored in the `app_data` Docker volume.

**Metadata store (`metadata.json`):** A JSON array where each entry's position corresponds exactly to its FAISS vector index. Stores `doc_id`, `filename`, `page`, `chunk_index`, and `text` for every chunk. Used to retrieve the original text and citation info after a vector search.

**Multiple documents:** Each call to `/ingest` appends to the existing index and metadata file. The FAISS index grows incrementally — no need to re-index previously ingested documents when adding new ones.

---

## Storage Layout

```mermaid
graph TD
    subgraph app_data["🗄️ app_data volume → /app/data"]
        FI[("faiss.index<br>FAISS IndexFlatIP<br>1536-dim float32 vectors")]
        MJ[("metadata.json<br>JSON array<br>one entry per chunk")]
    end
    subgraph uploaded_docs["🗄️ uploaded_docs volume → /app/uploads"]
        PDF["📄 {doc_id}_{filename}.pdf<br>original uploaded files"]
    end
```

---

## Resetting the Index

To wipe all ingested documents and start fresh:

```bash
docker compose down -v
docker compose up
```

This removes both Docker volumes (`app_data` and `uploaded_docs`), clearing the FAISS index, metadata, and all uploaded PDFs.
