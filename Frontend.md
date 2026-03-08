The LegalMind frontend is a single HTML file served by nginx. There is no JavaScript framework, no build step, and no separate CSS file — everything is self-contained in `frontend/index.html`.

---

## Files

```
frontend/
├── Dockerfile       — nginx image, copies index.html into place
├── nginx.conf       — serves static files + proxies /api/* to backend
└── index.html       — the entire UI
```

---

## What the UI Does

**Upload section:**
- A file picker restricted to `.pdf` files
- An "Upload & Ingest" button that POSTs the selected file to `/api/ingest`
- A status message showing success (filename + chunk count) or error

**Query section:**
- A text input for the question
- An "Ask" button that POSTs the question to `/api/query`
- Displays the answer text with inline citations already embedded
- Shows a "Cached" badge when `from_cache: true` is returned
- Shows a loading spinner while waiting for the backend

---

## nginx Configuration (`frontend/nginx.conf`)

```nginx
server {
    listen 80;

    # Serve the single-page UI
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Proxy all /api/* calls to the FastAPI backend
    location /api/ {
        proxy_pass         http://backend:8000/;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        client_max_body_size 100m;
    }
}
```

**How the proxy works:**

```mermaid
flowchart LR
    Browser["🌐 Browser<br>:5186"] -->|"GET /"| nginx["nginx<br>(frontend container)"]
    Browser -->|"POST /api/ingest"| nginx
    Browser -->|"POST /api/query"| nginx
    nginx -->|"serve index.html"| Browser
    nginx -->|"proxy_pass → :8000/ingest"| Backend["FastAPI<br>(backend container)"]
    nginx -->|"proxy_pass → :8000/query"| Backend
```

The browser never knows the backend port — it only ever talks to port `5186`.

**`client_max_body_size 100m`** — allows PDF uploads up to 100MB. Increase this in `nginx.conf` if you need to ingest larger files, then rebuild the frontend container.

---

## How API Calls Are Made

The UI uses the browser's native `fetch` API with no additional libraries.

**Ingest:**
```javascript
const formData = new FormData();
formData.append("file", fileInput.files[0]);
const res = await fetch("/api/ingest", { method: "POST", body: formData });
const data = await res.json();
// data = { doc_id, filename, chunks_stored }
```

**Query:**
```javascript
const res = await fetch("/api/query", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: questionInput.value }),
});
const data = await res.json();
// data = { answer, citations, from_cache }
```

---

## Accessing the UI

The UI is available at `http://localhost:5186` when Docker Compose is running.

If you are running LegalMind on a remote server, replace `localhost` with the server's IP address or hostname. No additional configuration is needed — nginx listens on `0.0.0.0:80` inside the container, which Docker maps to `0.0.0.0:5186` on the host.
