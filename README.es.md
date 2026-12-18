<div align="center">

# MCP LLM Bridge

**Gateway LLM cifrado autoalojado y servidor MCP que unifica 17 proveedores API/CLI, un vault SQLite con AES-256-GCM, enrutamiento sensible a la tarea y 30 herramientas MCP estáticas detrás de endpoints compatibles con OpenAI y Anthropic.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js 22+](https://img.shields.io/badge/Node.js-22%2B-green.svg)](https://nodejs.org/)
[![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://docs.docker.com/)

</div>

Leer en: [English](README.md) · [Español](README.es.md)

## Problema

Usar varios proveedores de LLM y agentes de código a la vez implica lidiar con:

- **Secretos dispersos:** Las API keys y los archivos de autenticación CLI (`auth.json`, `.credentials.json`, `oauth_creds.json`) terminan duplicados entre repositorios, shells locales y contenedores sin alcance por proyecto ni cifrado en reposo.
- **Interfaces incompatibles:** Las APIs directas, los clientes con formato OpenAI, los clientes con formato Anthropic y las suscripciones CLI locales exigen credenciales, esquemas de request y formatos de streaming distintos.
- **Sin resiliencia ni control de costos unificado:** Sin un gateway común, cada aplicación reimplementa por separado cadenas de fallback, circuit breakers, timeouts, rate limits, registro de uso y límites de tamaño.
- **Utilidades de agentes fragmentadas:** Los flujos multi-agente suelen necesitar búsqueda semántica de código, estado compartido sin conflictos y paginación de conversaciones largas junto a la generación de texto.

## Contexto

`mcp-llm-bridge` (`v0.6.0`) es un gateway LLM autoalojado y servidor MCP pensado para desarrollo local y despliegues en VPS de un solo inquilino. Funciona como capa centralizada de enrutamiento y credenciales para herramientas compatibles con OpenAI (como [OpenCode](https://github.com/anomalyco/opencode) y [GHAGGA](https://github.com/JNZader/ghagga)), clientes compatibles con Anthropic (vía `/v1/messages`) y clientes MCP stdio locales.

El repositorio incluye dos superficies de interfaz que coexisten: un shell local de operaciones integrado servido en `GET /` (gestión local de credenciales/archivos de autenticación y pruebas rápidas de generación) y un dashboard de administración en React bajo `dashboard/` (compilado en `docs/` y desplegado en GitHub Pages).

## Características

### 1. Acceso Multiprotocolo (HTTP + MCP stdio + Subcomandos CLI)

- **Generación Nativa (`POST /v1/generate`):** Soporta selección automática de proveedor, credenciales con alcance por proyecto, modo `strict`, fijación con `requireProvider` y `routingMode: "contractual"` (verifica el proveedor/modelo exacto y deshabilita todo fallback, offloading, grupos, sticky sessions y overrides del model-router).
- **Chat Compatible con OpenAI (`POST /v1/chat/completions`, `GET /v1/models`):** Completions con y sin streaming conservando el formato de respuesta de OpenAI mientras agrega metadata de resolución en `x_gateway`.
- **Anthropic Messages API (`POST /v1/messages`):** Respuestas SSE en streaming y sin streaming construidas sobre el mismo pipeline interno del router; acepta tanto `Authorization: Bearer <token>` como `x-api-key: <token>`.
- **Servidor MCP stdio (30 herramientas estáticas + plugins dinámicos):** Expone 23 herramientas core (generación, CRUD del vault, grupos, circuit breakers, uso, búsqueda de código, estado compartido CRDT, aprobaciones, LLM local y descubrimiento HF) más 7 herramientas de conversación PageIndex. Con `MCP_DYNAMIC_SERVERS=true`, carga plugins `.mcp-server.js` desde `MCP_SERVERS_DIR` (por defecto `./mcp-servers`).
- **5 Modos de Entrada CLI (`src/index.ts`):**
  - Por defecto (sin argumentos): solo MCP stdio · `--http`: MCP stdio + HTTP · `serve`: solo HTTP · `setup-claude-code`: registra `dist/index.js` como servidor MCP sin crear archivos del vault · `setup-gateway`: muestra (o escribe con `--apply`) `ANTHROPIC_BASE_URL` y `ANTHROPIC_AUTH_TOKEN` para que las herramientas CLI con formato Anthropic pasen por `/v1/messages`.

### 2. Adaptadores de Proveedores (17 por Defecto + LLM Local Opcional)

La prioridad por defecto prueba los adaptadores API antes que los adaptadores CLI, salvo que se indique un modelo/proveedor explícito, un grupo o una regla de enrutamiento.

#### Proveedores API (11)

Proveedor (`ID`, alias): modelo por defecto; se indica la variable de entorno cuando se lee alguna, y si no, la key sale del vault. Anthropic (`anthropic`): `claude-sonnet-4-20250514` · OpenAI (`openai`): `gpt-4o` · Google (`google`): `gemini-2.5-flash` · Groq (`groq`): `llama-3.3-70b-versatile` · OpenRouter (`openrouter`): `deepseek/deepseek-chat` · Cerebras (`cerebras`): `gpt-oss-120b` [`CEREBRAS_API_KEY`] · Z.AI (`zai`, alias `glm`): `glm-4.6` [`ZAI_API_KEY`] · NVIDIA NIM (`nvidia`): `meta/llama-3.3-70b-instruct` [`NVIDIA_API_KEY`] · Mistral (`mistral`): `mistral-small-latest` [`MISTRAL_API_KEY`] · SambaNova (`sambanova`): `Meta-Llama-3.3-70B-Instruct` [`SAMBANOVA_API_KEY`] · Hyperbolic (`hyperbolic`): `meta-llama/Llama-3.3-70B-Instruct` [`HYPERBOLIC_API_KEY`].

#### Proveedores CLI (6) y Backend Local Opcional

Proveedor (`ID`, alias): comando; material de autenticación. OpenCode CLI (`opencode-cli`, alias `opencode`): `opencode`; `auth.json` (vault); refresco dinámico vía `opencode models` (TTL 5 min) · Claude CLI (`claude-cli`): `claude`; `.credentials.json` (vault) · Antigravity CLI (`antigravity-cli`, alias `gemini`, `gemini-cli`): `agy`; `settings.json` + `oauth_creds.json` (vault) · Codex CLI (`codex-cli`, alias `codex`): `codex`; `auth.json` (vault) · Qwen CLI (`qwen-cli`, alias `qwen`): `qwen`; `settings.json` + `oauth_creds.json` (vault) · Copilot CLI (`copilot-cli`, alias `copilot`): `copilot`; credenciales de token (vault) · Opt-in: Local LLM (`local-llm`): HTTP (`OLLAMA_URL` / `LM_STUDIO_URL`); activo con `LOCAL_LLM_ENABLED=true`; detecta Ollama y LM Studio con fallback a cloud.

### 3. Vault de Credenciales Cifrado y Alcance por Proyecto

- **Cifrado en reposo:** Las API keys (`/v1/credentials`) y los archivos de autenticación CLI (`/v1/files`) se cifran con AES-256-GCM en SQLite (`~/.llm-gateway/vault.db`, modo WAL) usando una clave maestra de 32 bytes (`LLM_GATEWAY_MASTER_KEY` o `~/.llm-gateway/master.key` con permisos `0600`).
- **Overrides por proyecto con fallback a `_global`:** Se puede indicar `"project": "my-app"` en el cuerpo JSON o el header `X-Project: my-app` (prioridad del cuerpo); la resolución busca primero en el proyecto y luego en `_global`.
- **Materialización segura y sincronización OAuth:** Los endpoints de listado enmascaran siempre los secretos. Los adaptadores CLI materializan archivos de autenticación en directorios `HOME` temporales y los limpian en bloques `finally`. Incluye soporte de refresco/sincronización OAuth de Claude (`src/vault/claude-oauth.ts`) y rotación multi-clave (`src/vault/multi-key-manager.ts`).
- **Almacenamiento:** Todo vive en la base SQLite de `~/.llm-gateway/vault.db` (`LLM_GATEWAY_DB_PATH`). Sus 11 migraciones hacia adelante en `src/migrations/` cubren `request_logs`, `analytics`, `multi_key`, `model_sync`, `price_sync`, `groups`, `comparison` y columnas de tokens, contadores de salud e ID de correlación. Las tablas `credentials` y `files` las crea `src/vault/schema.ts`, `hf_model_cache` la maneja el cliente de HuggingFace (`src/model-discovery/hf-client.ts`) y PageIndex tiene su propia base (`src/pageindex/database.ts`). Las configuraciones de enrutamiento opcionales (`~/.llm-gateway/bridge.yaml`, `model-routing.json`) se cargan al inicio, y el catálogo de modelos gratuitos viene en `src/free-models/catalog.json` (16 proveedores, 100 modelos, `generatedAt: 2026-04-04`).

### 4. Enrutamiento, Balanceo, Resiliencia y Comparación

- **Pila de precedencia de enrutamiento:**
  1. Sticky sessions del router (`SessionManager`).
  2. Grupos de proveedores (`/v1/groups`, estrategias: `round-robin`, `random`, `failover`, `weighted`, patrón glob `modelPattern`, `stickyTTL`).
  3. `ModelRouter` (`MODEL_ROUTING_ENABLED=true`, reglas en `model-routing.json` por tipo de tarea, nivel de costo `free|cheap|standard|expensive` y feedback de calidad en ventana móvil).
  4. Offloading a LLM local (`LOCAL_LLM_ENABLED=true`, solo si `ModelRouter` está deshabilitado o no encuentra coincidencia).
  5. Resolución estándar (dueño del modelo -> preferencia de proveedor -> API antes que CLI) y Cross-Model Bridge opcional (`~/.llm-gateway/bridge.yaml` para `large-context`, `code-review`, `fast-completion`, `default`).
  6. Reordenamiento opcional por latencia (`LATENCY_ROUTING=true`, `GET /v1/latency`).
- **Resiliencia y fallbacks:** Circuit breakers por proveedor con umbrales de fallo y backoff exponencial configurables (`/v1/circuit-breaker/*`), fallback opcional a catálogo de modelos gratuitos (`FALLBACK_STRATEGY=free-models`, `FREE_MODEL_CATALOG=true`, 16 proveedores / 100 modelos en `src/free-models/catalog.json`) y cancelación por deadline HTTP vía `AbortController`.
- **Comparación lado a lado:** `POST /v1/compare` y `GET /v1/compare/history` comparan múltiples proveedores/modelos con tope opcional de gasto (`MAX_COMPARISON_COST_USD`).

### 5. Optimización de Prompts, Contexto y Salidas

- **Prompt de Tres Partes (`OPTIMIZE_MESSAGES_ENABLED=true`):** Acepta campos estructurados `system`, `context` e `instruction` en `/v1/generate`, `/v1/chat/completions` y `llm_generate`, con separación heurística automática para entradas planas `prompt`.
- **Compresión de Salida RTK (`ENABLE_OUTPUT_COMPRESSION=true`):** Aplica pases de `filter`, `group`, `truncate` y `deduplicate` sobre salidas de herramientas MCP; estadísticas expuestas en `GET /v1/compression/stats`.
- **Compresión de Contexto (`CompressorService`):** Worker en segundo plano + caché LRU con estrategias `extractive`, `structural` y `token-budget` (`src/context-compression/`).
- **Paginación de Conversaciones PageIndex:** 7 herramientas MCP estáticas (`conversation_paginate`, `conversation_get_page`, `conversation_context`, `conversation_navigate`, `conversation_info`, `conversation_find_relevant`, `conversation_check_compaction`) para navegar historiales extensos sin desbordar la ventana de contexto.

### 6. Inteligencia de Código Multi-Agente y Estado Compartido

- **Búsqueda Semántica de Código (`index_codebase`, `code_search`):** Tres modos — `keyword` (coincidencia exacta/prefijo/difusa por trigramas), `vector` (similitud de coseno sobre embeddings de 384 dimensiones con runtime local ONNX `Xenova/all-MiniLM-L6-v2` y fallback opcional a OpenAI/Voyage) e `hybrid` (Reciprocal Rank Fusion de keyword + MiniSearch BM25 + vector) — sobre 12 extensiones por defecto (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.py`, `.go`, `.rs`, `.java`, `.rb`, `.lua`) con seguimiento opcional de imports multi-hop.
- **Estado Compartido CRDT (`shared_state`):** Capa de estado libre de conflictos para múltiples agentes con `g-counter`, `lww-register` y `or-set` mediante operaciones `read`, `write`, `list`, `snapshot` y `merge`.
- **Descubrimiento y Sincronización de Catálogos:** Auto-descubrimiento opcional con metadata de HuggingFace para backends locales (`AUTO_DISCOVER_MODELS=true`, `POST /v1/admin/discover`, herramienta MCP `discover_models`, cacheado en SQLite `hf_model_cache`), más endpoints admin de sincronización de modelos y precios.

### 7. Controles de Seguridad, Observabilidad y Dashboards

- **Autenticación y Autorización:** Validación en tiempo constante de bearer token / `x-api-key` (`LLM_GATEWAY_AUTH_TOKEN`, mínimo 32 caracteres; obligatorio con `NODE_ENV=production` o `LLM_GATEWAY_AUTH_REQUIRED=true`), login admin con GitHub OAuth JWT (`/auth/github*`) y middleware opcional de API keys multi-inquilino.
- **Perfiles de Seguridad y Flujos de Aprobación:** Tres perfiles integrados (`local-dev`, `restricted`, `open`) aplicados sobre endpoints HTTP y `ListTools`/`CallTool` de MCP, además de aprobación humana explícita (`/v1/approvals/*`, `approval_list`, `approval_approve`, `approval_deny`) para herramientas destructivas en perfiles distintos de `local-dev`.
- **Endurecimiento HTTP:** Límites compilados (constantes en `src/core/constants.ts`, no variables de entorno): límite de cuerpo en streaming de 1 MB (`MAX_BODY_SIZE`) y límites de campos Zod de 512.000 caracteres por prompt (`MAX_PROMPT_LENGTH`), 256 mensajes de chat (`MAX_CHAT_MESSAGES`), 512 caracteres por identificador (`MAX_IDENTIFIER_LENGTH`) y 16.384 caracteres por secreto de credencial (`MAX_CREDENTIAL_SECRET_LENGTH`), rate limiting por IP con `TRUSTED_PROXY_IPS`, IDs de correlación (`X-Correlation-ID`) y sanitización de errores.
- **Observabilidad:** Métricas Prometheus (`/metrics`), trazas OpenTelemetry (`@opentelemetry/sdk-node`), logs estructurados con Pino, logs de requests en SQLite (`/v1/logs`), estimación de costos/precios (`/v1/cost/*`, `/v1/usage*`) y analíticas agregadas (`/v1/analytics`).
- **Dashboards Duales:** Shell local de operaciones integrado (`GET /`) y SPA admin en React 19 (`dashboard/`, 9 páginas: Overview, Providers, Usage, Groups, CircuitBreakers, Settings, WiringSprint, Login, OAuthCallback).

## Stack

Node.js 22+ y TypeScript 5.7 (ESM) · Hono 4 para el servidor HTTP · `@modelcontextprotocol/sdk` para MCP stdio · `better-sqlite3` (WAL) con Node `crypto` (AES-256-GCM) · Zod 4 · MiniSearch y `@xenova/transformers` (`all-MiniLM-L6-v2`) para búsqueda de código · `prom-client`, OpenTelemetry y Pino · React 19, Vite 8, Tailwind CSS 4, TanStack Query 5 y Recharts 3 para el dashboard admin · `pnpm` 12, `tsup`, `node:test`, Vitest 4 y Docker (179 archivos de test backend + 4 del dashboard).

## Cómo Funciona

1. **Ingreso y Compuerta de Seguridad:** Un cliente invoca HTTP (`/v1/generate`, `/v1/chat/completions`, `/v1/messages` o rutas de gestión) o MCP stdio. Los middlewares aplican límites de cuerpo/campos, rate limiting, IDs de correlación, autenticación (Bearer / `x-api-key` / JWT de GitHub OAuth), perfiles de seguridad y (para herramientas MCP destructivas) flujos de aprobación.
2. **Normalización y Optimización del Request:** Los transformadores de entrada normalizan payloads de OpenAI, Anthropic o nativos hacia `InternalLLMRequest`, dividiendo opcionalmente prompts planos en formato de tres partes (`system`/`context`/`instruction`).
3. **Planificación de Candidatos y Enrutamiento:** El `Router` resuelve los proveedores candidatos siguiendo la pila de precedencia (pin contractual o sticky session -> grupos -> `ModelRouter` -> offloading a LLM local -> resolución estándar / `bridge.yaml` -> orden por latencia), omitiendo circuit breakers abiertos.
4. **Resolución de Vault y Ejecución:** El adaptador seleccionado obtiene las credenciales del proyecto (o `_global`) desde el vault SQLite AES-256-GCM. Los adaptadores API llaman a sus SDKs/endpoints HTTP; los adaptadores CLI materializan archivos de autenticación en un `HOME` temporal, ejecutan la CLI de forma asíncrona con propagación de cancelación y limpian en `finally`.
5. **Respuesta, Compresión y Telemetría:** La respuesta sale en streaming o completa con metadata de resolución (`resolvedProvider`, `resolvedModel`, `fallbackUsed`), las salidas MCP pasan por compresión RTK opcional y se registran costos/uso, métricas Prometheus, trazas OpenTelemetry y logs en SQLite.

```mermaid
flowchart TB
  clients["Clientes: OpenCode, GHAGGA, Claude Code, curl, SDKs OpenAI/Anthropic, clientes MCP"]
  http["HTTP (Hono, 64 rutas)<br/>/v1/generate · /v1/chat/completions<br/>/v1/messages · /v1/credentials · ..."]
  mcp["MCP stdio (30 herramientas + plugins)<br/>llm_generate · vault_* · code_search<br/>shared_state · conversation_* · ..."]

  subgraph core["Núcleo de mcp-llm-bridge"]
    direction TB
    sec["Seguridad y formato<br/>Auth · Perfiles de seguridad · Aprobaciones · Rate limit · Zod"]
    orch["Orquestación<br/>Router · Grupos · ModelRouter · Bridge · Circuit breakers<br/>Offload a LLM local · Fallback a modelos gratuitos · Comparación"]
    data["Datos e inteligencia<br/>Vault SQLite AES-256-GCM · Code search (BM25 + vector ONNX)<br/>Estado CRDT · PageIndex · Compresión · Métricas, trazas, logs"]
    sec --> orch
    orch <-.-> data
  end

  api["11 proveedores API<br/>Anthropic, OpenAI, Google, Groq, OpenRouter, Cerebras,<br/>Z.AI, NVIDIA, Mistral, SambaNova, Hyperbolic"]
  cli["6 proveedores CLI + LLM local<br/>OpenCode, Claude, Antigravity, Codex, Qwen, Copilot<br/>Ollama / LM Studio (opt-in)"]

  clients --> http
  clients --> mcp
  http --> sec
  mcp --> sec
  orch --> api
  orch --> cli
```

## Inicio Rápido

> Nota: El checkout de código fuente (`main`) y la imagen Docker en GHCR corresponden a **`v0.6.0`**. El registro npm publica actualmente **`0.5.1`**.

### Desde Código Fuente (Node.js 22+, `pnpm` 12)

```bash
git clone https://github.com/JNZader/mcp-llm-bridge.git
cd mcp-llm-bridge
pnpm install

# Iniciar servidor HTTP + shell local integrado en http://localhost:3456
pnpm run serve

# O ejecutar solo modo MCP stdio
pnpm run start

# O compilar dist/index.js (también copia las migraciones SQL)
pnpm run build
```

Guardar una API key cifrada y ejecutar una generación:

```bash
curl -X POST http://localhost:3456/v1/credentials \
  -H 'Content-Type: application/json' \
  -d '{"provider":"anthropic","apiKey":"sk-ant-..."}'

curl -X POST http://localhost:3456/v1/generate \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Explain quicksort in one paragraph"}'
```

Cuando `LLM_GATEWAY_AUTH_TOKEN` (mínimo 32 caracteres) está definido, incluí `Authorization: Bearer <token>` (o `x-api-key: <token>` en clientes con formato Anthropic) en rutas protegidas. `GET /health` siempre permanece público.

### Registro en Claude Code (MCP o Gateway Anthropic)

```bash
pnpm run build

# Registrar dist/index.js compilado como servidor MCP stdio (sin efectos en el vault)
node dist/index.js setup-claude-code

# Previsualizar variables para enrutar Claude Code CLI por /v1/messages (usar --apply para aplicar)
node dist/index.js setup-gateway
```

### Docker / GHCR

Ejecutar la imagen publicada (construida por `.github/workflows/docker.yml`) o compilar localmente:

```bash
docker run -d \
  -p 3456:3456 \
  -v llm-data:/home/node/.llm-gateway \
  -e LLM_GATEWAY_PORT=3456 \
  -e LLM_GATEWAY_AUTH_TOKEN="your-min-32-char-secret-token-here" \
  -e LLM_GATEWAY_MASTER_KEY="your-64-char-hex-master-key" \
  ghcr.io/jnzader/mcp-llm-bridge:latest
```

El `Dockerfile` utiliza un build en dos etapas sobre `node:22-slim` con `pnpm@12`, ejecuta como `USER node`, compila `dashboard/` en `docs/` e instala las CLIs de OpenCode, Claude Code, Gemini CLI, Codex, Qwen y Copilot. El adaptador `antigravity-cli` ejecuta el comando `agy`, que no viene incluido en la imagen.

### Endpoints HTTP Principales y Herramientas MCP

<details>
<summary><strong>Endpoints HTTP Principales (64 rutas totales en <code>src/server/</code>)</strong></summary>

| Área | Endpoints |
|------|-----------|
| Generación y Chat | `POST /v1/generate`, `POST /v1/chat/completions`, `POST /v1/messages` |
| Descubrimiento y Metadata | `GET /v1/models`, `GET /v1/providers`, `GET /v1/latency`, `GET /v1/local/models`, `GET /v1/balancer/strategies` |
| Vault Cifrado | `GET/POST /v1/credentials`, `DELETE /v1/credentials/:id`, `GET/POST /v1/files`, `DELETE /v1/files/:id` |
| Enrutamiento y Resiliencia | `GET/POST /v1/groups`, `PUT/DELETE /v1/groups/:id`, `GET/PUT /v1/circuit-breaker/config`, `GET /v1/circuit-breaker/stats` |
| Comparación y Aprobaciones | `POST /v1/compare`, `GET /v1/compare/history`, `GET /v1/approvals`, `POST /v1/approvals/:id/approve\|deny` |
| Costo, Uso y Observabilidad | `GET /health`, `GET /metrics`, `GET /v1/usage`, `GET /v1/usage/summary`, `GET /v1/cost/estimate`, `GET /v1/cost/models`, `GET /v1/analytics`, `GET /v1/logs`, `GET /v1/compression/stats`, `GET /v1/tools/catalog`, `GET /v1/tools/search` |
| Auth y Administración | `GET /`, `GET /auth/github`, `GET /auth/github/callback`, `/v1/admin/*` (overview, proveedores, salud, sesiones, perfiles, API keys, sync de modelos/precios, descubrimiento HF, reset de circuit breaker) |

</details>

<details>
<summary><strong>Herramientas MCP Estáticas (30 en total: 23 core + 7 PageIndex)</strong></summary>

- **Generación y Descubrimiento:** `llm_generate`, `llm_models`, `local_llm_generate`, `discover_models`
- **Vault Cifrado:** `vault_store`, `vault_list`, `vault_delete`, `vault_store_file`, `vault_list_files`, `vault_delete_file`
- **Grupos, Breakers y Uso:** `list_groups`, `create_group`, `delete_group`, `configure_circuit_breaker`, `circuit_breaker_stats`, `usage_summary`, `usage_query`
- **Búsqueda de Código y Estado Multi-Agente:** `index_codebase`, `code_search`, `shared_state`
- **Aprobaciones:** `approval_list`, `approval_approve`, `approval_deny`
- **Herramientas de Conversación PageIndex:** `conversation_paginate`, `conversation_get_page`, `conversation_context`, `conversation_navigate`, `conversation_info`, `conversation_find_relevant`, `conversation_check_compaction`

Los plugins dinámicos (`.mcp-server.js` en `MCP_SERVERS_DIR` cuando `MCP_DYNAMIC_SERVERS=true`) importan `McpServerBuilder` desde el módulo del repositorio (`../src/mcp-builder/index.js`; ver [`mcp-servers/example.mcp-server.js`](mcp-servers/example.mcp-server.js)) y reciben por defecto la categoría de seguridad `read`.

Los plugins importan `McpServerBuilder` mediante una ruta relativa desde el checkout fuente, porque el paquete no exporta un subpath `mcp-builder`.

</details>

<details>
<summary><strong>Variables de Entorno Principales (ver <code>.env.example</code> para la lista completa)</strong></summary>

| Variable | Valor por Defecto | Propósito |
|----------|-------------------|-----------|
| `LLM_GATEWAY_PORT` | `3456` | Puerto del servidor HTTP |
| `LLM_GATEWAY_DB_PATH` | `~/.llm-gateway/vault.db` | Ruta del vault SQLite |
| `LLM_GATEWAY_MASTER_KEY` | autogenerada (`~/.llm-gateway/master.key`) | Clave maestra hex de 64 caracteres para AES-256-GCM |
| `LLM_GATEWAY_AUTH_TOKEN` | sin definir | Token Bearer / `x-api-key` (mínimo 32 caracteres; obligatorio en `NODE_ENV=production`) |
| `LLM_GATEWAY_AUTH_REQUIRED` | sin definir | Forzar explícitamente autenticación en `true` o `false` |
| `LLM_GATEWAY_SECURITY_PROFILE` | `local-dev` | `local-dev`, `restricted` u `open` |
| `ADMIN_TOKEN` | fallback a `LLM_GATEWAY_AUTH_TOKEN` | Token estático de administración para `/v1/admin/*` |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` / `GITHUB_OAUTH_SECRET` / `GITHUB_ALLOWED_USERS` | sin definir | Login opcional por GitHub OAuth para el dashboard |
| `MODEL_ROUTING_ENABLED` | `false` | Habilitar enrutamiento por tarea vía `model-routing.json` |
| `LOCAL_LLM_ENABLED` / `OLLAMA_URL` / `LM_STUDIO_URL` | `false` / `localhost:11434` / `localhost:1234` | Detección y offloading a LLM local |
| `AUTO_DISCOVER_MODELS` / `HF_TOKEN` | `false` / sin definir | Enriquecimiento con metadata de HuggingFace para modelos locales |
| `OPTIMIZE_MESSAGES_ENABLED` / `ENABLE_OUTPUT_COMPRESSION` | `true` / `true` | Optimización de prompt de tres partes y compresión de salida RTK |
| `MCP_DYNAMIC_SERVERS` / `MCP_SERVERS_DIR` | `false` / `./mcp-servers` | Carga dinámica de plugins `.mcp-server.js` |
| `FALLBACK_STRATEGY` / `FREE_MODEL_CATALOG` / `LATENCY_ROUTING` | sin definir | Fallback a modelos gratuitos y enrutamiento por latencia |
| `TRUSTED_PROXY_IPS` | sin definir | IPs de reverse proxy confiables para `X-Forwarded-For` / `X-Real-IP` en rate limiting |

</details>

### Scripts de Desarrollo (`package.json`)

`pnpm start` (MCP stdio), `pnpm run dev` (modo watch), `pnpm run serve` (gateway HTTP), `pnpm test` (backend, `node:test`), `pnpm run build` (`tsup`) y `pnpm run typecheck`. Dashboard (en `dashboard/`): `pnpm run dev`, `pnpm run build`, `pnpm run lint`, `pnpm test` (Vitest).

## Límites

- **Modelo de amenazas de un solo inquilino:** Pensado para uso local y despliegues propios de un solo inquilino, no para exposición SaaS multi-inquilino no confiable. Ver [`docs/audit/README.md`](docs/audit/README.md) para los hallazgos registrados de seguridad y preparación para producción (incluyendo vinculación de alcance por inquilino y comportamiento por defecto de rutas admin sin tokens configurados).
- **Módulos experimentales o incompletos:**
  - `src/acp/` (Agent Client Protocol) existe como prototipo probado y **no** está conectado a `src/index.ts` ni a ningún transporte activo.
  - `src/sandbox/` provee un runner Docker/proceso y un flag `sandbox` en perfiles de seguridad, pero el runtime no expone herramientas de ejecución sandboxeada y el helper recurre a ejecución de proceso en el host cuando Docker no está disponible.
- **Dashboards duales sin paridad completa:** El shell integrado en `GET /` cubre la gestión local de credenciales/archivos de autenticación y prompts de prueba, mientras que la app React en `dashboard/` se orienta a vistas de administración y observabilidad.
- **Alcance del contrato de API:** `/v1/chat/completions` y `/v1/messages` cubren un subconjunto práctico de compatibilidad y no la especificación completa de OpenAI/Anthropic; todavía no existe un esquema OpenAPI versionado ni suite de conformidad con SDKs oficiales.

## Enlaces

[Repositorio](https://github.com/JNZader/mcp-llm-bridge) · [Dashboard alojado](https://gateway.javierzader.com) · [Dashboard en GitHub Pages](https://jnzader.github.io/mcp-llm-bridge/) · [Imagen en GHCR](https://github.com/JNZader/mcp-llm-bridge/pkgs/container/mcp-llm-bridge) · [Workflow de CI](https://github.com/JNZader/mcp-llm-bridge/actions/workflows/ci.yml)

Documentación: [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`CHANGELOG.md`](CHANGELOG.md) · [`docs/audit/README.md`](docs/audit/README.md) · [`.env.example`](.env.example) · [`model-routing.example.json`](model-routing.example.json)

Licencia: [MIT](LICENSE)
