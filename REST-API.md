# REST API

  Disabled by default. Enable with `http.enabled: true` in `config.yaml`. Bound to `127.0.0.1:9977` unless `http.allow_remote: true` (and either `auth_token` set or `tls_terminated_externally: true`).

  All `/v1/*` write endpoints require Bearer auth when `http.auth_token` is set. Read endpoints can be allowed via a separate `readonly_token`. `GET /v1/healthz` is always unauthenticated.

  ## Quick test

  ```sh
  curl -s 127.0.0.1:9977/v1/healthz
  # {"status":"ok","version":"0.1.0-alpha.1"}

  Endpoints

  GET /v1/healthz

  Liveness probe. Returns 200 {"status":"ok","version":"..."}. Always unauthenticated.

  GET /v1/match?text=...

  Cache lookup (alias for query). Returns STRONG/WEAK/MISS structure.

  curl -s "127.0.0.1:9977/v1/match?text=tls+0-rtt"

  GET /v1/search?text=...&top_k=25

  Hybrid retrieve via RRF.

  curl -s "127.0.0.1:9977/v1/search?text=embedding+model&top_k=10"

  GET /v1/explore?text=...&depth=3&beam=4&keywords=k1,k2

  Beam search. All numeric params optional.

  GET /v1/classify?text=...

  Suggest 3–6 keywords for a draft.

  GET /v1/nodes/{id_hex}

  Fetch a node by id (HTTP alias for get).

  GET /v1/view

  Full graph dump for the viewer: 3D coordinates (Rademacher projection of 1024-dim embeddings), node metadata, edges.

  Respects http.view_anonymize (strip titles) and http.view_keyword_scope (RBAC-lite).

  POST /v1/insert

  Create a node.

  curl -X POST 127.0.0.1:9977/v1/insert \
    -H "Authorization: Bearer $GRAFT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "title": "TLS 1.3 0-RTT must not carry idempotent-unsafe POSTs",
      "body":  "0-RTT is replayable. Restrict it to GETs.",
      "keywords": ["tls","security","http"]
    }'

  Returns 201 Created with {id_hex, duplicate, keyword_edges, semantic_edges}.

  DELETE /v1/nodes/{id_hex}

  Hard delete. Off by default (endpoint_delete: false). Enable explicitly:

  http:
    endpoint_delete: true

  Auth model

  - Bearer token: Authorization: Bearer <TOKEN>. Required for all /v1/* if auth_token is set. Compared in constant time.
  - Read-only token: A second token (readonly_token) granting GETs only. Useful for viewer or dashboards.
  - CSRF defense: Origin / Referer validated on writes when auth is on. Browsers send Origin; CLI / curl skip the check naturally.
  - Per-endpoint disable: Each endpoint has its own endpoint_*: false toggle. Useful to neuter inserts in a read-only deployment.
  - Loopback-only by default: Refuses non-loopback bind unless allow_remote: true AND (token OR tls_terminated_externally).

  Per-endpoint flags

  ┌───────────────────────┬───────────────────┬─────────┬───────┐
  │       Endpoint        │   Flag (http.…)   │ Default │ Auth  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/healthz           │ always on         │ —       │ none  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/match             │ endpoint_match    │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/search            │ endpoint_search   │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/explore           │ endpoint_explore  │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/classify          │ endpoint_classify │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/nodes/{id} GET    │ (implicit)        │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/view              │ endpoint_view     │ true    │ read  │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/insert            │ endpoint_insert   │ true    │ write │
  ├───────────────────────┼───────────────────┼─────────┼───────┤
  │ /v1/nodes/{id} DELETE │ endpoint_delete   │ false   │ write │
  └───────────────────────┴───────────────────┴─────────┴───────┘

  Error format

  {
    "ok":    false,
    "error": { "code": 400, "msg": "missing required field 'title'" }
  }

  Standard HTTP status codes apply (401/403 for auth, 404 for not-found, 409 for conflict, 429 if a rate limit is hit, 500 for server error).