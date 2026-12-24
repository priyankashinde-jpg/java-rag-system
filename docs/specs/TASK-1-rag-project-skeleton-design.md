# RAG project skeleton with CLAUDE.md, skills and custom tools

## Summary for product

**What the customer can do**
- The customer here is the development team building the RAG capstone. They get a ready-to-run starting project that every later RAG story builds on, with the same tools, versions and rules.
- A developer can start the local database with one command, run the app, and see that it reports healthy.
- A developer can run the full test suite on a fresh copy without installing a database and without an AI service key.
- A developer working with Claude can ask it to check the vector database, search the stored document pieces, and confirm which AI models are configured. Claude answers by using three built-in tools.
- Claude follows written project rules and three reusable skills: code review, pull request descriptions, and writing new service specifications.

**What they'll see**
- A setup guide covering prerequisites, how to fill in the private settings file, how to start the database, and how to run and test the app.
- A project rules file for Claude that lists the versions, commands, where each part of the system lives, the document-splitting defaults, and the rule that the AI service is only ever reached through the shared AI library. Smaller rules files sit next to the parts that have extra rules of their own.
- Eight short specifications, one per future part of the system: reading documents, splitting them, turning text into searchable form, storing it, preparing the question, finding relevant pieces, assembling them, and writing the answer.
- A health check that says "up" when the app and its database are running, and nothing more.

**Rules and limits**
- No keys or passwords live in the project. They come from each developer's own private settings, which are never shared.
- The app won't start without the AI service key. The database won't start without its passwords.
- The Claude tools are off unless a developer switches them on. When on, they need a private access code and only answer on the developer's own machine. They only read and never change anything.
- The tools never show full document text, only the first 200 characters of a match. Their activity is recorded without any document or question text.
- Documents are split into pieces of about 512 units with 50 units of overlap. A search returns at most 5 pieces, and only ones that are at least 75% similar. All of these are settings, not fixed values.

**Not included**
- Uploading documents, asking questions, or any screen. Those come in later stories.
- Logins, user accounts, or running the whole system as one bundle (a later story).

**Decisions that affect the product**
- The project uses the newest supported versions of its building blocks rather than the older ones the ticket named. The language version matches what is installed on this machine today.
- Claude's tools live inside the app itself, so they only work while the app is running with the tools switched on.
- Google's Gemini is used both to write answers and to make text searchable. The searchable form uses a compact size, which keeps the database small and fast.
- The full tests run without a database today. One extra test, against a real database, runs automatically once Docker is installed.

## Context

`java-rag-system` is a new repository (README only) for the Java RAG capstone: ingest documents, retrieve from PGVector, and answer with Gemini, with citations. TASK-1 gives every later story (TASK-2 ingestion, TASK-3 query, TASK-4 document API, observability and Compose deployment, TASK-5 evaluation) one stack, one set of Claude rules and one set of Claude tools to build on. It implements none of the eight RAG services.

Constraints:
- **Gemini for chat and embeddings, always through Spring AI.** Anthropic has no embeddings API. No code calls the Gemini API directly.
- **No secrets in committed files**, CLAUDE.md included. `.env` files are git-ignored.
- **The developer machine today has Java 21 only.** There is no Java 25, Python, Node.js or Docker, and Maven runs only through the wrapper. `./mvnw test` must therefore pass with no Docker, database or API key (AC1).
- **The org stack guide `backend/java/springboot` applies** (SPRING-01..13), except where the decisions below record an approved override.

## Repos

| Order | Repo | What changes | Stack |
|---|---|---|---|
| 1 | java-rag-system | New Spring Boot app, Flyway schema, docker-compose (PGVector), CLAUDE.md hierarchy, `.claude/skills/`, in-app MCP tools and `.mcp.json`, eight service specs, README. Carries this design and the plan. | `.` → Spring Boot |

`jeavio-agentic-sdlc-main` is untouched. It holds the pipeline tooling and an unrelated student-management app.

## Decisions made during design

| # | Decision | Chosen | Why / note |
|---|---|---|---|
| D1 | Scope | java-rag-system only | Human-accepted scope check. |
| D2 | Stack | `backend/java/springboot` at `.` | Human-chosen (Java, then Spring Boot). |
| D3 | Versions | Spring Boot 4.2.1, Spring AI 2.1.1 BOM, Java 21, Maven wrapper | Human choice. **Overrides SPRING-01's Java 25** for this repo (only Java 21 is installed) and the ticket's "Spring Boot 3". Moving to Java 25 later needs no code change. The exact patch versions are rechecked against advisories at planning (OSS-01..05). |
| D4 | Claude tools | MCP endpoint `/mcp` inside the app (Spring AI MCP server, webmvc) | Human choice B, over a separate stdio Java server (A) and Python scripts (C). |
| D5 | Tool access | Profile `mcp-tools` only, bound to 127.0.0.1, `Authorization: Bearer ${RAG_MCP_TOKEN}` (≥ 32 chars, constant-time compare, startup fails without it under the profile) | Meets API-27 (auth on diagnostic routes) without a user login. Human-accepted. |
| D6 | Models | Chat `gemini-2.5-flash`; embeddings `gemini-embedding-001` at 768 dimensions, through the Spring AI google-genai starters | 768 stays under pgvector HNSW's 2000-dimension limit and keeps storage small. |
| D7 | Schema | Flyway V1 creates `vector_store`; Spring AI's `initialize-schema` is off; `ddl-auto: validate` | SPRING-10. |
| D8 | Local database | docker-compose with one `pgvector/pgvector` service (pinned tag, 127.0.0.1, healthcheck, named volume) and a non-superuser `rag_app` login; passwords from `.env` | DATA-28/31/40. Putting the app into Compose is TASK-4. |
| D9 | Actuator | `health` only, `show-details: never`; every other endpoint is off | SPRING-08 (declared here), API-27. |
| D10 | Test strategy | `./mvnw test` uses a `test` profile with no DB, Flyway or vector store and mocked models. One Testcontainers test self-skips without Docker. | AC1 on a machine with no Docker. |
| D11 | Baseline web plumbing | Request-ID filter, JSON logs, and one `@RestControllerAdvice` for 404/405/500 in the org envelope | SPRING-06/07. Later stories reuse them. |
| D12 | Service spec files | `docs/specs/<service>-spec.md` (8 files), 7 parts each | Kept apart from the pipeline's `TASK-*-design.md` in the same folder. |
| D13 | `[design decision]` convention rules | None apply | The ticket adds no endpoint, ingestion path, retrieval API or stored sensitive data. RAG-04/06–13/21/22 and DATA-03 are deferred to TASK-2 and TASK-3. |

## Architecture

One Spring Boot application at the repository root, packaged by feature under `com.jeavio.rag`:

```
java-rag-system/
├── pom.xml · mvnw · mvnw.cmd · .mvn/
├── docker-compose.yml · docker/initdb/01-create-app-login.sh
├── .env.example · .gitignore · .gitattributes · .mcp.json
├── CLAUDE.md · README.md
├── .claude/skills/{java-review,pr-description,spec-writer}/SKILL.md
├── docs/specs/<service>-spec.md ×8 · docs/specs/TASK-1-rag-project-skeleton-design.md
└── src/
    ├── main/java/com/jeavio/rag/
    │   ├── RagApplication.java
    │   ├── config/        RagProperties, McpToolsProperties, SecurityConfig, model/vector store wiring
    │   ├── web/           RequestIdFilter (MDC + X-Request-Id)
    │   ├── error/         error types + GlobalExceptionHandler (org envelope)
    │   ├── tools/         RAG MCP tools (profile mcp-tools)
    │   ├── document/      package-info + CLAUDE.md   (DocumentLoader, TASK-2)
    │   ├── chunking/      package-info               (Chunking, TASK-2)
    │   ├── embedding/     package-info + CLAUDE.md   (Embedding, TASK-2)
    │   ├── vectorstore/   package-info + CLAUDE.md   (VectorStore, TASK-2)
    │   ├── query/         package-info               (QueryEmbedding, TASK-3)
    │   ├── retrieval/     package-info               (Retrieval, TASK-3)
    │   ├── context/       package-info               (ContextBuilder, TASK-3)
    │   └── generation/    package-info + CLAUDE.md   (Generation, TASK-3)
    ├── main/resources/application.yml · application-mcp-tools.yml · db/migration/V1__create_vector_store.sql
    └── test/java/com/jeavio/rag/ (mirrors main) · test/resources/application-test.yml
```

At runtime the app talks to PGVector over JDBC as `rag_app`, and to Gemini only through Spring AI's `ChatModel`/`EmbeddingModel` beans. With the `mcp-tools` profile on, Claude Code connects to `/mcp` over streamable HTTP and calls three read-only tools.

## Components

- **Build (`pom.xml`, Maven wrapper).**
  - Parent: Spring Boot 4.2.1. Imports the Spring AI 2.1.1 BOM. `java.version` 21.
  - Direct dependencies:
    - Spring Boot: web, actuator, validation, security, data-jpa.
    - Database: Flyway core plus its PostgreSQL module, the PostgreSQL driver.
    - Spring AI: `spring-ai-starter-model-google-genai`, `spring-ai-starter-model-google-genai-embedding`, `spring-ai-starter-vector-store-pgvector`, `spring-ai-tika-document-reader`, `spring-ai-starter-mcp-server-webmvc`.
    - Test: spring-boot-starter-test, spring-security-test, Testcontainers (junit-jupiter, postgresql).
  - Versions come only from the BOMs (SPRING-11). Every license must be in OSS-16. Spotless with google-java-format (SPRING-13).
- **`RagApplication`.** The entry point.
- **`config/RagProperties`.** A `@Validated @ConfigurationProperties("rag")` record:
  - `chunking.size` (512, positive), `chunking.overlap` (50, ≥ 0 and < size)
  - `retrieval.topK` (5, 1–50), `retrieval.similarityThreshold` (0.75, 0–1)
  - `embedding.dimensions` (768, positive)

  Model names stay in Spring AI's own properties.
- **`config/McpToolsProperties`.** A `@Validated` record for `rag.mcp.token` (bound from `RAG_MCP_TOKEN`, not blank, ≥ 32 chars). Bound only under the `mcp-tools` profile.
- **`config/SecurityConfig`.** One `SecurityFilterChain`, stateless, with no form login or session:
  - `/actuator/health` is permitted.
  - Under `mcp-tools`, `/mcp/**` requires a bearer token. It's checked by a small filter that compares it with `MessageDigest.isEqual` and grants `ROLE_TOOLS_ADMIN`.
  - Everything else is denied.
  - Unauthenticated requests get 401 in the org error envelope.
- **`web/RequestIdFilter`.** Takes `X-Request-Id` when it's a valid value, otherwise generates a UUID. Puts it in MDC and on the response header. JSON console logs use Spring Boot structured logging (SPRING-07).
- **`error/`.** Error types plus one `@RestControllerAdvice` that maps 404, 405, malformed requests and unexpected errors to the org envelope (`api-conventions.md`). It never returns a stack trace (`server.error.include-stacktrace: never`, SPRING-06).
- **`tools/` (only under `mcp-tools`).** Spring AI `@McpTool`/`@Tool`-annotated service methods (the exact annotation follows Spring AI 2.1's MCP server docs):
  - `checkPgvector()`
  - `queryVectors(text, topK, documentId)`
  - `getEmbeddingModelInfo()`

  Database reads go through a `JdbcClient` with bound parameters, in `@Transactional(readOnly = true)`. `queryVectors` uses Spring AI's `VectorStore.similaritySearch` (with a `documentId` filter expression when given), which embeds through the configured `EmbeddingModel`. Each call logs the tool name, latency in ms and result count at INFO.
- **`db/migration/V1__create_vector_store.sql`.**
  - `CREATE EXTENSION IF NOT EXISTS vector;`
  - The `vector_store` table: `id uuid primary key default gen_random_uuid()`, `content text not null`, `metadata jsonb not null default '{}'`, `embedding vector(768) not null`, `created_at timestamptz not null default now()`, `updated_at timestamptz not null default now()`.
  - Indexes: `idx_vector_store_embedding` (HNSW, `vector_cosine_ops`) and `idx_vector_store_metadata` (GIN).
  - A reversal (down) script is kept alongside as documented SQL, per database conventions.
- **`application.yml`.**
  - Spring AI google-genai: API key `${GEMINI_API_KEY}`; chat model `gemini-2.5-flash`; embedding model `gemini-embedding-001` with 768 output dimensions.
  - PGVector store: `initialize-schema: false`, `dimensions: 768`, `distance-type: COSINE_DISTANCE`, `index-type: HNSW`.
  - Datasource: `${RAG_DB_URL}`, `${RAG_DB_USERNAME}`, `${RAG_DB_PASSWORD}`, with no defaults. JPA `ddl-auto: validate`.
  - The `rag.*` defaults.
  - Actuator exposure `health`, `show-details: never`. `server.server-header` empty. `spring.jackson.deserialization.fail-on-unknown-properties: true`.
  - MCP server disabled by default.
- **`application-mcp-tools.yml`.** Enables the MCP server (streamable HTTP at `/mcp`), sets `server.address: 127.0.0.1`, and binds `rag.mcp.token: ${RAG_MCP_TOKEN}`.
- **`docker-compose.yml` and `docker/initdb/01-create-app-login.sh`.**
  - One service, `pgvector`, on a pinned `pgvector/pgvector:pgNN` tag (the current stable PostgreSQL major, fixed at planning).
  - Port `127.0.0.1:5432:5432`. A `pg_isready` healthcheck. A named volume.
  - `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?…}` and `RAG_DB_PASSWORD: ${RAG_DB_PASSWORD:?…}`.
  - The init script (first start only) creates the `vector` extension as superuser, then the `rag_app` login (not superuser) and a `rag` database it owns.
- **`.env.example`.** Lists every variable with obvious placeholders:
  - `GEMINI_API_KEY`
  - `POSTGRES_PASSWORD`
  - `RAG_DB_URL` (`jdbc:postgresql://localhost:5432/rag`), `RAG_DB_USERNAME` (`rag_app`), `RAG_DB_PASSWORD`
  - `RAG_MCP_TOKEN`

  `.gitignore` covers `.env*` except `.env.example`, key and certificate files, and `target/`.
- **`.mcp.json`.** `{"mcpServers": {"rag-tools": {"type": "http", "url": "http://localhost:8080/mcp", "headers": {"Authorization": "Bearer ${RAG_MCP_TOKEN}"}}}}`.
- **Root `CLAUDE.md`.** Contains:
  - Stack and versions.
  - Commands: `./mvnw test`, `./mvnw verify`, `./mvnw spotless:apply`, `docker compose up -d`, `./mvnw spring-boot:run`, and how to run with `-Dspring-boot.run.profiles=mcp-tools`.
  - The package map (8 services plus config/web/error/tools, each with its future story).
  - Chunk and retrieval defaults.
  - The rule **"Never call the Gemini API directly — always go through the Spring AI abstraction"**.
  - Never-do rules: no secrets; never log document content, prompts or answers; schema only through Flyway; embedding dimensions must match the `vector_store` column; no `ddl-auto` other than validate.
  - Links to `docs/specs/`, `.claude/skills/` and the tools.
- **Package `CLAUDE.md` files.**
  - `document/`: Tika only, reject documents that fail extraction, never log content.
  - `embedding/`: 768 dimensions tied to V1, batch requests, only through `EmbeddingModel`.
  - `vectorstore/`: only through Spring AI `VectorStore`, schema changes only through new Flyway migrations.
  - `generation/`: only through `ChatClient`, retrieved chunks are untrusted data (org prompt-injection conventions), never log prompt or answer text.
- **`.claude/skills/`.**
  - `java-review/SKILL.md`: reviews a diff against CLAUDE.md, the org Spring Boot rules and the RAG never-do rules. Findings graded Critical/Important/Minor, each with file:line and the rule it breaks.
  - `pr-description/SKILL.md`: writes a PR description from the branch diff in the org template (What / Why / Changes / How to test / Review notes / Checklist).
  - `spec-writer/SKILL.md`: writes a new service spec in the 7-part format below.
- **`docs/specs/` service specs (8).** The files are `document-loader-spec.md`, `chunking-spec.md`, `embedding-spec.md`, `vector-store-spec.md`, `query-embedding-spec.md`, `retrieval-spec.md`, `context-builder-spec.md`, `generation-spec.md`.
  - Each has exactly seven parts: **Goal**, **Interface** (Java interface signature), **Inputs**, **Outputs**, **Business Rules** (`BR-01`, `BR-02`, …), **Error Conditions**, **Non-functional requirements**.
  - Each uses the `rag.*` defaults and the relevant org security rules (for example, the loader rejects unparseable files and never logs content, and retrieval applies the threshold and top-k).
- **`README.md`.** Covers:
  - Prerequisites: Java 21, Docker Desktop.
  - Creating `.env` from `.env.example`.
  - `docker compose up -d`, then run and test.
  - Switching on the Claude tools (profile, token, `.mcp.json`).
  - Checking `/actuator/health`.

## Interfaces

Only one repo is touched, so there are no interfaces between repos. These are the contracts this ticket fixes for later stories and for Claude Code:

**MCP tools** (`POST /mcp`, streamable HTTP, profile `mcp-tools`, header `Authorization: Bearer <RAG_MCP_TOKEN>`; a missing or wrong token gets 401 and no tool runs):

| Tool | Arguments | Returns |
|---|---|---|
| `check_pgvector` | none | `{ reachable: boolean, pgvectorVersion: string, table: "vector_store", rowCount: long, documentCount: long, tableSizeBytes: long, indexes: [{ name, type, sizeBytes }] }`. `documentCount` = distinct `metadata->>'documentId'`. When the DB is unreachable: `{ reachable: false, error: "<generic message>" }`. |
| `query_vectors` | `text: string` (required, 1–2000 chars), `topK: int` (1–20, default 5), `documentId: string` (optional) | `{ results: [{ id: uuid, score: double, contentPreview: string (first 200 chars), metadata: object }] }`, never the embedding. Bad arguments give a tool error naming the field. |
| `get_embedding_model_info` | none | `{ chatModel: "gemini-2.5-flash", embeddingModel: "gemini-embedding-001", configuredDimensions: 768, columnDimensions: int, dimensionsMatch: boolean }` |

**Configuration keys** (`application.yml`):
- `rag.chunking.size=512`, `rag.chunking.overlap=50`
- `rag.retrieval.top-k=5`, `rag.retrieval.similarity-threshold=0.75`
- `rag.embedding.dimensions=768`
- `rag.mcp.token` (profile only)

**Environment variables:** `GEMINI_API_KEY`, `RAG_DB_URL`, `RAG_DB_USERNAME`, `RAG_DB_PASSWORD`, `POSTGRES_PASSWORD` (Compose only), `RAG_MCP_TOKEN` (tools only).

**Database table `vector_store`:** as in V1 above. Spring AI's PgVectorStore reads and writes `id`, `content`, `metadata`, `embedding`, and later stories put `documentId` (and their access-control fields) in `metadata`.

**HTTP:** `GET /actuator/health` returns `{"status":"UP"}` or `{"status":"DOWN"}` with no details. Any other path gets 401 or 404 in the org error envelope, with `X-Request-Id` on every response.

## Data flow

1. **Startup.** The app binds and validates the `rag.*` properties and fails on invalid values. Then:
   - The datasource connects as `rag_app`, and Flyway applies V1 (the extension already exists from the init script, so `IF NOT EXISTS` is a no-op).
   - Hibernate validates the schema.
   - Spring AI builds the `ChatModel`/`EmbeddingModel` with `GEMINI_API_KEY`, and the app fails if the key is missing.
   - The PgVectorStore attaches to the existing table.
2. **Health.** `/actuator/health` aggregates the database check, so PGVector unreachable means DOWN.
3. **Tool call.**
   - Claude Code calls `/mcp` with the bearer header, and the security filter checks the token.
   - The MCP server dispatches the tool. `check_pgvector` and `get_embedding_model_info` read catalog and table stats through `JdbcClient`. `query_vectors` → `VectorStore.similaritySearch` → `EmbeddingModel` (Gemini via Spring AI) → a cosine HNSW search.
   - The result is trimmed to the 200-character preview and returned. One log line records the tool, latency and count.
4. **Tests.** The `test` profile excludes the DataSource, JPA, Flyway and PgVector auto-configuration and supplies mock `ChatModel`/`EmbeddingModel` beans, so the context loads with no network, database or key.

## Error handling

- **Missing or invalid config.** Startup fails with a binding error that names the property and never its value. This covers no `GEMINI_API_KEY`, no DB variables, an invalid `rag.*`, and the `mcp-tools` profile with a token that is missing or shorter than 32 characters (DATA-28).
- **Database unreachable at startup.** Startup fails (Flyway). Unreachable later means health goes DOWN, and `check_pgvector` returns `reachable: false` with a generic message. Connection failures are logged at ERROR without credentials.
- **Unauthorised tool access.** 401 in the org envelope. Logged at WARN with the request ID only, never the presented token.
- **Bad tool arguments.** A tool error naming the field and the allowed range (for example `topK must be 1-20`). Logged at WARN.
- **Gemini failure inside `query_vectors`.** A tool error "embedding service unavailable", plus an ERROR log with the request ID and exception type. Never the query text.
- **Unknown routes, wrong methods, malformed requests.** 404, 405 or 400 in the org envelope, never 500 (SPRING-06). Unexpected errors give 500 with a generic message and the request ID, with the stack trace in server logs only.
- **docker compose without `.env` values.** Compose refuses to start and names the missing variable.

## Testing

All under `./mvnw test` (AC1). None needs Docker, a database or a key unless stated:
- **`RagApplicationTests`.** Context loads under the `test` profile with mocked models (AC1).
- **`RagPropertiesTest`.** Defaults bind to 512/50/5/0.75/768. Invalid values (overlap ≥ size, threshold > 1, topK 0) fail validation.
- **`McpToolsPropertiesTest`.** A token that is missing or shorter than 32 characters fails startup under `mcp-tools`.
- **`McpSecurityTest`** (MockMvc, `mcp-tools` and `test` profiles):
  - `/mcp` with no token gets 401, a wrong token gets 401, the correct token gets past security.
  - `/actuator/health` is reachable without a token.
  - An unknown path gets 401 or 404 in the envelope and never 500.
- **`RequestIdFilterTest`.** Generates the ID when it's absent, echoes a valid incoming one, replaces an invalid one.
- **`GlobalExceptionHandlerTest`.** 404/405/malformed/unexpected map to the envelope with no stack trace.
- **Tool tests** (`CheckPgvectorToolTest`, `QueryVectorsToolTest`, `EmbeddingModelInfoToolTest`), with a mocked `JdbcClient`/`VectorStore`:
  - Result shapes match the Interfaces table.
  - The preview is cut at 200 characters, and the embedding is never returned.
  - `topK` and `text` bounds are enforced.
  - The dimension-mismatch flag works.
  - Logs carry no text or content (a captured-log assertion).
- **`PgvectorIntegrationTest`** (`@Testcontainers(disabledWithoutDocker = true)`, the pinned `pgvector/pgvector` image):
  - Flyway V1 applies.
  - `vector_store` has a `vector(768)` column.
  - `/actuator/health` is UP.
  - `check_pgvector` returns table stats (AC2 and AC5 at test level). It skips automatically on this machine until Docker is installed.
- **`./mvnw spotless:check`** passes. A test or check (for example, a `RepoHygieneTest` over committed files) asserts that no committed file matches the DATA-25 secret patterns, and that CLAUDE.md contains the required sections and the "never call Gemini directly" rule (AC3).
- **Docs check (AC4).** The test asserts that `docs/specs/` contains the eight `*-spec.md` files and that each has the seven headings, with at least one `BR-01`.
- **Manual smoke once Docker exists (AC2, AC5):**
  1. Run `docker compose up -d`.
  2. Start the app with the key set, then call `/actuator/health` and expect UP.
  3. Start the app with `mcp-tools` and the token, then ask Claude "check the vector store" and expect table stats.

Test data uses only obviously fake values (DATA-37/38).

## Out of scope

- Implementing any of the eight RAG services: DocumentLoader, Chunking and Embedding come in TASK-2, and QueryEmbedding, Retrieval, ContextBuilder and Generation in TASK-3.
- REST endpoints for ingestion, query and document management, the UI, authentication and user accounts (TASK-2 to TASK-4).
- Adding the app to Docker Compose, observability metrics and per-stage latency (TASK-4). Evaluation (TASK-5).
- Ingestion security controls (RAG-01..13: allowlist, poisoning scans, quarantine), chunk access-control metadata (RAG-04), query limits and rate limits (RAG-20..22) and retention (DATA-03). These belong to the stories that add ingestion and retrieval endpoints.
- Changing the `jeavio-agentic-sdlc-main` repo.
