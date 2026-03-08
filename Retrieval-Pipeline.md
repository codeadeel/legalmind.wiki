The retrieval pipeline finds the most relevant document chunks for a given query. It runs as part of every `POST /query` call that misses the semantic cache.

---

## Pipeline Steps

```mermaid
flowchart LR
    Q["❓ Query"] --> VS["vector_search()"]
    Q --> BM["bm25_search()"]
    VS --> RRF["reciprocal_rank_fusion()"]
    BM --> RRF
    RRF --> RR["rerank()"]
    RR --> OUT["✅ top-5 chunks"]
```

---

## Stage 1 — Vector Search (`retrieval/vector_search.py`)

**What it does:** Finds the chunks whose meaning is most similar to the query, regardless of exact wording.

**How it works:**
1. The query is embedded using `text-embedding-3-small` (same model used at ingest time)
2. The resulting vector is L2-normalised
3. FAISS `IndexFlatIP` performs an exhaustive inner product search across all stored vectors (equivalent to cosine similarity after normalisation)
4. Returns the top `TOP_K_RETRIEVE` (default: 20) chunks with their similarity scores

**Strength:** Catches semantic matches — a query about "contract termination" finds chunks that discuss "ending the agreement" even if the exact phrase "termination" never appears.

**Limitation:** Can miss exact legal references like statute numbers, case IDs, or specific clause identifiers.

---

## Stage 2 — BM25 Keyword Search (`retrieval/bm25_search.py`)

**What it does:** Finds chunks that contain the specific words in the query, ranked by term frequency and inverse document frequency.

**How it works:**
1. Loads `metadata.json` from disk — the full text of every stored chunk
2. Tokenises all chunk texts (lowercase, whitespace split)
3. Builds a `BM25Okapi` index in-memory from the full corpus
4. Scores and ranks all chunks against the tokenised query
5. Returns up to `TOP_K_RETRIEVE` chunks with a positive BM25 score (zero-score chunks are excluded)

**Strength:** Exact keyword matching — a query containing "Section 14.3(b)" or "indemnification" will reliably surface chunks containing those exact terms.

**Limitation:** Misses paraphrases. A query about "ending the contract" won't find chunks that only use "termination."

> **Note:** The BM25 index is rebuilt from `metadata.json` on every query. This is fast for typical legal document collections (tens of thousands of chunks) and avoids the complexity of a persistent index. If you're seeing slow query times with very large collections, this is the first place to optimise.

---

## Stage 3 — Reciprocal Rank Fusion (`retrieval/hybrid.py`)

**What it does:** Merges the vector search and BM25 results into a single ranked list without requiring any tuning of relative weights.

**Algorithm (RRF):** For each chunk appearing in either list, its RRF score is:

```
score(chunk) = Σ  1 / (k + rank_in_list)    where k = 60
```

where `k = 60` (a smoothing constant that reduces the impact of lower-ranked items) and `rank_in_list` is the 0-based position of the chunk in each source list.

**Deduplication:** Chunks are identified by `{doc_id}_{chunk_index}` — if the same chunk appears in both the vector and BM25 results, it receives a combined score from both, effectively boosting it.

**Result:** A single merged list ordered by descending RRF score, capped at `TOP_K_RETRIEVE`. Chunks that appear in both lists naturally rise to the top.

**Why RRF instead of weighted combination?** Weighted combination (e.g., `0.7 * vec_score + 0.3 * bm25_score`) requires tuning the weights and is sensitive to score scale differences between the two methods. RRF uses only ranks, making it robust and parameter-free.

---

## Stage 4 — GPT Reranking (`retrieval/reranker.py`)

**What it does:** Uses GPT-4o-mini as a cross-encoder to select the genuinely most relevant chunks from the hybrid results.

**How it works:**
1. If the candidate count is already ≤ `TOP_K_RERANK`, skips reranking and returns as-is
2. Formats each chunk as a numbered passage (truncated to 400 characters for the prompt)
3. Sends a single GPT call asking it to return a JSON list of the `TOP_K_RERANK` most relevant passage indices
4. Maps the returned indices back to the full chunk objects
5. Falls back to a simple top-K slice if the GPT response is malformed

**Why a cross-encoder approach?** Vector search and BM25 both rank chunks independently of the query context — they don't consider how well a chunk actually answers the question. A cross-encoder (here, GPT reading both the query and the chunk together) can assess relevance more accurately. The result is that the top-5 chunks sent to the generation stage are genuinely the most useful ones, reducing hallucination risk.

**Output:** A list of 5 (or fewer) chunk dicts — these are the only chunks the LLM sees during answer generation.

---

## Why Three Stages?

Each stage compensates for the previous one's weaknesses:

| Stage | Catches | Misses |
|---|---|---|
| Vector search | Semantic similarity, paraphrases | Exact legal references |
| BM25 | Exact keywords, clause numbers | Synonyms, paraphrases |
| RRF fusion | The union of both | Irrelevant chunks that scored well in one method |
| GPT reranking | True relevance to the question | — (final arbiter) |
