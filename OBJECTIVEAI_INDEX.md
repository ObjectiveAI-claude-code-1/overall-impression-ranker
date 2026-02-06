# ObjectiveAI Index

**Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using ensembles of LLMs. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io | [Website](https://objective-ai.io) | [npm](https://www.npmjs.com/package/objectiveai) | [crates.io](https://crates.io/crates/objectiveai) | [Discord](https://discord.gg/gbNFHensby)

---

## Repository Structure

```
objectiveai/
├── objectiveai-rs/                 # Rust SDK (core crate: data structures, validation, compilation)
├── objectiveai-api/                # API server (self-hostable Axum server, or import as library)
├── objectiveai-rs-wasm-js/         # WASM bindings for browser/Node.js
├── objectiveai-js/                 # TypeScript SDK (npm: objectiveai)
├── objectiveai-function-agent-js/  # Claude Agent for autonomous Function creation
├── objectiveai-web/                # Next.js web interface and documentation
└── objectiveai-github-discord-notifier/  # GitHub webhook -> Discord notification bridge
```

---

## Core Concepts

### Ensemble LLM

A fully-specified configuration of a single upstream LLM. Content-addressed: IDs are computed deterministically from the definition using XXHash3-128 (base62 encoded, 22 characters).

**Configuration includes:** model identity, output mode (`instruction`|`json_schema`|`tool_call`), prefix/suffix messages, decoding parameters (temperature, top_p, etc.), provider preferences, reasoning settings, fallback models, and count.

- [objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs) - Core Rust definition: `EnsembleLlmBase` -> validated `EnsembleLlm` with `prepare()`, `validate()`, `id()` methods
- [objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs](objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs) - `OutputMode` enum: `Instruction` (default), `JsonSchema`, `ToolCall`
- [objectiveai/objectiveai-rs/src/ensemble_llm/provider.rs](objectiveai/objectiveai-rs/src/ensemble_llm/provider.rs) - `Provider` routing config: `allow_fallbacks`, `order`, `only`, `ignore`, quantization levels
- [objectiveai/objectiveai-rs/src/ensemble_llm/reasoning.rs](objectiveai/objectiveai-rs/src/ensemble_llm/reasoning.rs) - Reasoning/chain-of-thought configuration
- [objectiveai/objectiveai-rs/src/ensemble_llm/verbosity.rs](objectiveai/objectiveai-rs/src/ensemble_llm/verbosity.rs) - Output verbosity control
- [objectiveai/objectiveai-rs/src/ensemble_llm/stop.rs](objectiveai/objectiveai-rs/src/ensemble_llm/stop.rs) - Stop sequence configuration
- [objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts](objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts) - TypeScript Zod schema equivalent
- [objectiveai/objectiveai-js/src/ensemble_llm/output_mode.ts](objectiveai/objectiveai-js/src/ensemble_llm/output_mode.ts) - TypeScript OutputMode enum

### Ensemble

A collection of Ensemble LLMs used together for voting. Immutable and content-addressed. Does NOT contain weights (weights are execution-time parameters). Any change produces a new ID.

- [objectiveai/objectiveai-rs/src/ensemble/ensemble.rs](objectiveai/objectiveai-rs/src/ensemble/ensemble.rs) - Validates LLMs, deduplicates by ID, sums counts, sorts deterministically, computes ensemble ID (1-128 LLMs)
- [objectiveai/objectiveai-js/src/ensemble/ensemble.ts](objectiveai/objectiveai-js/src/ensemble/ensemble.ts) - TypeScript Zod schema equivalent

### Weights

Execution-time parameters controlling each LLM's influence. External to Ensembles (same Ensemble behaves differently with different weights). Learnable via training (Profiles). Never baked into definitions.

### Vector Completions

The core primitive. Produces **scores**, not text:
1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses (probabilistic via logprobs)
4. Votes are combined using **weights** to produce **scores** (vector summing to 1)

**Probabilistic Voting via Logprobs:** ObjectiveAI bypasses the sampler using logprobs to capture the model's full preference distribution. A prefix tree (`pfx.rs`) structures responses around logprobs limits (typically 20), enabling voting over hundreds of options.

- [objectiveai/objectiveai-api/src/vector/completions/client.rs](objectiveai/objectiveai-api/src/vector/completions/client.rs) - Server-side orchestration: validates ensemble/weights, manages retry/cached/RNG votes, extracts logprobs votes, combines into scores
- [objectiveai/objectiveai-api/src/vector/completions/pfx.rs](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) - Prefix tree (`PfxTree`) for response labeling: 20 single-char prefixes (A-T), nested for >20 responses, generates regex patterns for vote extraction
- [objectiveai/objectiveai-rs/src/vector/completions/response/vote.rs](objectiveai/objectiveai-rs/src/vector/completions/response/vote.rs) - Vote data structures
- [objectiveai/objectiveai-rs/src/vector/completions/request/vector_completion_create_params.rs](objectiveai/objectiveai-rs/src/vector/completions/request/vector_completion_create_params.rs) - Request parameters
- [objectiveai/objectiveai-js/src/vector/completions/request/vector_completion_create_params.ts](objectiveai/objectiveai-js/src/vector/completions/request/vector_completion_create_params.ts) - TypeScript request types
- [objectiveai/objectiveai-js/src/vector/completions/response/vote.ts](objectiveai/objectiveai-js/src/vector/completions/response/vote.ts) - TypeScript vote types

### Functions

Composable scoring pipelines: **Data in -> Score(s) out.** Execute a list of **tasks**, where each task is a Vector Completion or another Function. GitHub-hosted as `function.json` at repository root, referenced by `owner/repo` (optionally with commit SHA).

Functions produce either:
- **Scalar**: Single score in [0, 1]
- **Vector**: Array of scores that sum to ~1

- [objectiveai/objectiveai-rs/src/functions/function.rs](objectiveai/objectiveai-rs/src/functions/function.rs) - `Function` enum (`Remote`|`Inline`), `RemoteFunction`, `InlineFunction`; methods: `validate_input()`, `compile_input_maps()`, `compile_tasks()`, `compile_output_length()`, `compile_input_split()`, `compile_input_merge()`
- [objectiveai/objectiveai-rs/src/functions/task.rs](objectiveai/objectiveai-rs/src/functions/task.rs) - `TaskExpression` (uncompiled) -> `Task` (compiled): `ScalarFunctionTask`, `VectorFunctionTask`, `VectorCompletionTask`; supports `skip`, `map`, `output` expressions
- [objectiveai/objectiveai-rs/src/functions/profile.rs](objectiveai/objectiveai-rs/src/functions/profile.rs) - `Profile` (`Remote`|`Inline`): task weights as `Vec<Decimal>`, `TaskProfile` variants for each task type
- [objectiveai/objectiveai-js/src/functions/function.ts](objectiveai/objectiveai-js/src/functions/function.ts) - TypeScript Function schemas
- [objectiveai/objectiveai-js/src/functions/task.ts](objectiveai/objectiveai-js/src/functions/task.ts) - TypeScript Task schemas
- [objectiveai/objectiveai-js/src/functions/profile.ts](objectiveai/objectiveai-js/src/functions/profile.ts) - TypeScript Profile schemas

### Profiles

Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs - it learns optimal **weights** over fixed models. Training provides a dataset of inputs with expected outputs; ObjectiveAI optimizes weights to produce a Profile. Also GitHub-hosted as `profile.json`.

- [objectiveai/objectiveai-api/src/functions/profiles/computations/client.rs](objectiveai/objectiveai-api/src/functions/profiles/computations/client.rs) - Profile computation (training) trait: `create_unary()` and `create_streaming()`
- [objectiveai/objectiveai-js/src/functions/profiles/computations/request/function_profile_computation_create_params.ts](objectiveai/objectiveai-js/src/functions/profiles/computations/request/function_profile_computation_create_params.ts) - TypeScript training request params

### Expression System

Functions use **expressions** for dynamic behavior. Two languages supported:
- **JMESPath** (`{"$jmespath": "..."}`) - JSON query language
- **Starlark** (`{"$starlark": "..."}`) - Python-like configuration language

Available context variables: `input` (function input), `output` (task result), `map` (current map element).

- [objectiveai/objectiveai-rs/src/functions/expression/expression.rs](objectiveai/objectiveai-rs/src/functions/expression/expression.rs) - `Expression` enum: `JMESPath(String)` | `Starlark(String)`; `compile_one()`, `compile_one_or_many()`; `WithExpression<T>` for mixed static/dynamic configs
- [objectiveai/objectiveai-rs/src/functions/expression/input.rs](objectiveai/objectiveai-rs/src/functions/expression/input.rs) - `Input` types (JSON-like with rich content: images, audio, video, files), `InputMaps` for 2D array generation
- [objectiveai/objectiveai-rs/src/functions/expression/params.rs](objectiveai/objectiveai-rs/src/functions/expression/params.rs) - `Params` context (Owned/Ref), `TaskOutput` variants (Function, MapFunction, VectorCompletion, MapVectorCompletion), `VectorCompletionOutput` with votes/scores/weights
- [objectiveai/objectiveai-rs/src/functions/expression/runtime.rs](objectiveai/objectiveai-rs/src/functions/expression/runtime.rs) - JMESPath runtime with custom functions: `add`, `subtract`, `multiply`, `divide`, `mod`, `json_parse`, `is_null`, `if`
- [objectiveai/objectiveai-rs/src/functions/expression/starlark.rs](objectiveai/objectiveai-rs/src/functions/expression/starlark.rs) - Starlark runtime with custom functions: `sum`, `abs`, `float`, `round`; injects `input`, `output`, `map` into global scope
- [objectiveai/objectiveai-js/src/functions/expression/expression.ts](objectiveai/objectiveai-js/src/functions/expression/expression.ts) - TypeScript Expression types
- [objectiveai/objectiveai-js/src/functions/expression/input.ts](objectiveai/objectiveai-js/src/functions/expression/input.ts) - TypeScript Input types
- [objectiveai/objectiveai-js/src/functions/expression/params.ts](objectiveai/objectiveai-js/src/functions/expression/params.ts) - TypeScript Params types

### Execution Strategies

- **Default**: Standard execution for both scalar and vector functions
- **Swiss System**: Vector-only strategy with configurable `pool` (responses per execution, default 10) and `rounds` (sequential rounds, default 3)

- [objectiveai/objectiveai-rs/src/functions/executions/request/strategy.rs](objectiveai/objectiveai-rs/src/functions/executions/request/strategy.rs) - `Strategy` enum: `Default` | `SwissSystem { pool, rounds }`
- [objectiveai/objectiveai-rs/src/functions/executions/request/body.rs](objectiveai/objectiveai-rs/src/functions/executions/request/body.rs) - Request body types: inline/remote Function + inline/remote Profile combinations; caching, retry, reasoning, timeout configs
- [objectiveai/objectiveai-rs/src/functions/executions/request/reasoning.rs](objectiveai/objectiveai-rs/src/functions/executions/request/reasoning.rs) - Reasoning summary configuration with primary and fallback models
- [objectiveai/objectiveai-js/src/functions/executions/request/function_execution_create_params.ts](objectiveai/objectiveai-js/src/functions/executions/request/function_execution_create_params.ts) - TypeScript execution request params
- [objectiveai/objectiveai-js/src/functions/executions/request/strategy.ts](objectiveai/objectiveai-js/src/functions/executions/request/strategy.ts) - TypeScript Strategy schema (discriminated union)

---

## Package Details

### objectiveai-rs (Rust SDK)

**Published as:** `objectiveai` on crates.io (v0.1.5)

Core Rust crate providing data structures, validation, deterministic ID computation, and client-side Function compilation.

| Module | Purpose |
|--------|---------|
| `auth/` | API key authentication |
| `chat/completions/` | Chat request/response types, messages, models, tools |
| `vector/completions/` | Vector completion types, votes, scores, weights, caching |
| `ensemble/` | Ensemble validation and ID computation |
| `ensemble_llm/` | Ensemble LLM configuration, validation, output modes, providers |
| `functions/` | Function definitions, tasks, profiles, expressions, executions |
| `functions/expression/` | JMESPath/Starlark evaluation, input types, params, runtime |
| `http/` | HTTP client (feature-gated with `http` feature) |

**Key Files:**
- [objectiveai/objectiveai-rs/src/lib.rs](objectiveai/objectiveai-rs/src/lib.rs) - Library root, module organization, feature flags
- [objectiveai/objectiveai-rs/Cargo.toml](objectiveai/objectiveai-rs/Cargo.toml) - Dependencies: serde, twox-hash, jmespath, starlark, rust_decimal, reqwest
- [objectiveai/objectiveai-rs/src/http/client.rs](objectiveai/objectiveai-rs/src/http/client.rs) - `HttpClient`: bearer auth, custom headers, `send_unary<T>()`, streaming
- [objectiveai/objectiveai-rs/src/error.rs](objectiveai/objectiveai-rs/src/error.rs) - Error types and response error handling
- [objectiveai/objectiveai-rs/src/prefixed_uuid.rs](objectiveai/objectiveai-rs/src/prefixed_uuid.rs) - Prefixed UUID generation

### objectiveai-api (API Server)

**Published as:** `objectiveai-api` on crates.io (v0.1.5)

Self-hostable Axum-based REST API server. Can be run locally or imported as a library.

**Architecture (Component Stack):**
```
Request -> Functions Client -> Vector Completions Client -> Chat Completions Client -> Upstream (OpenRouter)
```

| Module | Purpose |
|--------|---------|
| `auth/` | Authentication and API key management |
| `chat/completions/` | Chat completions with exponential backoff retry and streaming |
| `vector/completions/` | Vector completions orchestration, probabilistic voting, caching |
| `functions/` | Function execution, flattening, Profile computations |
| `ensemble/` & `ensemble_llm/` | Fetching and caching (with `CachingFetcher`) |
| `ctx/` | Request context for dependency injection (enables BYOK) |

**Key Files:**
- [objectiveai/objectiveai-api/src/main.rs](objectiveai/objectiveai-api/src/main.rs) - Server entry: config from env vars, client initialization, Axum route definitions, CORS setup
- [objectiveai/objectiveai-api/src/lib.rs](objectiveai/objectiveai-api/src/lib.rs) - Library root, module exports
- [objectiveai/objectiveai-api/Cargo.toml](objectiveai/objectiveai-api/Cargo.toml) - Dependencies: axum, tokio, reqwest, dashmap, backoff, rust_decimal
- [objectiveai/objectiveai-api/src/functions/client.rs](objectiveai/objectiveai-api/src/functions/client.rs) - `Client<CTXEXT, FFN, RTRVL>`: `list_functions()`, `get_function()`, `get_function_usage()`
- [objectiveai/objectiveai-api/src/functions/executions/client.rs](objectiveai/objectiveai-api/src/functions/executions/client.rs) - Function execution: orchestrates function + profile + ensemble voting
- [objectiveai/objectiveai-api/src/functions/executions/error.rs](objectiveai/objectiveai-api/src/functions/executions/error.rs) - Comprehensive execution errors with HTTP status mapping
- [objectiveai/objectiveai-api/src/functions/flat_task_profile.rs](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) - `FlatTaskProfile`: flattens nested Function+Profile trees for parallel execution; `vector_completion_ftps()` iterates leaf tasks
- [objectiveai/objectiveai-api/src/chat/completions/client.rs](objectiveai/objectiveai-api/src/chat/completions/client.rs) - Chat client: model validation (22-char IDs), exponential backoff, fallback models, configurable timeouts
- [objectiveai/objectiveai-api/src/chat/completions/upstream/client.rs](objectiveai/objectiveai-api/src/chat/completions/upstream/client.rs) - Upstream dispatch: BYOK first, then default key
- [objectiveai/objectiveai-api/src/ctx/ctx.rs](objectiveai/objectiveai-api/src/ctx/ctx.rs) - Per-request context: deduplication caches for ensemble/LLM fetches via `DashMap` + `Shared<oneshot::Receiver>`
- [objectiveai/objectiveai-api/src/ctx/ctx_ext.rs](objectiveai/objectiveai-api/src/ctx/ctx_ext.rs) - `ContextExt` trait: `get_byok(upstream)` for BYOK API keys
- [objectiveai/objectiveai-api/src/functions/function_fetcher/fetcher.rs](objectiveai/objectiveai-api/src/functions/function_fetcher/fetcher.rs) - `Fetcher` trait: fetch `function.json` by owner/repo/commit
- [objectiveai/objectiveai-api/src/functions/profile_fetcher/fetcher.rs](objectiveai/objectiveai-api/src/functions/profile_fetcher/fetcher.rs) - `Fetcher` trait: fetch `profile.json` by owner/repo/commit
- [objectiveai/objectiveai-api/src/error.rs](objectiveai/objectiveai-api/src/error.rs) - `ResponseErrorExt`: converts errors to Axum HTTP responses

**API Endpoints:**
- `POST /chat/completions` - Chat completion
- `POST /vector/completions` - Vector completion (scoring)
- `GET /vector/completions/{id}` - Get completion votes
- `GET/POST /functions/...` - List, get, execute functions
- `GET/POST /functions/profiles/...` - List, get, compute profiles
- `GET /ensembles/...` - List, get ensembles
- `POST /auth/keys` - API key management

### objectiveai-rs-wasm-js (WASM Bindings)

Compiles Rust SDK to WebAssembly for browser/Node.js use. Consumed via the `objectiveai` npm package.

**Exported Functions:**

| Function | Purpose |
|----------|---------|
| `validateEnsembleLlm(llm)` | Validate config, compute content-addressed LLM ID |
| `validateEnsemble(ensemble)` | Validate config, compute content-addressed Ensemble ID |
| `validateFunctionInput(function, input)` | Validate input against JSON Schema |
| `compileFunctionTasks(function, input)` | Compile task expressions client-side |
| `compileFunctionInputMaps(function, input)` | Evaluate input_maps expressions to 2D arrays |
| `compileFunctionOutputLength(function, input)` | Compute expected vector output length |
| `compileFunctionInputSplit(function, input)` | Split input for strategies (e.g., Swiss System) |
| `compileFunctionInputMerge(function, inputs)` | Merge split inputs back together |
| `promptId(prompt)` | Content-addressed hash for chat messages |
| `toolsId(tools)` | Content-addressed hash for tool definitions |
| `vectorResponseId(response)` | Content-addressed hash for response options |

- [objectiveai/objectiveai-rs-wasm-js/src/lib.rs](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) - All WASM bindings using `wasm_bindgen` and `serde_wasm_bindgen`
- [objectiveai/objectiveai-rs-wasm-js/Cargo.toml](objectiveai/objectiveai-rs-wasm-js/Cargo.toml) - Package config: cdylib type, wasm-bindgen dependency

### objectiveai-js (TypeScript SDK)

**Published as:** `objectiveai` on npm

TypeScript SDK with Zod schemas for runtime validation, ESM and CommonJS support, and WASM bindings included.

**Key Files:**
- [objectiveai/objectiveai-js/src/index.ts](objectiveai/objectiveai-js/src/index.ts) - Main exports for all types and utilities
- [objectiveai/objectiveai-js/src/client.ts](objectiveai/objectiveai-js/src/client.ts) - HTTP client for API calls
- [objectiveai/objectiveai-js/src/stream.ts](objectiveai/objectiveai-js/src/stream.ts) - `Stream<T>` class: SSE async iterator, buffered parsing, abort support, error detection
- [objectiveai/objectiveai-js/src/functions/wasm.ts](objectiveai/objectiveai-js/src/functions/wasm.ts) - WASM wrapper: `validateFunctionInput()`, `compileFunctionTasks()`, `compileFunctionInputMaps()`, etc.
- [objectiveai/objectiveai-js/src/functions/executions/response/streaming/function_execution_chunk.ts](objectiveai/objectiveai-js/src/functions/executions/response/streaming/function_execution_chunk.ts) - `FunctionExecutionChunk` with `merged()` for incremental streaming updates
- [objectiveai/objectiveai-js/package.json](objectiveai/objectiveai-js/package.json) - Package config, Zod v4 dependency, tsup build
- [objectiveai/objectiveai-js/tsup.config.ts](objectiveai/objectiveai-js/tsup.config.ts) - Build configuration

### objectiveai-function-agent-js (Function Agent)

**Published as:** `@objectiveai/function-agent` on npm (v0.1.0)

Autonomous Claude Agent SDK that invents and publishes ObjectiveAI Functions. Uses multi-phase approach:

**Phase 1: Prepare (Steps 1-8)**
1. Learn about ObjectiveAI (create OBJECTIVEAI_INDEX.md)
2. Study example function-profile pairs
3. Create SPEC.md (function specification)
4. Generate function/type.json
5. Generate github/name.json
6. Create ESSAY.md (detailed purpose/philosophy)
7. Create ESSAY_TASKS.md (task descriptions)
8. Handle open GitHub issues

**Phase 2: Invent**
- Depth 0: `inventVectorTasks` - Creates functions with vector completion tasks
- Depth > 0: `inventFunctionTasks` - Creates functions with sub-function tasks
- Up to 5 attempts with build/test validation, rollback on failure

**Key Files:**
- [objectiveai/objectiveai-function-agent-js/src/index.ts](objectiveai/objectiveai-function-agent-js/src/index.ts) - Main exports
- [objectiveai/objectiveai-function-agent-js/src/cli.ts](objectiveai/objectiveai-function-agent-js/src/cli.ts) - CLI: `invent [spec] [--depth N]`, `handle-issues [spec]`
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/index.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/index.ts) - Preparation phase orchestrator (Steps 1-8)
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/learnSubmodule.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/learnSubmodule.ts) - Step 1: Learn ObjectiveAI, create OBJECTIVEAI_INDEX.md
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/learnExamples.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/learnExamples.ts) - Step 2: Study example function-profile pairs
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/spec.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/spec.ts) - Step 3: Create SPEC.md
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/essay.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/essay.ts) - Step 6: Create ESSAY.md
- [objectiveai/objectiveai-function-agent-js/src/claude/prepare/essayTasks.ts](objectiveai/objectiveai-function-agent-js/src/claude/prepare/essayTasks.ts) - Step 7: Create ESSAY_TASKS.md
- [objectiveai/objectiveai-function-agent-js/src/claude/invent/index.ts](objectiveai/objectiveai-function-agent-js/src/claude/invent/index.ts) - Invention dispatcher (vector vs function tasks)
- [objectiveai/objectiveai-function-agent-js/src/claude/invent/inventVectorTasks.ts](objectiveai/objectiveai-function-agent-js/src/claude/invent/inventVectorTasks.ts) - Create vector completion tasks (depth=0)
- [objectiveai/objectiveai-function-agent-js/src/claude/invent/inventFunctionTasks.ts](objectiveai/objectiveai-function-agent-js/src/claude/invent/inventFunctionTasks.ts) - Create sub-function tasks (depth>0)
- [objectiveai/objectiveai-function-agent-js/src/init.ts](objectiveai/objectiveai-function-agent-js/src/init.ts) - Workspace initialization: git, submodule, npm, examples, SPEC.md
- [objectiveai/objectiveai-function-agent-js/src/build.ts](objectiveai/objectiveai-function-agent-js/src/build.ts) - `buildFunction()` assembles function.json; `buildProfile()` creates profile with default 5-model ensemble
- [objectiveai/objectiveai-function-agent-js/src/test.ts](objectiveai/objectiveai-function-agent-js/src/test.ts) - Comprehensive test suite: schema validation, compilation, execution (default + swiss_system)
- [objectiveai/objectiveai-function-agent-js/src/github/index.ts](objectiveai/objectiveai-function-agent-js/src/github/index.ts) - GitHub ops: issues, commits, push, clone sub-functions, repository creation
- [objectiveai/objectiveai-function-agent-js/src/agentOptions.ts](objectiveai/objectiveai-function-agent-js/src/agentOptions.ts) - `AgentOptions` interface: name, spec, apiBase, sessionId, log, depth
- [objectiveai/objectiveai-function-agent-js/src/claude/promptResources.ts](objectiveai/objectiveai-function-agent-js/src/claude/promptResources.ts) - Helper formatting resource lists for Claude prompts
- [objectiveai/objectiveai-function-agent-js/package.json](objectiveai/objectiveai-function-agent-js/package.json) - NPM package: depends on `@anthropic-ai/claude-agent-sdk`, `objectiveai`, `zod`

### objectiveai-web (Web Interface)

Next.js web application with documentation, API docs, account management, and SDK information.

- [objectiveai/objectiveai-web/src/app/page.tsx](objectiveai/objectiveai-web/src/app/page.tsx) - Root page (redirects to /docs)
- [objectiveai/objectiveai-web/src/app/docs/page.tsx](objectiveai/objectiveai-web/src/app/docs/page.tsx) - Documentation/FAQ page
- [objectiveai/objectiveai-web/src/components/docs/FAQ.tsx](objectiveai/objectiveai-web/src/components/docs/FAQ.tsx) - Comprehensive FAQ explaining all ObjectiveAI concepts
- [objectiveai/objectiveai-web/src/components/docs/EndpointDocs.tsx](objectiveai/objectiveai-web/src/components/docs/EndpointDocs.tsx) - Auto-generated API docs from Zod schemas
- [objectiveai/objectiveai-web/src/components/docs/sdks/SDKs.tsx](objectiveai/objectiveai-web/src/components/docs/sdks/SDKs.tsx) - SDK links (JS/TS available; Python, C#, Go, Rust, Java coming soon)
- [objectiveai/objectiveai-web/src/components/docs/Sidebar.tsx](objectiveai/objectiveai-web/src/components/docs/Sidebar.tsx) - Navigation sidebar

### objectiveai-github-discord-notifier

Python FastAPI webhook server bridging GitHub events to Discord.

- [objectiveai/objectiveai-github-discord-notifier/main.py](objectiveai/objectiveai-github-discord-notifier/main.py) - Webhook handler: HMAC SHA256 validation, PR/Issue events, Discord notification with 2000-char limit
- [objectiveai/objectiveai-github-discord-notifier/CLAUDE.md](objectiveai/objectiveai-github-discord-notifier/CLAUDE.md) - Specification and task definition

---

## Design Principles

1. **Content-addressed identities** - Reproducibility via deterministic XXHash3-128 IDs (base62 encoded, 22 chars)
2. **Weights separate from definitions** - Same Ensemble, different behaviors via different Profiles
3. **Composition** - Functions call Functions, building complex pipelines from simple parts
4. **No fine-tuning** - Learn weights over fixed models (faster, more interpretable)
5. **Cross-environment** - Same logic in Rust, Node.js, and browsers (via WASM)
6. **Probabilistic voting** - Logprobs capture full preference distributions instead of sampled choices
7. **Streaming-first** - SSE streaming throughout the stack for real-time results
8. **Trait-based DI** - Pluggable fetchers, usage handlers, and context extensions for customization

## Key Architecture Patterns

- **Exponential backoff retry** with configurable parameters for upstream LLM calls
- **Per-request deduplication caches** (`DashMap` + `Shared<oneshot::Receiver>`) to avoid redundant fetches
- **Flat task profiles** - Nested Function+Profile hierarchies flattened for parallel execution
- **BYOK (Bring Your Own Key)** - Pluggable upstream API key injection via `ContextExt` trait
- **Prefix tree voting** - Tree width matches logprobs limit (~20), nested prefixes for >20 responses
- **Expression evaluation** - JMESPath and Starlark runtimes with custom functions for dynamic task configuration

## Development

```bash
# Rust
cd objectiveai/objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release

# npm (always from workspace root)
npm install
npm run build --workspace=objectiveai
npm run build --workspace=@objectiveai/function-agent

# WASM
cd objectiveai/objectiveai-rs-wasm-js
wasm-pack build --target bundler
```
