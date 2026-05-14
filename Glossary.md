# Glossary

  **ACTIVE / STALE / SUPERSEDED** — `nodes.state` values. ACTIVE is returned by retrieval; STALE is kept for history (manually marked); SUPERSEDED was atomically replaced by a newer node.

  **BGE-M3** — Beijing Academy of AI multilingual embedding model. 1024-dim, 8192-token context. Quantized to GGUF for llama.cpp. graft's default embedder.

  **BLAKE3** — Cryptographic hash function. graft uses it to compute `content_hash` over `(title || body || sorted_keywords)`, enabling idempotent inserts.

  **BM25** — Lexical relevance scoring used by SQLite FTS5. graft uses it for two of the three RRF lists (title-BM25 and body-BM25).

  **Content hash** — BLAKE3 fingerprint of a node's content. Stored UNIQUE in `nodes.content_hash`; powers insert idempotency.

  **Cross-encoder (CE)** — A reranker that scores a (query, document) pair jointly, unlike a bi-encoder which scores them independently. graft uses BGE-reranker-v2-m3 when enabled.

  **FTS5** — SQLite's full-text search extension. graft uses it via the `node_fts` virtual table with `unicode61 remove_diacritics 2` tokenizer.

  **Idempotency** — Same input → same output, same side effects. graft inserts are idempotent on `content_hash`: a re-insert returns the existing id with `duplicate: true` and pays zero embedding cost.

  **MISS** — `query` outcome when no candidate passes the gate. Optionally includes a `fallback` top-N for the caller to inspect.

  **MMR (Maximal Marginal Relevance)** — A redundancy-aware ranking that trades off similarity to the query with diversity among results. Controlled by `mmr_lambda` (0 = pure relevance, 1 = pure diversity).

  **MCP (Model Context Protocol)** — Anthropic's protocol for exposing tools to LLM clients. graft ships an MCP server in `integrations/mcp-server/`.

  **NLI (Natural Language Inference)** — Entailment-flavored scoring. graft reuses the CE model with an entailment prompt template when `nli_enabled: true`.

  **Origin (LOCAL / REMOTE / PUSHED)** — `nodes.origin` values used by profile sync. LOCAL = created locally, never pushed. REMOTE = pulled from remote. PUSHED = was LOCAL, now pushed. Delete-detection skips
  LOCAL rows so unflushed work is safe.

  **Profile** — An isolated graft graph: its own SQLite, socket, model copy. Selected via `GRAFT_PROFILE`.

  **RRF (Reciprocal Rank Fusion)** — Score = `Σ 1/(k + rank_i(d))` over multiple ranked lists. graft fuses (cosine, BM25-title, BM25-body) with `k=60` by default.

  **STRONG / WEAK / MISS** — The three outcomes of `query`. STRONG is reusable verbatim; WEAK shows with a confidence banner; MISS triggers fallback.

  **Supersession** — Atomic replacement of an old node by a new one. New node + `SUPERSEDED` flag on old + `SUPERSEDES` edge new→old, all in one transaction.

  **sqlite-vec** — Alex Garcia's SQLite extension for vector search. graft uses its `vec0` virtual table for 1024-dim cosine top-k.

  **UUIDv7** — Time-ordered, dense, 128-bit identifier. graft uses it for `node.id`: sortable by time, no index bloat, no leak of randomness ordering.