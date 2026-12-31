# Dispatch

Fault-tolerant background job & webhook delivery engine built from scratch in Go—featuring HMAC-signed payloads, idempotent queuing, exponential-backoff retries, per-target rate limiting, graceful shutdown, and full delivery observability.

## Why Not Send Webhooks Directly From the Client?

Clients (browsers, mobile apps, or short-lived services) are unreliable for outbound event delivery. A dedicated backend solves four core problems:

- **Reliability & Retries:** Clients close tabs, lose internet, or crash. Dispatch persists every job in PostgreSQL and retries failed deliveries in the background.
- **Security:** Secret keys used to sign payloads (`HMAC-SHA256`) and verify authenticity must never live on the client.
- **Rate Limiting & Control:** A centralized server prevents flooding slow or struggling target endpoints with concurrent requests.
- **Auditability:** Every delivery attempt, status code, and failure reason is recorded so users can inspect what succeeded, failed, or moved to the dead-letter queue.

## How a Single Request Flows

1. **Client submits a job (`POST /v1/jobs`):** Sends the event payload (e.g., `{"order_id": 123, "status": "paid"}`), the target webhook URL, and a unique idempotency key to prevent duplicates.
2. **Validation & Persistence:** The API server authenticates the request, validates the input, and writes the job to PostgreSQL with status `pending`.
3. **Immediate Acknowledgment (`202 Accepted`):** Instead of blocking while waiting for the target server to respond, Dispatch immediately returns `202 Accepted` with a `job_id`.
4. **Background Delivery:** A bounded Go worker pool pulls due jobs from PostgreSQL, signs the payload with `HMAC-SHA256`, and sends an HTTP `POST` to the target URL.
5. **Completion or Retry:**
  - On `2xx` success, the job is marked `delivered`.
  - On timeout or failure, Dispatch schedules an automatic retry using exponential backoff (e.g., `10s → 30s → 2m → 10m`) before eventually moving persistent failures to a dead-letter state.

## Tech Stack

- **Language:** Go
- **Database:** PostgreSQL (planned)
- **Infrastructure:** Docker & Docker Compose (planned)
- **Testing & Benchmarking:** `curl`, `hey` (planned)

## Running Locally (Current Milestone)

Requires Go 1.22+ (for method-based routing in `http.ServeMux`).

```bash
go run ./cmd/server