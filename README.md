# sfr-ts-express-mongodb

Minimal TypeScript Express example with a `/health` endpoint.

## Build & Run

```bash
docker compose up --build
```

## Test

```bash
curl http://localhost:3006/health
# → {"status":"ok"}
```

## Stop

```bash
docker compose down
```
