## The UI shows a blank page or "cannot connect"

**Check that both containers are running:**
```bash
docker compose ps
```
Both `backend` and `frontend` should show `Up`. If either shows `Exit`, check the logs:
```bash
docker compose logs backend
docker compose logs frontend
```

**Check the correct port:** The UI is at `http://localhost:5186`, not `5185`. Port `5185` is the raw backend API.

---

## Ingest fails with "500 Internal Server Error"

**Most likely cause: invalid or missing OpenAI API key.**

Check the backend logs:
```bash
docker compose logs backend
```

Look for an `AuthenticationError` from the OpenAI client. If found, open `docker-compose.yml`, fix the `OPENAI_API_KEY` value, and restart:
```bash
docker compose restart backend
```

**Other causes:**
- The uploaded file is not a valid PDF — try a different file
- The PDF is password-protected — remove the password before uploading
- Disk space is full on the Docker volume — run `docker system df` to check

---

## Ingest succeeds but queries return "I don't know"

This usually means the question is not matching the ingested content. Try:

1. **Check chunks were stored:** The ingest response should show `chunks_stored > 0`. If it shows `0`, the PDF was empty or unparseable.
2. **Ask a more specific question:** Use exact terms that appear in the document.
3. **Check the embedding model consistency:** If you changed `EMBED_MODEL` after ingesting documents, the stored vectors and new query vectors are incompatible. Wipe volumes and re-ingest:
   ```bash
   docker compose down -v && docker compose up --build
   ```

---

## Queries are very slow (>10 seconds)

**Likely cause: BM25 rebuild on a large corpus.**

The BM25 index is rebuilt from `metadata.json` on every query. If you've ingested hundreds of documents, `metadata.json` can be large.

Quick mitigation: reduce `TOP_K_RETRIEVE` to 10 in `docker-compose.yml` — fewer scores to compute.

Longer-term fix: cache the BM25 index in process memory and invalidate it only on ingest.

**Also check:** OpenAI API latency. Use the [OpenAI status page](https://status.openai.com) to check for incidents.

---

## "FAISS index not found" or empty results on first query

The FAISS index only exists after at least one document has been ingested. Upload a PDF first, then query.

If you see this error after ingesting, check that the `app_data` volume is correctly mounted:
```bash
docker compose exec backend ls /app/data
```
You should see `faiss.index` and `metadata.json`.

---

## OCR is not working / scanned PDFs produce empty results

Verify Tesseract is installed in the backend container:
```bash
docker compose exec backend tesseract --version
```

If the command fails, rebuild the backend image:
```bash
docker compose build --no-cache backend
docker compose up -d
```

For very low-quality scans, OCR accuracy may be poor regardless of setup. Pre-processing scanned PDFs with a tool like `unpaper` before uploading can improve results.

---

## Port 5185 or 5186 is already in use

Another process on your machine is using that port. Either stop that process, or change the port mapping in `docker-compose.yml`:

```yaml
ports:
  - "8185:8000"   # change 5185 to any free port
```

Then access the UI at the new port.

---

## Resetting everything

To completely wipe all data and start fresh:

```bash
docker compose down -v
docker compose up --build
```

This removes both Docker volumes (vector index + uploaded PDFs) and rebuilds the images from scratch.
