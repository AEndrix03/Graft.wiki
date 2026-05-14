```text
  ┌─────────────────┐   MessagePack frames    ┌──────────────────┐
  │  graft (CLI)    │ ───────────────────────▶│  graftd (daemon) │
  │  src/cli/       │   AF_UNIX socket         │  src/daemon/     │
  └─────────────────┘                          └────────┬─────────┘
                                                         │
                                  ┌──────────────────────┼──────────────────────┐
                                  │                      │                      │
                            ┌─────▼─────┐         ┌──────▼──────┐        ┌──────▼──────┐
                            │  Storage  │         │  Embed      │        │  HTTP / SPA │
                            │  SQLite + │         │  llama.cpp  │        │  optional   │
                            │  sqlite-vec│        │  BGE-M3     │        │  /v1/* + UI │
                            │  + FTS5   │         │  1024-dim   │        │             │
                            └───────────┘         └─────────────┘        └─────────────┘

  The two processes

  graft (CLI) is short-lived. It parses argv, opens the socket, sends one MessagePack frame, prints the response. If the daemon isn't running, it auto-spawns it. Source: src/cli/main.c.

  graftd (daemon) is long-running. It listens on AF_UNIX (or NPipe on Windows), accepts one frame per connection, dispatches to an op handler, writes back one response frame. Source: src/daemon/main.c +
  src/daemon/dispatch.c + src/daemon/wire.c.

  Why two processes? The model load is expensive (BGE-M3 is ~670 MB, llama.cpp warm-up is seconds). Keeping a daemon resident reuses the loaded model across thousands of CLI calls.

  The wire

  MessagePack over AF_UNIX SOCK_STREAM (POSIX) or named pipe (Windows). Each request is one map:

  {
    "op":   "insert",            # operation name (string)
    "args": { ... },             # op-specific payload
    "v":    1                    # protocol version
  }

  Response:

  {
    "ok":    true|false,
    "data":  { ... } | null,
    "error": null | { "code": int, "msg": "..." }
  }

  The CLI translates the response into stdout/stderr + exit code.

  The dispatcher

  mg_dispatch() in src/daemon/dispatch.c is a static dispatch table mapping op names to mg_op_* functions. Every op has the same signature:

  mg_err_t mg_op_<name>(mg_ctx_t *ctx,
                        mpack_node_t args,
                        mpack_writer_t *result);

  All 11 ops live in their respective directories: src/insert/, src/retrieve/, src/explore/, src/verify/, src/rerank/, src/stats/, src/storage/.

  The context

  A single mg_ctx_t per daemon process owns:
  - The sqlite3 * connection (open once, configured with PRAGMA journal_mode=WAL).
  - The llama_context * for embeddings.
  - Optional llama_context * for cross-encoder (lazy-loaded).
  - The parsed mg_config_t from YAML.
  - Per-thread scratch buffers (no malloc on the hot path for fixed-size ops).

  Concurrency: SQLite WAL allows multi-reader / single-writer. llama_context calls are mutex-protected. The HTTP server uses a small worker pool that shares the same context.

  The optional HTTP layer

  When http.enabled: true, the daemon spawns an HTTP listener (Mongoose) on a TCP port and serves:
  - /v1/* REST API (see REST API (REST-API)).
  - / — static SPA bundle (the Vue 3 + three.js viewer).

  The REST layer just calls the same mg_op_* functions the CLI does — no duplicate code path.

  File layout

  src/
    cli/         CLI subcommands (one .c per command-family)
    daemon/      main loop, socket, dispatch, wire (msgpack)
    storage/     schema, migrations, insert/get/delete plumbing
    embed/       BGE-M3 wrapper over llama.cpp
    insert/      insert pipeline (classify, MMR, edge wiring)
    retrieve/    query, retrieve (RRF), get, delete
    explore/     beam search + MMR
    verify/      gate (lex/cosine/CE/NLI)
    rerank/      optional weighted fusion over RRF
    stats/       runtime metrics, consolidate
    http/        REST surface + static SPA
    config/      YAML parsing
    common/      shared utilities, error codes, BLAKE3 wrapper

  include/graft/
    ops.h        op signatures + dispatch table
    types.h      mg_id_t (UUIDv7), mg_state_t, mg_edge_kind_t, MG_EMBEDDING_DIM
    config.h     mg_config_t (1:1 with config.yaml)
    http.h       HTTP request context

  Why C11?

  - Embedded use cases (Pi, Jetson, microservices in restricted environments).
  - Single binary, no runtime dependency hell.
  - Predictable memory profile (no GC pauses).
  - Direct interop with llama.cpp, sqlite-vec, mpack (all C).

  Build is cmake driven; cmake_minimum_required(VERSION 3.20). The build pulls llama.cpp + sqlite-vec + mpack + BLAKE3 as submodules.