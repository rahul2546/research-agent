# Research Agent

A first version that runs the full async job flow, with the AI agent mocked. See the
"Research Agent v1 Spec" doc for the design.

## Run

```sh
cp .env.example .env   # then set a real password in both places
docker compose up --build
curl localhost:8000/health   # {"status":"ok"}
```

The api container runs `alembic upgrade head` on start. To inspect the schema:

```sh
docker compose exec db psql -U research -d research -c '\d jobs'
```

## Status

- [x] Step 1: Compose, Postgres, `jobs` table, health check
- [ ] Step 2: job API (`POST` / `GET /research-jobs`)
- [ ] Step 3: worker loop (claim query and fencing update written by hand)
- [ ] Step 4: React frontend
- [ ] Step 5: tests and the failure-case checks
