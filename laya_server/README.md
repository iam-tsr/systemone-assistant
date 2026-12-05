# Laya Server

A small FastAPI service exposing Laya's typed System 1 decisions API.

## Run locally

From this directory:

```bash
uv sync
cp .env.example .env
uv run laya-server
```

The server listens on `http://localhost:8000`.

## Configuration

Set `LAYA_API_KEY` in `.env`. Model requests require:

```http
Authorization: Bearer <LAYA_API_KEY>
```

The Laya checkpoint is loaded at startup. Set `HF_TOKEN` if Hugging Face authentication is needed.

## Endpoints

- `GET /health` — returns readiness status.
- `POST /v1/systemone` — runs typed decisions; requires the API key.

## Docker

```bash
docker build -t laya-server .
docker run --env-file .env -p 8000:8000 laya-server
```
