<div align="center">

# MCP LLM Bridge

**Self-hosted encrypted LLM gateway and MCP server unifying 17 API/CLI providers, an AES-256-GCM SQLite vault, task-aware routing, and 30 static MCP tools behind OpenAI- and Anthropic-compatible endpoints.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js 22+](https://img.shields.io/badge/Node.js-22%2B-green.svg)](https://nodejs.org/)
[![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://docs.docker.com/)

</div>

Read this in: [English](README.md) · [Español](README.es.md)

## Problem

Using several LLM providers and coding agents at once means juggling:

- **Scattered secrets:** API keys and CLI auth files (`auth.json`, `.credentials.json`, `oauth_creds.json`) end up duplicated across repositories, local shells, and container configs without per-project scoping or encryption at rest.
- **Incompatible interfaces:** Direct provider APIs, OpenAI-shaped clients, Anthropic-shaped clients, and local CLI subscriptions each require different auth material, request schemas, and streaming formats.
- **No unified resilience or cost control:** Without a shared gateway, applications re-implement fallback chains, circuit breakers, timeouts, rate limits, usage tracking, and prompt/output size controls independently.
- **Fragmented agent utilities:** Multi-agent workflows often need semantic code search, conflict-free shared state, and long-conversation pagination alongside text generation.

## Context

`mcp-llm-bridge` (`v0.6.0`) is a self-hosted LLM gateway and MCP server built for local development and single-tenant VPS deployments. It serves as a centralized routing and credential layer for OpenAI-compatible tools (such as [OpenCode](https://github.com/anomalyco/opencode) and [GHAGGA](https://github.com/JNZader/ghagga)), Anthropic-compatible clients (via `/v1/messages`), and local MCP stdio clients.

The repository ships two coexisting UI surfaces: an inline local ops shell served at `GET /` (vault credentials/auth files and quick test generation) and a standalone React admin dashboard under `dashboard/` (built into `docs/` and deployed to GitHub Pages).

## Features

### 1. Multi-Protocol Access (HTTP + MCP stdio + CLI Setup)

- **Native Generation (`POST /v1/generate`):** Supports automatic provider resolution, project-scoped credentials, `strict` mode, `requireProvider` pinning, and `routingMode: "contractual"` (verifies an exact provider/model and disables all fallback, offloading, groups, sticky sessions, and model-router overrides).
- **OpenAI-Compatible Chat (`POST /v1/chat/completions`, `GET /v1/models`):** Streaming and non-streaming chat completions preserving OpenAI response structure while attaching `x_gateway` resolution metadata.
- **Anthropic Messages API (`POST /v1/messages`):** Streaming SSE and non-streaming responses built on the same internal router pipeline; accepts both `Authorization: Bearer <token>` and `x-api-key: <token>`.
- **MCP stdio Server (30 static tools + dynamic plugins):** Exposes 23 core tools (generation, vault CRUD, groups, circuit breakers, usage, code search, CRDT shared state, approvals, local LLM, HF discovery) plus 7 PageIndex conversation tools. When `MCP_DYNAMIC_SERVERS=true`, loads external `.mcp-server.js` plugins from `MCP_SERVERS_DIR` (default `./mcp-servers`).
- **5 CLI Entrypoint Modes (`src/index.ts`):**
  - Default (no args): MCP stdio only · `--http`: MCP stdio + HTTP · `serve`: HTTP only · `setup-claude-code`: registers `dist/index.js` as an MCP server without creating vault files · `setup-gateway`: prints (or writes with `--apply`) `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` so Anthropic-shaped CLI tools route through `/v1/messages`.

### 2. Provider Adapters (17 Default + Optional Local LLM)

Default priority tries API adapters before CLI adapters unless overridden by explicit model/provider selection, groups, or routing rules.

#### API Providers (11)

Provider (`ID`, aliases): default model; the env var is shown when one is read, otherwise the key comes from the vault. Anthropic (`anthropic`): `claude-sonnet-4-20250514` · OpenAI (`openai`): `gpt-4o` · Google (`google`): `gemini-2.5-flash` · Groq (`groq`): `llama-3.3-70b-versatile` · OpenRouter (`openrouter`): `deepseek/deepseek-chat` · Cerebras (`cerebras`): `gpt-oss-120b` [`CEREBRAS_API_KEY`] · Z.AI (`zai`, alias `glm`): `glm-4.6` [`ZAI_API_KEY`] · NVIDIA NIM (`nvidia`): `meta/llama-3.3-70b-instruct` [`NVIDIA_API_KEY`] · Mistral (`mistral`): `mistral-small-latest` [`MISTRAL_API_KEY`] · SambaNova (`sambanova`): `Meta-Llama-3.3-70B-Instruct` [`SAMBANOVA_API_KEY`] · Hyperbolic (`hyperbolic`): `meta-llama/Llama-3.3-70B-Instruct` [`HYPERBOLIC_API_KEY`].

#### CLI Providers (6) & Optional Local Backend

Provider (`ID`, aliases): command; auth material. OpenCode CLI (`opencode-cli`, alias `opencode`): `opencode`; `auth.json` (vault); dynamic model refresh via `opencode models` (5 min TTL) · Claude CLI (`claude-cli`): `claude`; `.credentials.json` (vault) · Antigravity CLI (`antigravity-cli`, alias `gemini`, `gemini-cli`): `agy`; `settings.json` + `oauth_creds.json` (vault) · Codex CLI (`codex-cli`, alias `codex`): `codex`; `auth.json` (vault) · Qwen CLI (`qwen-cli`, alias `qwen`): `qwen`; `settings.json` + `oauth_creds.json` (vault) · Copilot CLI (`copilot-cli`, alias `copilot`): `copilot`; token credentials (vault) · Opt-in: Local LLM (`local-llm`): HTTP (`OLLAMA_URL` / `LM_STUDIO_URL`); enabled when `LOCAL_LLM_ENABLED=true`; probes Ollama & LM Studio with cloud fallback.

### 3. Encrypted Credential Vault & Project Scoping

- **Encryption at rest:** API keys (`/v1/credentials`) and CLI auth files (`/v1/files`) are encrypted with AES-256-GCM inside SQLite (`~/.llm-gateway/vault.db`, WAL mode) using a 32-byte master key (`LLM_GATEWAY_MASTER_KEY` or `~/.llm-gateway/master.key` with mode `0600`).
- **Project overrides with `_global` fallback:** Pass `"project": "my-app"` in JSON body or `X-Project: my-app` header (body wins); resolution checks project scope first, then `_global`.
- **Safe materialization & OAuth sync:** Listing endpoints always mask secrets. CLI adapters materialize auth files into temporary `HOME` directories and remove them in `finally` blocks. Includes a Claude OAuth refresh/sync helper (`src/vault/claude-oauth.ts`) and multi-key rotation support (`src/vault/multi-key-manager.ts`).
- **Storage layout:** Everything lives in the SQLite database at `~/.llm-gateway/vault.db` (`LLM_GATEWAY_DB_PATH`). Its 11 forward migrations in `src/migrations/` cover `request_logs`, `analytics`, `multi_key`, `model_sync`, `price_sync`, `groups`, `comparison`, and token, health-counter, and correlation-ID columns. The `credentials` and `files` tables are created by `src/vault/schema.ts`, `hf_model_cache` is managed by the HuggingFace client (`src/model-discovery/hf-client.ts`), and PageIndex keeps its own database (`src/pageindex/database.ts`). Optional routing configs (`~/.llm-gateway/bridge.yaml`, `model-routing.json`) load at startup, and the free-model catalog ships as `src/free-models/catalog.json` (16 providers, 100 models, `generatedAt: 2026-04-04`).

### 4. Routing, Load Balancing, Resilience & Comparison

- **Routing precedence stack:**
  1. Router sticky sessions (`SessionManager`).
  2. Provider groups (`/v1/groups`, strategies: `round-robin`, `random`, `failover`, `weighted`, glob `modelPattern`, `stickyTTL`).
  3. `ModelRouter` (`MODEL_ROUTING_ENABLED=true`, rules in `model-routing.json` by task type, cost tier `free|cheap|standard|expensive`, and rolling quality feedback).
  4. Local LLM offloading (`LOCAL_LLM_ENABLED=true`, only when `ModelRouter` is disabled or yields no match).
  5. Standard resolution (explicit model owner -> explicit provider -> API before CLI) and optional Cross-Model Bridge (`~/.llm-gateway/bridge.yaml` for `large-context`, `code-review`, `fast-completion`, `default`).
  6. Optional latency reordering (`LATENCY_ROUTING=true`, `GET /v1/latency`).
- **Resilience & fallbacks:** Per-provider circuit breakers with configurable failure thresholds and exponential backoff (`/v1/circuit-breaker/*`), optional free-model catalog fallback (`FALLBACK_STRATEGY=free-models`, `FREE_MODEL_CATALOG=true`, 16 providers / 100 models bundled in `src/free-models/catalog.json`), and HTTP deadline cancellation via `AbortController`.
- **Side-by-side comparison:** `POST /v1/compare` and `GET /v1/compare/history` compare multiple providers/models with optional spending cap (`MAX_COMPARISON_COST_USD`).

### 5. Prompt, Context & Output Optimization

- **Three-Part Prompt (`OPTIMIZE_MESSAGES_ENABLED=true`):** Accepts structured `system`, `context`, and `instruction` fields across `/v1/generate`, `/v1/chat/completions`, and `llm_generate`, with heuristic auto-splitting for flat `prompt` inputs.
- **RTK Output Compression (`ENABLE_OUTPUT_COMPRESSION=true`):** Applies `filter`, `group`, `truncate`, and `deduplicate` passes to MCP tool outputs; stats exposed at `GET /v1/compression/stats`.
- **Context Compression (`CompressorService`):** Background worker + LRU cache supporting `extractive`, `structural`, and `token-budget` strategies (`src/context-compression/`).
- **PageIndex Conversation Pagination:** 7 static MCP tools (`conversation_paginate`, `conversation_get_page`, `conversation_context`, `conversation_navigate`, `conversation_info`, `conversation_find_relevant`, `conversation_check_compaction`) for navigating long conversations without overflowing context limits.

### 6. Multi-Agent Code Intelligence & Shared State

- **Semantic Code Search (`index_codebase`, `code_search`):** Three modes — `keyword` (exact/prefix/trigram fuzzy), `vector` (cosine similarity over 384-dim embeddings via local `Xenova/all-MiniLM-L6-v2` ONNX runtime with optional OpenAI/Voyage API fallback), and `hybrid` (Reciprocal Rank Fusion of keyword + MiniSearch BM25 + vector) — across 12 default extensions (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.py`, `.go`, `.rs`, `.java`, `.rb`, `.lua`) with optional multi-hop import following.
- **CRDT Shared State (`shared_state`):** Conflict-free multi-agent state supporting `g-counter`, `lww-register`, and `or-set` with `read`, `write`, `list`, `snapshot`, and `merge` operations.
- **Discovery & Catalog Sync:** Optional HuggingFace model auto-discovery for local backends (`AUTO_DISCOVER_MODELS=true`, `POST /v1/admin/discover`, `discover_models` MCP tool, cached in SQLite `hf_model_cache`) plus admin model-sync and price-sync endpoints.

### 7. Security Controls, Observability & Dashboards

- **Authentication & Authorization:** Constant-time bearer-token / `x-api-key` validation (`LLM_GATEWAY_AUTH_TOKEN`, min 32 chars; required when `NODE_ENV=production` or `LLM_GATEWAY_AUTH_REQUIRED=true`), GitHub OAuth JWT admin login (`/auth/github*`), and optional multi-tenant API key middleware.
- **Security Profiles & Approval Flows:** Three built-in profiles (`local-dev`, `restricted`, `open`) enforced across both HTTP endpoints and MCP `ListTools`/`CallTool`, plus human-in-the-loop approval flows (`/v1/approvals/*`, `approval_list`, `approval_approve`, `approval_deny`) for destructive tools under non-`local-dev` profiles.
- **HTTP Hardening:** Compiled-in limits (constants in `src/core/constants.ts`, not environment variables): streaming body-size cap of 1 MB (`MAX_BODY_SIZE`), and Zod field limits of 512,000 characters per prompt (`MAX_PROMPT_LENGTH`), 256 chat messages (`MAX_CHAT_MESSAGES`), 512 characters per identifier (`MAX_IDENTIFIER_LENGTH`), and 16,384 characters per credential secret (`MAX_CREDENTIAL_SECRET_LENGTH`), per-IP rate limiting with `TRUSTED_PROXY_IPS`, correlation IDs (`X-Correlation-ID`), and error sanitization.
- **Observability:** Prometheus `/metrics`, OpenTelemetry tracing (`@opentelemetry/sdk-node`), Pino structured logs, SQLite request logs (`/v1/logs`), cost estimation/pricing (`/v1/cost/*`, `/v1/usage*`), and aggregated analytics (`/v1/analytics`).
- **Dual Dashboards:** Legacy inline ops shell (`GET /`) and React 19 admin SPA (`dashboard/`, 9 pages: Overview, Providers, Usage, Groups, CircuitBreakers, Settings, WiringSprint, Login, OAuthCallback).

## Stack

Node.js 22+ and TypeScript 5.7 (ESM) · Hono 4 for the HTTP server · `@modelcontextprotocol/sdk` for MCP stdio · `better-sqlite3` (WAL) with Node `crypto` (AES-256-GCM) · Zod 4 · MiniSearch and `@xenova/transformers` (`all-MiniLM-L6-v2`) for code search · `prom-client`, OpenTelemetry, and Pino · React 19, Vite 8, Tailwind CSS 4, TanStack Query 5, and Recharts 3 for the admin dashboard · `pnpm` 12, `tsup`, `node:test`, Vitest 4, and Docker (179 backend + 4 dashboard test files).

## How It Works

1. **Ingress & Security Gate:** A client calls HTTP (`/v1/generate`, `/v1/chat/completions`, `/v1/messages`, or management routes) or MCP stdio. Middleware enforces body/field caps, rate limits, correlation IDs, authentication (Bearer / `x-api-key` / GitHub OAuth JWT), security profiles, and (for destructive MCP tools) approval flows.
2. **Request Shaping & Optimization:** Inbound transformers normalize OpenAI, Anthropic, or native payloads into `InternalLLMRequest`, optionally splitting flat prompts into three-part structure (`system`/`context`/`instruction`).
3. **Candidate Planning & Routing:** The `Router` resolves candidate providers using the precedence stack (contractual pin or sticky session -> provider groups -> `ModelRouter` -> local LLM offload -> standard resolution / `bridge.yaml` -> latency ordering), skipping open circuit breakers.
4. **Vault Resolution & Execution:** The selected adapter fetches project-scoped (or `_global`) credentials from the AES-256-GCM SQLite vault. API adapters call provider SDKs/HTTP endpoints; CLI adapters materialize auth files into a temporary `HOME`, execute the CLI asynchronously with abort propagation, and clean up in `finally`.
5. **Response, Compression & Telemetry:** Responses stream or return with resolution metadata (`resolvedProvider`, `resolvedModel`, `fallbackUsed`), MCP outputs pass through optional RTK compression, and cost/usage, Prometheus metrics, OpenTelemetry spans, and SQLite request logs are recorded.

```mermaid
flowchart TB
  clients["Clients: OpenCode, GHAGGA, Claude Code, curl, OpenAI/Anthropic SDKs, MCP clients"]
  http["HTTP (Hono, 64 routes)<br/>/v1/generate · /v1/chat/completions<br/>/v1/messages · /v1/credentials · ..."]
  mcp["MCP stdio (30 static tools + plugins)<br/>llm_generate · vault_* · code_search<br/>shared_state · conversation_* · ..."]

  subgraph core["mcp-llm-bridge core"]
    direction TB
    sec["Security and shaping<br/>Auth · Security profiles · Approvals · Rate limit · Zod"]
    orch["Orchestration<br/>Router · Groups · ModelRouter · Bridge · Circuit breakers<br/>Local LLM offload · Free-model fallback · Comparison"]
    data["Storage and intelligence<br/>AES-256-GCM SQLite vault · Code search (BM25 + ONNX vector)<br/>CRDT state · PageIndex · Compression · Metrics, tracing, logs"]
    sec --> orch
    orch <-.-> data
  end

  api["11 API providers<br/>Anthropic, OpenAI, Google, Groq, OpenRouter, Cerebras,<br/>Z.AI, NVIDIA, Mistral, SambaNova, Hyperbolic"]
  cli["6 CLI providers + local LLM<br/>OpenCode, Claude, Antigravity, Codex, Qwen, Copilot<br/>Ollama / LM Studio (opt-in)"]

  clients --> http
  clients --> mcp
  http --> sec
  mcp --> sec
  orch --> api
  orch --> cli
```

## Quick Start

> Note: Source checkout (`main`) and the GHCR Docker image ship **`v0.6.0`**. The npm registry currently hosts **`0.5.1`**.

### Local Source Checkout (Node.js 22+, `pnpm` 12)

```bash
git clone https://github.com/JNZader/mcp-llm-bridge.git
cd mcp-llm-bridge
pnpm install

# Start HTTP server + legacy inline shell on http://localhost:3456
pnpm run serve

# Or run MCP stdio mode only
pnpm run start

# Or build dist/index.js (also copies SQL migrations)
pnpm run build
```

Store an encrypted API key and run a generation call:

```bash
curl -X POST http://localhost:3456/v1/credentials \
  -H 'Content-Type: application/json' \
  -d '{"provider":"anthropic","apiKey":"sk-ant-..."}'

curl -X POST http://localhost:3456/v1/generate \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Explain quicksort in one paragraph"}'
```

When `LLM_GATEWAY_AUTH_TOKEN` (min 32 chars) is set, include `Authorization: Bearer <token>` (or `x-api-key: <token>` for Anthropic-shaped clients) on protected routes. `GET /health` always stays public.

### Register with Claude Code (MCP or Anthropic Gateway)

```bash
pnpm run build

# Register built dist/index.js as an MCP stdio server (no vault side effects)
node dist/index.js setup-claude-code

# Preview env vars to route Claude Code CLI through /v1/messages (pass --apply to write)
node dist/index.js setup-gateway
```

### Docker / GHCR

Pull the published container image (built by `.github/workflows/docker.yml`) or build locally:

```bash
docker run -d \
  -p 3456:3456 \
  -v llm-data:/home/node/.llm-gateway \
  -e LLM_GATEWAY_PORT=3456 \
  -e LLM_GATEWAY_AUTH_TOKEN="your-min-32-char-secret-token-here" \
  -e LLM_GATEWAY_MASTER_KEY="your-64-char-hex-master-key" \
  ghcr.io/jnzader/mcp-llm-bridge:latest
```

The `Dockerfile` uses a two-stage `node:22-slim` build with `pnpm@12`, runs as `USER node`, builds `dashboard/` into `docs/`, and pre-installs the OpenCode, Claude Code, Gemini CLI, Codex, Qwen, and Copilot CLIs. The `antigravity-cli` adapter runs the `agy` command, which is not included in the image.

### Core HTTP Endpoints & MCP Tools

<details>
<summary><strong>Key HTTP Endpoints (64 total routes across <code>src/server/</code>)</strong></summary>

| Area | Endpoints |
|------|-----------|
| Generation & Chat | `POST /v1/generate`, `POST /v1/chat/completions`, `POST /v1/messages` |
| Discovery & Metadata | `GET /v1/models`, `GET /v1/providers`, `GET /v1/latency`, `GET /v1/local/models`, `GET /v1/balancer/strategies` |
| Encrypted Vault | `GET/POST /v1/credentials`, `DELETE /v1/credentials/:id`, `GET/POST /v1/files`, `DELETE /v1/files/:id` |
| Routing & Resilience | `GET/POST /v1/groups`, `PUT/DELETE /v1/groups/:id`, `GET/PUT /v1/circuit-breaker/config`, `GET /v1/circuit-breaker/stats` |
| Comparison & Approvals | `POST /v1/compare`, `GET /v1/compare/history`, `GET /v1/approvals`, `POST /v1/approvals/:id/approve\|deny` |
| Cost, Usage & Observability | `GET /health`, `GET /metrics`, `GET /v1/usage`, `GET /v1/usage/summary`, `GET /v1/cost/estimate`, `GET /v1/cost/models`, `GET /v1/analytics`, `GET /v1/logs`, `GET /v1/compression/stats`, `GET /v1/tools/catalog`, `GET /v1/tools/search` |
| Auth & Admin | `GET /`, `GET /auth/github`, `GET /auth/github/callback`, `/v1/admin/*` (overview, providers, health, sessions, profiles, API keys, model/price sync, HF discovery, circuit-breaker reset) |

</details>

<details>
<summary><strong>Static MCP Tools (30 total: 23 core + 7 PageIndex)</strong></summary>

- **Generation & Discovery:** `llm_generate`, `llm_models`, `local_llm_generate`, `discover_models`
- **Encrypted Vault:** `vault_store`, `vault_list`, `vault_delete`, `vault_store_file`, `vault_list_files`, `vault_delete_file`
- **Groups, Breakers & Usage:** `list_groups`, `create_group`, `delete_group`, `configure_circuit_breaker`, `circuit_breaker_stats`, `usage_summary`, `usage_query`
- **Code Search & Multi-Agent State:** `index_codebase`, `code_search`, `shared_state`
- **Approvals:** `approval_list`, `approval_approve`, `approval_deny`
- **PageIndex Conversation Tools:** `conversation_paginate`, `conversation_get_page`, `conversation_context`, `conversation_navigate`, `conversation_info`, `conversation_find_relevant`, `conversation_check_compaction`

Dynamic plugins (`.mcp-server.js` under `MCP_SERVERS_DIR` when `MCP_DYNAMIC_SERVERS=true`) import `McpServerBuilder` from the repository module (`../src/mcp-builder/index.js`; see [`mcp-servers/example.mcp-server.js`](mcp-servers/example.mcp-server.js)) and default to the `read` security category.

Plugins import `McpServerBuilder` through a relative path from a source checkout, because the package does not export a `mcp-builder` subpath.

</details>

<details>
<summary><strong>Core Environment Variables (see <code>.env.example</code> for full list)</strong></summary>

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_GATEWAY_PORT` | `3456` | HTTP server port |
| `LLM_GATEWAY_DB_PATH` | `~/.llm-gateway/vault.db` | SQLite vault path |
| `LLM_GATEWAY_MASTER_KEY` | auto-generated (`~/.llm-gateway/master.key`) | 64-char hex AES-256-GCM master key |
| `LLM_GATEWAY_AUTH_TOKEN` | unset | Bearer / `x-api-key` token (min 32 chars; required in `NODE_ENV=production`) |
| `LLM_GATEWAY_AUTH_REQUIRED` | unset | Explicitly force auth `true` or `false` |
| `LLM_GATEWAY_SECURITY_PROFILE` | `local-dev` | `local-dev`, `restricted`, or `open` |
| `ADMIN_TOKEN` | fallback to `LLM_GATEWAY_AUTH_TOKEN` | Static admin token for `/v1/admin/*` |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` / `GITHUB_OAUTH_SECRET` / `GITHUB_ALLOWED_USERS` | unset | Optional GitHub OAuth dashboard login |
| `MODEL_ROUTING_ENABLED` | `false` | Enable `model-routing.json` task-aware routing |
| `LOCAL_LLM_ENABLED` / `OLLAMA_URL` / `LM_STUDIO_URL` | `false` / `localhost:11434` / `localhost:1234` | Local LLM detection & offload |
| `AUTO_DISCOVER_MODELS` / `HF_TOKEN` | `false` / unset | HuggingFace metadata enrichment for local models |
| `OPTIMIZE_MESSAGES_ENABLED` / `ENABLE_OUTPUT_COMPRESSION` | `true` / `true` | Three-part prompt optimization and RTK output compression |
| `MCP_DYNAMIC_SERVERS` / `MCP_SERVERS_DIR` | `false` / `./mcp-servers` | Dynamic `.mcp-server.js` plugin loading |
| `FALLBACK_STRATEGY` / `FREE_MODEL_CATALOG` / `LATENCY_ROUTING` | unset | Free-model fallback and latency-based routing |
| `TRUSTED_PROXY_IPS` | unset | Reverse-proxy IPs trusted for `X-Forwarded-For` / `X-Real-IP` rate limiting |

</details>

### Development Scripts (`package.json`)

`pnpm start` (MCP stdio), `pnpm run dev` (watch), `pnpm run serve` (HTTP gateway), `pnpm test` (backend, `node:test`), `pnpm run build` (`tsup`), and `pnpm run typecheck`. Dashboard (in `dashboard/`): `pnpm run dev`, `pnpm run build`, `pnpm run lint`, `pnpm test` (Vitest).

## Limits

- **Single-tenant threat model:** Intended for local use and self-controlled single-tenant deployments, not untrusted multi-tenant SaaS exposure. See [`docs/audit/README.md`](docs/audit/README.md) for the recorded security and production-readiness findings (including tenant-scope binding and admin auth defaults when tokens are unset).
- **Experimental / incomplete modules:**
  - `src/acp/` (Agent Client Protocol) is present as a tested prototype and is **not** wired into `src/index.ts` or any active transport.
  - `src/sandbox/` provides a Docker/process runner and a `sandbox` flag on security profiles, but no sandboxed execution tools are exposed to runtime callers and the helper falls back to host process execution when Docker is unavailable.
- **Dual dashboards without full parity:** The inline shell at `GET /` handles local credential/auth-file management and quick test prompts, while the React app in `dashboard/` focuses on admin/observability views.
- **API contract scope:** `/v1/chat/completions` and `/v1/messages` cover a practical compatibility subset rather than full OpenAI/Anthropic specifications; no versioned OpenAPI schema or official SDK conformance suite exists yet.

## Links

[Repository](https://github.com/JNZader/mcp-llm-bridge) · [Hosted dashboard](https://gateway.javierzader.com) · [GitHub Pages dashboard](https://jnzader.github.io/mcp-llm-bridge/) · [GHCR image](https://github.com/JNZader/mcp-llm-bridge/pkgs/container/mcp-llm-bridge) · [CI workflow](https://github.com/JNZader/mcp-llm-bridge/actions/workflows/ci.yml)

Docs: [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`CHANGELOG.md`](CHANGELOG.md) · [`docs/audit/README.md`](docs/audit/README.md) · [`.env.example`](.env.example) · [`model-routing.example.json`](model-routing.example.json)

License: [MIT](LICENSE)
