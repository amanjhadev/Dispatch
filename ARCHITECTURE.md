# Dispatch Architecture

Fault-tolerant background job & webhook delivery engine built from scratch in Go.

## High-Level Flow

```text
Client
  -> HTTP Server & Middleware (logging, request_id, auth, rate limit)
  -> Router
  -> Handler / Controller (validation, JSON serialization)
  -> Service Layer (business logic, idempotency)
  -> PostgreSQL (jobs, deliveries, endpoints, audit state)
  -> Worker Pool (bounded concurrency, retries, exponential backoff)
  -> Target Webhook Endpoint (HMAC-SHA256 signed POST)
```

## Core Components

- **API Server:** Accepts webhook/job creation requests, validates payloads, enforces auth & rate limits, and returns `202 Accepted` once persisted.
- **Storage (PostgreSQL):** Source of truth for job states (`pending`, `in_progress`, `delivered`, `failed`, `dead_letter`), delivery attempts, and indexes.
- **Cache & Coordination (Redis - planned):** Cache-aside reads for endpoint configs and distributed rate limiting.
- **Worker Pool:** Bounded goroutine pool pulling due jobs, signing payloads with HMAC-SHA256, enforcing timeouts, and scheduling exponential-backoff retries.
- **Observability:** Structured JSON logs with `request_id`, `/health` check, and Prometheus metrics (throughput, error rate, p95 delivery latency).
- **Lifecycle:** Graceful shutdown on `SIGINT`/`SIGTERM` (stop accepting new requests, drain in-flight jobs, close DB connections).

## Design Goals

1. **At-least-once delivery** with idempotency keys to handle retries safely.
2. **No dropped in-flight jobs** during shutdown or restarts.
3. **Measurable performance** verified with load tests (`hey`/`wrk`/`k6`) and PostgreSQL `EXPLAIN ANALYZE`.