LegalMind is built around a classic RAG (Retrieval-Augmented Generation) pattern, with a hybrid retrieval layer and a GPT-based reranker. The entire system runs in two Docker containers.

---

## Component Diagram

```mermaid
graph TD
    Browser["🌐 Browser<br>http://localhost:5186<br>index.html"]

    subgraph frontend["frontend container (port 5186)"]
        nginx["nginx<br>/ → serve index.html<br>/api/* → proxy_pass backend:8000"]
    end

    subgraph backend["backend container (port 8000)"]
        FastAPI["FastAPI"]
        Ingest["Ingestion Pipeline<br>parser → chunker → embedder"]
        Cache["Semantic Cache<br>(check)"]
        Hybrid["Hybrid Search"]
        FAISS["FAISS<br>vector search"]
        BM25["BM25<br>keyword search"]
        RRF["RRF Merge"]
        Rerank["GPT Rerank"]
        Generate["Generate Answer"]
        SetCache["Store in Cache"]
        FAISS_file[("faiss.index")]
        Meta_file[("metadata.json")]
    end

    OpenAI["☁️ OpenAI API<br>text-embedding-3-small<br>gpt-4o-mini"]

    Browser -->|HTTP| nginx
    nginx -->|HTTP internal| FastAPI
    FastAPI -->|POST /ingest| Ingest
    Ingest --> FAISS_file
    Ingest --> Meta_file
    FastAPI -->|POST /query| Cache
    Cache -->|cache miss| Hybrid
    Hybrid --> FAISS
    Hybrid --> BM25
    FAISS --> RRF
    BM25 --> RRF
    RRF --> Rerank
    Rerank --> Generate
    Generate --> SetCache
    backend <-->|embeddings + generation| OpenAI
```

---

## Data Flow — Ingest

```mermaid
flowchart TD
    A["📄 PDF file upload"] --> B["parse_pdf()<br>pdfplumber extracts text per page<br>pytesseract OCR fallback for scanned pages"]
    B --> C["chunk_pages()<br>sentence-boundary-aware sliding window<br>512 words per chunk · 51-word overlap"]
    C --> D["embed_and_store()<br>OpenAI text-embedding-3-small → 1536-dim vectors<br>L2-normalise → FAISS IndexFlatIP"]
    D --> E[("faiss.index<br>persisted to app_data volume")]
    D --> F[("metadata.json<br>chunk text · doc_id · filename · page")]
```

## Data Flow — Query

```mermaid
flowchart TD
    A["❓ User question"] --> B["get_cached()<br>embed question → cosine similarity vs cache"]
    B -->|"similarity ≥ 0.95"| Z["⚡ Return cached answer instantly"]
    B -->|"cache miss"| C["hybrid_search()"]
    C --> D["vector_search()<br>embed question → FAISS top-20<br>by cosine similarity"]
    C --> E["bm25_search()<br>tokenise → BM25Okapi scores<br>from metadata.json"]
    D --> F["reciprocal_rank_fusion()<br>merge both lists<br>deduplicate by chunk ID"]
    E --> F
    F --> G["rerank()<br>GPT-4o-mini selects<br>top-5 most relevant chunks"]
    G --> H["generate_answer()<br>GPT-4o-mini with<br>citation-mandate system prompt"]
    H --> I["set_cached()<br>store embedding + result<br>in memory cache"]
    I --> J["✅ answer · citations · from_cache: false"]
```

---

## Design Decisions

**Why FAISS instead of a separate vector DB?**
FAISS runs in-process inside the backend container — no additional service, no network call, no extra configuration. The index is persisted to disk via a Docker volume so it survives restarts. For the scale of legal document collections this system targets, FAISS performs well without any dedicated infrastructure.

**Why GPT reranking instead of Cohere?**
Using GPT-4o-mini for reranking removes the need for a second paid API account. The model is prompted to select the top-K most relevant passage indices from the hybrid search results, returning a JSON list. This is cheaper than a dedicated cross-encoder API for low-to-moderate query volumes.

**Why hybrid search (vector + BM25)?**
Legal documents contain very specific terminology — case numbers, statute references, clause identifiers — that semantic vector search can miss if the exact phrasing differs. BM25 catches exact keyword matches. RRF merging combines both signals without requiring any tuning of relative weights.

**Why in-process semantic cache instead of Redis?**
The cache lives in the Python process memory (a list of `{embedding, result}` dicts) capped at 500 entries. This avoids an extra container while still delivering sub-second responses for repeated or similar queries within a session. The tradeoff is that the cache resets on container restart.
