# LLM Inference Gateway

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com)
[![Redis](https://img.shields.io/badge/redis-7-red.svg)](https://redis.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A production-grade, infrastructure-first API gateway and proxy layer sitting between client applications and multiple LLM backends (local Ollama models, Anthropic Claude, and OpenAI).

Built with **FastAPI**, **Redis**, and **Sentence-Transformers**, the gateway provides centralized cost-aware routing, automatic fallback resilience, dual-layer exact and semantic caching, structured JSON observability, and graceful degradation.

---

## Architecture Overview

```mermaid
flowchart TD
    Client([Client application]) -->|"POST /v1/chat"| MW["Request context middleware<br/>X-Trace-ID binding · Pydantic validation"]
    MW --> Auth["API key auth<br/>Bearer key → user_id"]
    Auth --> RL{"Sliding-window<br/>rate limit"}
    RL -->|over limit| R429[["429 + Retry-After"]]
    RL -->|allowed| Cache{"Dual-layer cache<br/>1. exact · SHA-256<br/>2. semantic · MiniLM cosine ≥ 0.92"}
    Cache -->|hit| Resp([JSON response])
    Cache -->|miss| Quota{"Daily token<br/>quota"}
    Quota -->|exhausted| R429
    Quota -->|ok| Router["Router<br/>model ownership · complexity classifier · cost strategy"]
    Router --> Chain["Fallback chain<br/>filter to registered providers · cascade on ProviderError"]
    Chain --> Ollama["Ollama<br/>llama3.2 · local"]
    Chain --> Anthropic["Anthropic<br/>claude-sonnet-5 · cloud"]
    Chain --> OpenAI["OpenAI<br/>gpt-4o · cloud"]
    Chain -->|all failed| R503[["503 all_providers_unavailable"]]
    Ollama & Anthropic & OpenAI --> Post["Charge tokens → write cache"]
    Post --> Resp
    Resp -.-> Logs[("structlog JSON<br/>trace_id · tokens · latency_ms · cache_hit · fallback_reason")]

    Redis[("Redis")] -.- RL
    Redis -.- Cache
    Redis -.- Quota

    classDef err fill:#fde2e1,stroke:#c0392b,color:#7b241c
    classDef store fill:#eaf2fb,stroke:#2e86c1,color:#1b4f72
    class R429,R503 err
    class Redis,Logs store
```

---

## Key Features

* **Dual-Layer Caching**:
  * **Exact Cache**: Deterministic SHA-256 message hashing $\rightarrow$ sub-5ms Redis lookups.
  * **Semantic Cache**: Local `all-MiniLM-L6-v2` dense embeddings $\rightarrow$ cosine similarity match ($\ge 0.92$) in ~7–15ms with zero external API costs (measured live: 8.5ms semantic hit vs. 2.5s Ollama call).
* **Intelligent Cost-First Routing**:
  * Heuristic query complexity classifier (`simple` vs `complex`).
  * Routine/simple queries route to local zero-cost Ollama models.
  * Complex reasoning queries route to cloud models (Claude / GPT-4o).
* **Automated Fallback & Resilience**:
  * Provider outages or timeouts trigger automatic fallthrough to next candidate in chain.
  * Missing cloud API keys gracefully degrade to available local providers.
* **Auth, Rate Limiting & Quotas**:
  * Bearer API keys (`API_KEYS`) identify callers; the key's user overrides any `user_id` in the body.
  * Per-user Redis sliding-window request limit and daily token quota, with `429` + `Retry-After`.
  * Fails open if Redis is unavailable.
* **Production Observability**:
  * Structured JSON logs via `structlog` with `trace_id`, `tokens_in`, `tokens_out`, `latency_ms`, `cache_hit`, and `fallback_reason`.
  * OpenTelemetry tracing integration.
* **Zero Hardcoded Secrets**:
  * Strict environment-variable-based configuration via `pydantic-settings`.

---

## Request Lifecycle

The order of checks in `POST /v1/chat`. Cache hits count against the request rate limit but cost no token quota.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Gateway (/v1/chat)
    participant R as Redis
    participant Rt as Router + FallbackChain
    participant P as Provider (Ollama / Anthropic / OpenAI)

    C->>G: POST /v1/chat (Bearer key, messages)
    G->>G: Authenticate key → user_id
    G->>R: Sliding-window hit (ratelimit:{user})
    alt over limit
        G-->>C: 429 rate_limit_exceeded + Retry-After
    end
    G->>R: Exact lookup, then semantic lookup
    alt cache hit
        G-->>C: 200 cached response (cache_hit=true)
    end
    G->>R: Check daily token quota
    alt quota exhausted
        G-->>C: 429 daily_token_quota_exceeded
    end
    G->>Rt: route(messages, model)
    loop each candidate until success
        Rt->>P: complete()
        P-->>Rt: LLMResponse or ProviderError
    end
    alt every candidate failed
        G-->>C: 503 all_providers_unavailable
    end
    G->>R: Charge tokens_in + tokens_out
    G->>R: Write exact + semantic cache entries
    G-->>C: 200 response (model_used, tokens, latency_ms)
```

Any Redis error in the limiter, quota, or cache is logged and skipped (fail open), so a Redis outage never fails a request.

---

## Project Status

| Phase | Scope | Status |
|---|---|---|
| 1 · Foundation | FastAPI, Ollama provider, health probes, structlog, Docker Compose stack | ✅ Complete |
| 2 · Routing & Fallback | Anthropic + OpenAI providers, complexity classifier, cost strategy, fallback chain | ✅ Complete |
| 3 · Caching | Redis exact cache + sentence-transformers semantic cache | ✅ Complete |
| 4 · Rate Limiting & Quotas | Bearer API keys, sliding-window limiter, daily token quota, `/admin/usage` | ✅ Complete |
| 5 · Streaming | `POST /v1/chat/stream` over SSE, sharing routing, limits, and cache | 🔜 Next |
| 6 · Observability | Prometheus `/metrics`, OTel spans, Grafana dashboards, alerts | 📋 Planned |
| 7 · Production | Postgres request logs, Celery cost attribution, `/admin/costs`, Terraform, EKS, CI/CD | 📋 Planned |

```mermaid
flowchart LR
    P1["1 · Foundation"]:::done --> P2["2 · Routing"]:::done --> P3["3 · Caching"]:::done --> P4["4 · Rate limits"]:::done --> P5["5 · Streaming"]:::next --> P6["6 · Observability"]:::todo --> P7["7 · EKS deploy"]:::todo
    classDef done fill:#d5f5e3,stroke:#1e8449,color:#145a32
    classDef next fill:#fef5e7,stroke:#d68910,color:#7e5109
    classDef todo fill:#f4f6f7,stroke:#99a3a4,stroke-dasharray: 5 5,color:#566573
```

See [docs/overview-description.md](docs/overview-description.md) for the full roadmap.

---

## Quickstart

### Prerequisites
* Docker & Docker Compose
* (Optional) `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` for cloud models

### 1. Clone and Configure
```bash
git clone https://github.com/manmeet3/inference-gateway.git
cd inference-gateway

# Copy example environment file
cp .env.example .env
```

### 2. Start the Local Stack
```bash
# Optional: export cloud keys before launching
export ANTHROPIC_API_KEY=sk-ant-...
export OPENAI_API_KEY=sk-...

docker compose up --build
```

The stack automatically:
1. Starts PostgreSQL and Redis with healthchecks.
2. Launches Ollama and pre-pulls `llama3.2` into persistent storage.
3. Boots the FastAPI application on `http://localhost:8000`.

---

## API Usage Examples

### 1. Health & Readiness
```bash
# Liveness
curl http://localhost:8000/health
# {"status":"ok"}

# Readiness (verifies Redis connection)
curl http://localhost:8000/ready
# {"status":"ready"}
```

### 2. Automatic Routing (Inference)
```bash
# Simple query -> auto-routed to local Ollama (llama3.2)
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "What is 2+2?"}],
    "user_id": "user-123"
  }'
```

### 3. Explicit Model Override
```bash
# Explicitly request GPT-4o
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello!"}],
    "user_id": "user-123"
  }'
```

### 4. Authentication, Limits & Usage
Set `API_KEYS` (JSON map of key → user_id) to require a Bearer key; leave it unset for open local dev. `docker-compose.yml` does not pass `API_KEYS` through, so under Compose set it in an override file (see [WORKING-DOC.md](WORKING-DOC.md#how-to-re-run-nothing-installed-on-the-host)).
```bash
curl -s -X POST http://localhost:8000/v1/chat \
  -H "Content-Type: application/json" -H "Authorization: Bearer sk-local-dev" \
  -d '{"messages": [{"role": "user", "content": "Hello!"}], "user_id": "ignored"}'

# Your own request-window and daily token usage
curl -s http://localhost:8000/admin/usage -H "Authorization: Bearer sk-local-dev"
```
Over the limit you get `429` with a `Retry-After` header. See [gateway/README.md](gateway/README.md) for the limit settings.

---

## Running the Tests

32 unit tests (routing, caching, auth and rate limiting) run fully in memory with no network, Redis, or model downloads:

```bash
cd gateway
pip install -r requirements-dev.txt
pytest
```

Or inside the running app container, with nothing installed on the host:

```bash
docker compose exec app sh -c "pip install -q pytest pytest-asyncio && python -m pytest tests -q"
```

---

## Known Limitations

* **Auth is off when `API_KEYS` is unset.** The request body's `user_id` is then trusted and a startup warning is logged. A production deploy that forgets the variable would run open.
* **The semantic cache ignores the requested model.** A request naming one model can be served a cached answer generated by another. The exact cache keys on the model.
* **The semantic cache is a linear scan.** Every lookup fetches all entries from Redis and compares them in Python, so it slows down as the cache grows.
* **The daily token quota can be overshot by one request.** It is checked before the call and charged after.
* **No live cloud call has been verified yet.** Anthropic and OpenAI wire formats are unit-tested only.

---

## Documentation & Directory Index

| Section | Link | Description |
|---|---|---|
| **System Overview & Roadmap** | [docs/overview-description.md](docs/overview-description.md) | 7-Phase roadmap, tech stack domain breakdown, architectural principles. |
| **Detailed Architecture** | [docs/detailed-architecture.md](docs/detailed-architecture.md) | In-depth subsystem specifications and validation runbook. |
| **Changelog & Verification** | [WORKING-DOC.md](WORKING-DOC.md) | Phase-by-phase build logs, verification history, and test logs. |
| **Gateway Application** | [gateway/README.md](gateway/README.md) | FastAPI app structure, settings, running locally. |
| **Caching Subsystem** | [gateway/app/cache/README.md](gateway/app/cache/README.md) | Exact and semantic vector caching internals and math. |
| **Routing & Fallback** | [gateway/app/routing/README.md](gateway/app/routing/README.md) | Query classifier, cost strategy, and fallback chain. |
| **Providers Layer** | [gateway/app/providers/README.md](gateway/app/providers/README.md) | Unified `LLMProvider` contracts and error taxonomy. |
| **Testing Suite** | [gateway/tests/README.md](gateway/tests/README.md) | Isolated unit testing guide and mock architectures. |

---

## License
MIT
