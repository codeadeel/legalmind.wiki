# Answer Generation

Answer generation is the final stage of the query pipeline. It takes the top-5 reranked chunks and produces a cited, grounded answer using GPT-4o-mini.

**File:** `backend/generation/llm.py`

---

## How It Works

1. The reranked chunks are formatted into a numbered context block
2. A strict system prompt is prepended, instructing the model on citation format and grounding rules
3. GPT-4o-mini generates the answer at `temperature=0` (fully deterministic)
4. The response and a citation list are returned together

---

## Context Block Format

Each chunk is presented to the LLM as a numbered, labelled passage:

```
[1] File: contract.pdf, Page: 3
The agreement may be terminated by either party upon thirty (30) days written notice...

---

[2] File: contract.pdf, Page: 7
In the event of termination, all obligations under Section 5 shall survive...

---

[3] File: nda_2023.pdf, Page: 1
...
```

The model knows the source file and page number for every passage before it generates a single word of the answer.

---

## System Prompt

```
You are LegalMind, a precise document research assistant.

Rules you MUST follow:
1. Answer using ONLY information from the provided document excerpts below.
2. After every factual claim, add an inline citation in the format [SOURCE: filename, page X].
3. Only say "I don't know based on the provided documents." if the excerpts genuinely
   contain NO relevant information to answer the question.
4. Never speculate or add information not present in the excerpts.
5. Be concise and precise.

Document Excerpts:
{context}
```

**Why these rules matter:**

Rule 1 and 4 prevent hallucination — the model is explicitly forbidden from using its training knowledge. It can only draw on the passages in the context window.

Rule 2 enforces source attribution on every claim. This is the core legal requirement: every statement must be traceable to a specific document and page.

Rule 3 is calibrated carefully — "I don't know" is only the correct response when the context genuinely contains nothing relevant. The model is not instructed to be overly conservative.

Rule 5 keeps answers concise. Legal professionals need precision, not verbosity.

---

## LLM Settings

| Setting | Value | Reason |
|---|---|---|
| Model | `gpt-4o-mini` | Cost-effective, strong instruction following |
| Temperature | `0` | Fully deterministic — same question always produces the same answer |
| Streaming | Off | Simplest implementation; full response returned at once |

---

## Response Structure

The function returns:

```python
{
    "answer": "The agreement may be terminated with 30 days written notice [SOURCE: contract.pdf, page 3]. All obligations under Section 5 survive termination [SOURCE: contract.pdf, page 7].",
    "citations": [
        {"filename": "contract.pdf", "page": 3, "chunk_index": 5},
        {"filename": "contract.pdf", "page": 7, "chunk_index": 11},
        ...
    ]
}
```

`citations` contains one entry per chunk that was passed into the generation call — not just the chunks the model actually cited inline. This gives the frontend the full list of sources to display, and allows downstream verification tools to check every referenced passage.

---

## "I Don't Know" Behaviour

When the retrieved chunks do not contain enough information to answer the question, the model responds with:

> "I don't know based on the provided documents."

This is preferable to a hallucinated answer in a legal context. The behaviour is controlled entirely by the system prompt — no code-level special casing is needed. The reranking stage reduces the chance of this happening by ensuring only the most relevant chunks reach the generation stage.
