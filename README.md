# MediaHub — Infrastructure

Docker-based infrastructure for **MediaHub**, a digital asset management (DAM) app for tagging, classifying, and searching images — including facial-recognition-based grouping and filtered folder export.

This repo orchestrates the [backend](https://github.com/jordi-bird/mediahub_backend) and [frontend](https://github.com/jordi-bird/mediahub_frontend) services alongside the database and reverse proxy needed to run the full stack locally.

## Architecture

| Service | Description | Port |
|---|---|---|
| `nginx` | Reverse proxy; routes requests to backend/frontend and serves media files | `80` |
| `backend` | Django app served via Gunicorn | `8000` |
| `frontend` | React app | `3000` |
| `db` | PostgreSQL 15 | — |

A shared `media` volume lets both `backend` and `nginx` access uploaded/processed images directly.

## Prerequisites

- Docker & Docker Compose
- A `.env` file at the project root (see `.env.example` if present, or the variables required by `backend` and `db` in `docker-compose.yml`)

## Running locally

```bash
git clone https://github.com/jordi-bird/mediahub_infraestructure.git
cd mediahub_infraestructure
# clone backend/ and frontend/ into this directory, or adjust build paths in docker-compose.yml
docker-compose up --build
```

The app will be available at `http://localhost` (via nginx), with the backend directly reachable at `:8000` and frontend dev server at `:3000`.

## Related repositories

- [mediahub_backend](https://github.com/jordi-bird/mediahub_backend) — Django REST API
- [mediahub_frontend](https://github.com/jordi-bird/mediahub_frontend) — React client
