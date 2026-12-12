# Routing & Fallback Subsystem

The routing subsystem inspects incoming requests, determines optimal provider and model assignments based on cost and query complexity, and executes requests through a resilient fallback chain.

---

## Routing Decision Flow

```mermaid
flowchart TD
    Req["POST /v1/chat"] --> Q{"model in<br/>request body?"}
    Q -->|yes| Owner["Map model to owner<br/>gpt-4o → openai<br/>claude-sonnet-5 → anthropic<br/>anything else → ollama"]
    Owner --> Order["Owner first, then fallback order<br/>ollama → anthropic → openai"]
    Q -->|no| Clf{"ComplexityClassifier<br/>≥ 400 chars or<br/>reasoning keyword?"}
    Clf -->|no| Simple["simple chain<br/>ollama → anthropic → openai"]
    Clf -->|yes| Complex["complex chain<br/>anthropic → openai → ollama"]
    Order --> Filter
    Simple --> Filter
    Complex --> Filter["Filter to registered providers<br/>cloud providers absent without an API key"]
    Filter --> Try["FallbackChain: try next candidate"]
    Try -->|success| Done(["LLMResponse + providers_attempted + fallback_reason"])
    Try -->|ProviderError| More{"candidates<br/>left?"}
    More -->|yes| Try
    More -->|no| Fail[["AllProvidersFailedError → HTTP 503"]]
```

---

## 1. Complexity Classifier (`classifier.py`)

The classifier uses lightweight heuristics to assign a `"simple"` or `"complex"` classification:

* **Character Length**: If total user prompt length $\ge \text{threshold}$ (default: 400 characters, configurable via `CLASSIFIER_COMPLEX_CHAR_THRESHOLD`).
* **Reasoning Keywords**: If prompt contains intent signals:
  `analyze`, `explain`, `debug`, `refactor`, `prove`, `design`, `architecture`, `optimize`, `algorithm`, `implement`, `compare`, `evaluate`, `step by step`, `write code`.
* **Classification Output**: `"complex"` if length or keyword match; otherwise `"simple"`.

---

## 2. Cost Strategy (`strategies.py`)

Maps query complexity to prioritized provider candidate chains:

* **`simple` Chain**: `["ollama", "anthropic", "openai"]` (prioritizes zero-cost local inference).
* **`complex` Chain**: `["anthropic", "openai", "ollama"]` (prioritizes capable cloud reasoning models).

---

## 3. Fallback Chain (`strategies.py`)

* **Execution**: Steps sequentially through candidate `(provider_name, model)` pairs.
* **Error Interception**: Catches `ProviderError` (e.g. `upstream_timeout`, `provider_unavailable`, `model_not_found`, `upstream_error`), records the failure reason, and immediately tries the next candidate.
* **Failure Handling**: If all candidates fail, raises `AllProvidersFailedError`, which the API layer translates into an HTTP 503 response.

---

## 4. Router (`router.py`)

* **Model Ownership**: Directs explicit model requests (e.g., `model: "gpt-4o"`) directly to the owning provider, maintaining the canonical fallback sequence for outages.
* **Graceful Degradation**: Dynamically filters candidate chains against currently registered providers (e.g., if cloud API keys are not supplied in the environment, cloud candidates are omitted seamlessly).
