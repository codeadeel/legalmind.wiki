The semantic cache prevents redundant LLM calls by returning stored answers for questions that are semantically similar to ones already answered.

**File:** `backend/cache/semantic_cache.py`

---

## How It Works

The cache stores a list of `{embedding, query, result}` entries in process memory. On every query:

1. The incoming question is embedded using `text-embedding-3-small`
2. Cosine similarity is computed between the new embedding and every cached embedding
3. If the highest similarity is ≥ 0.95, the stored result is returned immediately — no hybrid search, no reranking, no LLM call
4. If no match exceeds the threshold, the full pipeline runs and the result is stored in the cache

---

## Similarity Threshold

The threshold is set at **0.95** (hardcoded in `semantic_cache.py`). This is intentionally high.

A threshold of 0.95 means the new question must be nearly identical in meaning to a cached one — paraphrases with the same intent typically score 0.93–0.97. This avoids returning a cached answer for a superficially similar but meaningfully different question (e.g., "What are the termination clauses?" vs. "What happens after termination?").

Lowering the threshold (e.g., to 0.85) increases cache hit rate but risks returning answers to the wrong question. In a legal context, this is unacceptable.

---

## Cache Capacity

The cache holds a maximum of **500 entries**. When this limit is exceeded, the oldest entry is evicted (FIFO). This prevents unbounded memory growth during long-running sessions.

For most legal use cases, 500 entries is more than sufficient — it covers the full question set of an active user session many times over.

---

## Cache Lifetime

The cache is **in-process only** — it lives in the backend container's memory. It does not persist across container restarts. This is an intentional simplicity tradeoff: no external cache service (like Redis) is needed, but the cache is cold on every startup.

---

## Response Flag

Every `/query` response includes a `from_cache` boolean:

```json
{
  "answer": "...",
  "citations": [...],
  "from_cache": true
}
```

The frontend displays a visual indicator when a result comes from cache. Cache hits are typically sub-100ms regardless of document size.

---

## When Cache is Bypassed

The cache is bypassed in two cases:

1. No cached entries exist yet (first query after startup)
2. No cached embedding exceeds the 0.95 similarity threshold for the incoming question

In both cases, the full pipeline runs and the result is added to the cache for future use.
