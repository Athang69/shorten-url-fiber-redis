# URL Shortener API

A compact, production-style URL shortener built with [Go](https://go.dev/), [Fiber](https://gofiber.io/), and [Redis](https://redis.io/). The service accepts long URLs, generates short links with optional custom aliases, enforces per-IP request quotas, and stores each redirect with a configurable expiration time.

This project is intentionally simple at the surface, but it demonstrates a complete backend workflow: request validation, anti-abuse checks, Redis persistence, TTL-based link expiry, containerized deployment, and fast redirect handling.

## Why this project stands out

- Short-link creation with optional custom slugs and automatic alias generation.
- Redis-backed storage designed for very fast reads and low-latency redirects.
- Expiring links, so short URLs do not live forever by default.
- Per-IP rate limiting to reduce abuse and demonstrate backend guardrails.
- Domain protection logic to prevent shortening the service's own domain.
- Fully containerized with Docker Compose for repeatable local setup.

## Architecture

The project is split into two small services:

1. `api` runs the Go/Fiber application.
2. `db` runs Redis and persists data through a mounted volume.

The API uses two Redis databases:

- Database `0` stores short-code to destination URL mappings.
- Database `1` stores rate-limit counters keyed by client IP.

### Request flow

1. A client posts a long URL to the API.
2. The server validates the URL format and rejects unsafe or self-referential domains.
3. If no custom alias is provided, the server generates a 6-character short ID.
4. The mapping is saved in Redis with a TTL, defaulting to 24 hours.
5. The API returns the short link and current rate-limit status.
6. When a user visits the short link, the service resolves it from Redis and redirects with a permanent redirect.

## Tech Stack

- Go 1.16
- Fiber v2
- Redis v8
- UUID generation for short-code creation
- `govalidator` for URL validation
- `godotenv` for local environment loading

## API Endpoints

### `POST /api/v1`

Creates a new shortened URL.

Request body:

```json
{
  "url": "https://example.com/some/long/path",
  "short": "myalias",
  "expiry": 24
}
```

Fields:

- `url` is required.
- `short` is optional. If omitted, the server generates a random 6-character slug.
- `expiry` is optional and is measured in hours. If omitted, it defaults to `24`.

Success response example:

```json
{
  "url": "https://example.com/some/long/path",
  "short": "http://localhost:3000/myalias",
  "expiry": 24,
  "rate_limit": 9,
  "rate_limit_reset": 30
}
```

Possible error cases include:

- `400` for invalid JSON or invalid URLs.
- `403` when a custom short code is already in use.
- `429` when the request quota for the client IP is exhausted.
- `503` when the requested domain is blocked by the service rules.

### `GET /:url`

Resolves a short URL and redirects to the stored destination.

Example:

```text
GET /myalias
```

Behavior:

- `301 Moved Permanently` when the short code exists.
- `404` when the short code is not found.
- `500` if Redis cannot be reached.

## Configuration

The API reads its configuration from environment variables:

```env
DB_ADDR="db:6379"
DB_PASS=""
APP_PORT=":3000"
DOMAIN="http://localhost:3000"
API_QUOTA=10
```

Meaning:

- `DB_ADDR` is the Redis host and port.
- `DB_PASS` is the Redis password, if one is configured.
- `APP_PORT` is the port the API listens on.
- `DOMAIN` is used when generating the public short link.
- `API_QUOTA` controls how many shorten requests a client IP can make per 30 minutes.

## Local Development

### Prerequisites

- Docker
- Docker Compose

### Run with Docker

From the repository root:

```bash
docker compose up --build
```

The API will be available at `http://localhost:3000`.

### Manual run

If you want to run the API without Compose, start Redis separately, then run the Go app from the `api` directory:

```bash
cd api
go mod download
go run .
```

Make sure the environment variables above are available before starting the service.

## Project Structure

```text
.
├── api/
│   ├── main.go
│   ├── Dockerfile
│   ├── database/
│   ├── helpers/
│   └── routes/
├── db/
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## Implementation Notes

- The shorten route validates input, enforces a rate limit, checks domain restrictions, and stores the final URL with a TTL in Redis.
- The resolve route fetches the destination URL from Redis and performs a redirect immediately, keeping the hot path fast.
- Rate limiting is stored in a separate Redis database so link mappings and quota counters remain logically isolated.
- The Docker setup keeps the application and Redis service reproducible for local development and demonstration.

## Future Improvements

- Add automated tests for validation, rate limiting, and redirect behavior.
- Introduce structured logging and metrics for observability.
- Persist click analytics for each shortened URL.
- Add authentication for private short links or workspace-specific aliases.
- Replace plain IP-based limiting with a more flexible token or user-based policy.
