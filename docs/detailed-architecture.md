# Detailed Architecture & Design Specification

## 1. System Overview & Request Flow

The LLM Inference Gateway is an enterprise-grade API gateway and proxy layer sitting between application clients and upstream LLM providers (local Ollama instances and cloud APIs like Anthropic Claude and OpenAI).

```mermaid
flowchart TD
    Client([Client]) --> MW["FastAPI app & middleware<br/>trace_id context · Pydantic validation<br/>OTel FastAPI instrumentation"]
    MW --> Auth["Auth & rate limiter · Phase 4<br/>Bearer API key · Redis sliding window"]
    Auth --> Cache{"Cache subsystem · Phase 3<br/>1. exact · SHA-256<br/>2. semantic · MiniLM cosine"}
    Cache -->|hit| Out
    Cache -->|miss| Quota["Daily token quota check · Phase 4"]
    Quota --> Router["Routing engine · Phase 2<br/>model ownership · complexity classifier · cost strategy"]
    Router --> Chain["Fallback chain<br/>candidate filter · sequential try"]
    Chain --> Providers["Upstream providers via httpx<br/>Ollama · Anthropic · OpenAI"]
    Providers --> Out["JSON response"]
    Out --> Obs["Observability<br/>structlog JSON to stdout · OTel spans"]

    Out -.-> SSE["SSE stream /v1/chat/stream<br/>Phase 5 · planned"]
    Obs -.-> Prom["Prometheus /metrics + Grafana<br/>Phase 6 · planned"]
    Obs -.-> Celery["Celery worker → PostgreSQL<br/>request logs & cost attribution<br/>Phase 7 · planned"]

    classDef planned fill:#f4f6f7,stroke:#99a3a4,stroke-dasharray: 5 5,color:#566573
    class SSE,Prom,Celery planned
```

Solid boxes are implemented; dashed boxes are planned for later phases.

---

## 2. Core Subsystems & Components

### 2.1 API & Application Lifecycle (`app/main.py`, `app/api/`)
* **Lifespan Management**:
  * On startup: Initializes async DB connection pool via SQLAlchemy, connects and pings Redis via `redis.asyncio`, configures OpenTelemetry tracer provider, and instantiates registered providers.
  * Cloud providers (`AnthropicProvider`, `OpenAIProvider`) are registered only if their respective API keys are present in the environment; `OllamaProvider` is always registered.
  * On shutdown: Gracefully closes all provider HTTP clients, disconnects Redis, and disposes of the database connection pool.
* **Context Middleware**: Binds `trace_id` (from `X-Trace-ID` header or generated UUID4) and `path` to `structlog.contextvars` for automatic injection into all downstream log lines.
* **Endpoints**:
  * `POST /v1/chat`: Main inference endpoint supporting optional `model` override, classification, routing, and fallback.
  * `POST /v1/chat/stream`: SSE streaming endpoint (Phase 5, not yet implemented; providers' `stream()` currently raises `NotImplementedError`).
  * `GET /health`: Liveness probe (returns `{"status": "ok"}`).
  * `GET /ready`: Readiness probe (verifies active Redis connectivity; returns 503 if unreachable).
  * `GET /admin/usage`: The authenticated caller's own request-window and daily token usage (requires `API_KEYS`; 403 otherwise).

### 2.2 Provider Abstraction Layer (`app/providers/`)
* **`LLMProvider` Interface (`base.py`)**: Abstract base class enforcing `complete()`, `stream()`, and `close()` methods.
* **Standardized Data Contracts**:
  * `Message(role: str, content: str)`
  * `LLMResponse(content: str, model: str, tokens_in: int, tokens_out: int, provider: str)`
  * `ProviderError(reason: str, message: str)`: Standardized error wrapper with uniform reason codes:
    * `upstream_timeout`: Provider timed out.
    * `provider_unavailable`: Network / connection failure.
    * `model_not_found`: Model ID unrecognized by upstream.
    * `upstream_error`: 4xx / 5xx HTTP response from upstream provider.
* **Implementations**:
  * `OllamaProvider` (`ollama.py`): Connects to local Ollama `/api/chat` via `httpx.AsyncClient`.
  * `AnthropicProvider` (`anthropic.py`): Invokes Anthropic `/v1/messages` using `httpx` with `x-api-key` and `anthropic-version`. Extracts top-level system messages.
  * `OpenAIProvider` (`openai.py`): Invokes OpenAI `/chat/completions` using `httpx` with `Authorization: Bearer <key>`.

### 2.3 Routing & Fallback Engine (`app/routing/`)
* **`ComplexityClassifier` (`classifier.py`)**:
  * Analyzes prompt text across all `user` messages.
  * Flags as `"complex"` if total character length >= `classifier_complex_char_threshold` (default 400 chars) OR if text contains reasoning keywords (`analyze`, `explain`, `debug`, `refactor`, `prove`, `design`, `architecture`, `optimize`, `algorithm`, `implement`, `compare`, `evaluate`, `step by step`, `write code`).
  * Otherwise flags as `"simple"`.
* **`CostStrategy` (`strategies.py`)**:
  * Maps complexity classification to ordered provider preference chains:
    * `"simple"`: `["ollama", "anthropic", "openai"]`
    * `"complex"`: `["anthropic", "openai", "ollama"]`
* **`FallbackChain` (`strategies.py`)**:
  * Iterates through candidate `(provider_name, model)` tuples.
  * Attempts execution; on `ProviderError`, logs a warning and steps to the next candidate.
  * Returns first successful `LLMResponse`, list of `providers_attempted`, and `fallback_reason`.
  * Raises `AllProvidersFailedError` if every candidate fails.
* **`Router` (`router.py`)**:
  * If `model` is specified by client: maps model to its owning provider, then falls back through `fallback_order`.
  * If `model` is omitted: classifies query complexity and obtains chain from `CostStrategy`.
  * Filters candidates down to currently registered/available providers.
  * Executes the fallback chain.

### 2.4 Caching Subsystem (`app/cache/` — Phase 3)
* **Two-Layer Architecture**:
  1. **Exact Cache (`exact.py`)**:
     * Key: SHA-256 hash of normalized `(model, messages)`.
     * Storage: Redis string with TTL.
     * Lookup latency: ~0.1ms measured live on a local Redis.
  2. **Semantic Cache (`semantic.py`)**:
     * Embedding Model: Local `sentence-transformers` (`all-MiniLM-L6-v2`) generating 384-dimensional dense vectors.
     * Similarity Metric: Cosine similarity >= `0.92` (configurable).
     * Storage: one Redis string per entry (`cache:semantic:entry:<sha256(model:prompt)>`, holding prompt, embedding and response) plus an index set (`cache:semantic:keys`). A lookup `MGET`s every indexed entry and computes cosine similarity in Python — a linear scan, pruning expired keys from the index as it goes.
     * Lookup latency: ~7–9ms measured live with a small cache (zero external network cost); grows with cache size.
     * Known issue: lookups ignore the requested `model`, so an answer from one model can be served for a request naming another.
* **Cache Manager (`manager.py`)**:
  * Orchestrates `exact -> semantic -> upstream inference`.
  * Writes successful non-cached responses to both exact and semantic stores.
  * Gracefully catches Redis errors: if Redis is unavailable, cache lookup is skipped and the request proceeds to routing.

### 2.4b Auth, Rate Limiting & Quotas (`app/api/middleware/` — Phase 4)
* **Auth (`auth.py`)**: `Authorization: Bearer <key>` is matched in constant time against `API_KEYS` (JSON map of key → user_id). The resolved identity overrides the request body's `user_id`. With `API_KEYS` unset, auth is disabled and the body `user_id` is trusted (a startup warning is logged).
* **Rate limiter (`rate_limit.py`)**: per-user sliding window (default 60 requests/minute) as a Redis sorted set (`ratelimit:{user}`), updated in one `MULTI/EXEC` pipeline. Over-limit requests are removed again so they don't extend their own lockout. Returns 429 with `Retry-After`.
* **Token quota (`rate_limit.py`)**: per-user daily budget (default 100000 tokens) in `quota:tokens:{user}:{YYYYMMDD}`, resetting at 00:00 UTC. Checked before a provider call and charged with actual `tokens_in + tokens_out` afterward, so one in-flight request can overshoot.
* **Ordering in `/v1/chat`**: authenticate → rate limit → cache lookup → (on miss) quota check → route → charge tokens → cache write. Cache hits therefore count as requests but cost no quota.
* **Degradation**: any Redis error in the limiter or quota is logged and the request proceeds (fail open).

### 2.5 Storage & Async Processing (`app/db/`, `app/workers/` — Phase 7)
* **PostgreSQL (RDS)**:
  * Persistent storage for request audits, cost ledger, token consumption per user, and latency metrics.
  * Async access via SQLAlchemy + `asyncpg` with connection pooling (`pool_size=10`, `max_overflow=20`, `pool_pre_ping=True`).
* **Celery + Redis**:
  * Offloads request log persistence and token cost calculations from the critical request path to asynchronous worker tasks (`cost_attribution.py`).

### 2.6 Observability (`app/observability/`)
* **Structured Logging (`logging.py`)**:
  * Configured via `structlog` formatting JSON lines to standard output.
  * Contextual variables bound per request: `trace_id`, `path`, `user_id`, `requested_model`.
  * Completion log emits: `event="request_complete"`, `provider`, `model_used`, `classification`, `providers_attempted`, `fallback`, `fallback_reason`, `tokens_in`, `tokens_out`, `latency_ms`, `cache_hit`.
* **Tracing (`tracing.py`)**:
  * OpenTelemetry `TracerProvider` configured with service name and optional OTLP gRPC exporter.
  * Automatic FastAPI request instrumentation.

### 2.7 Graceful Degradation

| Failure | Behaviour |
|---|---|
| Redis down (after startup) | Cache, rate limiter and token quota log a warning and are skipped; requests still succeed. `/ready` returns 503. |
| Embedder fails to load | Semantic layer disabled at startup (`semantic_embedder_init_failed`); exact cache still works. |
| Provider timeout / error | `FallbackChain` moves to the next candidate; logged with `fallback: true` and `fallback_reason`. |
| Cloud API key unset | That provider is never registered and is filtered out of every chain. |
| Every candidate fails | HTTP 503 `{"detail": {"error": "all_providers_unavailable", "message": ..., "providers_attempted": [...]}}`. |

Redis must be reachable at startup: the lifespan hook pings it and the app will not boot without it.

---

## 3. Operational Runbook & Verification

### 3.1 Local Stack Startup

```bash
# Optional: Set cloud API keys before starting
export ANTHROPIC_API_KEY=sk-ant-...
export OPENAI_API_KEY=sk-...

# Build and start all services (app, postgres, redis, ollama, ollama_init)
docker compose up --build
```

Startup sequence, enforced by healthchecks and `depends_on`:

```mermaid
flowchart LR
    PG[("postgres<br/>pg_isready")] -->|healthy| App
    RD[("redis<br/>redis-cli ping")] -->|healthy| App
    OL["ollama<br/>ollama list"] -->|healthy| Init["ollama_init<br/>pull llama3.2"]
    Init -->|exited 0| App["app<br/>uvicorn :8000"]
```

1. `postgres` & `redis` start and pass healthchecks.
2. `ollama` starts and passes CLI-based healthcheck (`ollama list`).
3. `ollama_init` pulls `llama3.2` once into persistent volume `ollama_data`.
4. `app` starts, emitting `starting` -> `db_pool_ready` -> `redis_ready` -> `cache_ready` -> `rate_limit_ready` (plus an `auth_disabled` warning when `API_KEYS` is unset).

---

### 3.2 Verification Test Suite

#### 1. Unit Tests (Isolated Mock Routing)
```bash
cd gateway
pytest
```
*Runs 32 unit tests with no network calls: 12 routing (classifier heuristics, cost strategy, fallback fall-through on `ProviderError`, router candidate filtering), 6 caching (exact/semantic hit and miss, exact priority, Redis exception shielding), and 14 auth/rate-limit (sliding window, daily quota, 401/429 responses, fail-open, `/admin/usage`).*

#### 2. Health & Readiness
```bash
# Liveness
curl -s http://localhost:8000/health
# {"status":"ok"}

# Readiness (Redis ping check)
curl -s http://localhost:8000/ready
# {"status":"ready"}
```

#### 3. Automatic Simple Query Routing (Ollama)
```bash
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What is 2+2?"}],
    "user_id": "user-123"
  }'
```
*Expected: Classified as `"simple"`, routed to `ollama` (`llama3.2`), `fallback: false`.*

#### 4. Automatic Complex Query Routing (Cloud / Fallback)
```bash
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Analyze and explain the architectural trade-offs of microservices vs monoliths."}],
    "user_id": "user-123"
  }'
```
*Expected:*
- *With `ANTHROPIC_API_KEY` set: Classified as `"complex"`, routed to `anthropic` (`claude-sonnet-5`).*
- *Without cloud keys: Chain automatically filters to registered providers and falls back gracefully to `ollama`.*

#### 5. Explicit Model Request
```bash
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello!"}],
    "user_id": "user-123"
  }'
```
*Expected: Routes directly to OpenAI provider owning `gpt-4o`.*

#### 6. Provider Outage & Fallback
```bash
# Stop Ollama container
docker compose stop ollama

# Send request
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Hello"}],
    "user_id": "user-123"
  }'
```
*Expected:*
- *With cloud keys: Falls back to next candidate in chain (`fallback: true`, `fallback_reason: "provider_unavailable"`).*
- *Without cloud keys: Returns HTTP 503 with `detail.error = "all_providers_unavailable"`.*
- *Restart Ollama:* `docker compose start ollama`