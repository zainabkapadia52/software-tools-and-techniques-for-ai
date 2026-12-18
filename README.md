# fastapi-elasticsearch-docker

A small document store and search service: a FastAPI **frontend** with a web page for adding and searching text, and a FastAPI **backend** that indexes documents in **Elasticsearch**. Everything runs in Docker.

```text
Browser → Frontend (FastAPI + HTML, :9567) → Backend (FastAPI, :9567) → Elasticsearch (:9200)
```

## Run the backend and Elasticsearch

```bash
cd Backend
docker compose up --build
```

This starts a single-node Elasticsearch (security disabled) and the backend API on port 9567.

| Endpoint | What it does |
|---|---|
| `GET /add/{content}` | Stores `content` as a new document and returns its id |
| `GET /search/{term}` | Full-text search over stored documents |

## Run the frontend

```bash
cd Frontend
docker build -t es-frontend .
docker run -p 8000:9567 -e BACKEND_URL=http://<backend-host>:9567 es-frontend
```

Then open http://localhost:8000.

## Configuration

| Variable | Used by | Default |
|---|---|---|
| `ES_HOST` | Backend | `http://es_container:9200` |
| `ES_INDEX` | Backend | `documents` |
| `ES_USER` / `ES_PASSWORD` | Backend | `elastic` / unset (no authentication) |
| `BACKEND_URL` | Frontend | `http://10.162.0.9:9567` |
