  # Quick Start

  This page takes you from zero to a verified hit in ~5 minutes.

  ## 1. Install

  Pick one. Full options in [Installation](Installation).

  ```sh
  # macOS / Linux (Homebrew)
  brew tap AEndrix03/graft https://github.com/AEndrix03/Graft.git
  brew install --HEAD graft

  # Windows (Scoop)
  scoop bucket add graft https://github.com/AEndrix03/Graft
  scoop install graft

  # Anywhere (from source)
  git clone --recurse-submodules https://github.com/AEndrix03/Graft.git
  cd Graft && bash scripts/install.sh    # POSIX
                                         # or: pwsh scripts/install.ps1 on Windows

  The first invocation auto-downloads the BGE-M3 model (~670 MB) to your profile dir. Subsequent runs use the cached copy.

  2. First insert

  graft insert \
    --title "TLS 1.3 0-RTT must not carry idempotent-unsafe POSTs" \
    --body  "0-RTT is replayable. Restrict it to GETs or idempotent paths." \
    --keywords tls,security,http

  You get back something like:

  {
    "ok": true,
    "id_hex": "0192f3e2a4b76e8a9c5d4e3a2b1c9f00",
    "duplicate": false,
    "keyword_edges": 3,
    "semantic_edges": 5
  }

  Three KEYWORD edges (to nodes that share tls, security, http) and five SEMANTIC edges (to nodes whose body cosines above the configured floor).

  3. Hit the cache

  graft query "is 0-RTT replay safe for POST?"

  {
    "level": "STRONG",
    "node": {
      "id_hex": "0192f3e2a4b76e8a9c5d4e3a2b1c9f00",
      "title": "TLS 1.3 0-RTT must not carry idempotent-unsafe POSTs",
      "body":  "0-RTT is replayable. Restrict it to GETs or idempotent paths.",
      "cosine":  0.913,
      "lex_jaccard": 0.62,
      "ce_score": 0.78
    }
  }

  STRONG means the gate (cosine + lexical + optional cross-encoder) passed — reuse the body directly, no LLM call needed. Details in Verify & Gating (Verify-and-Gating).

  4. Miss → fallback

  graft query "how do I quantize GGUF models on Apple Silicon?"

  { "level": "MISS", "fallback": [ /* top-5 closest, unverified */ ] }

  A MISS ships the top-5 closest unverified neighbors as candidates. The agent decides whether to re-prompt the LLM or to widen the search:

  graft retrieve "quantize GGUF Apple Silicon" --top-k 25
  graft explore  "quantize GGUF Apple Silicon" --depth 3 --beam 4

  5. See the graph

  graft view    # builds the SPA on first run, opens browser at 127.0.0.1:9977

  3D layout, click a node to focus, search modes for match/retrieve/explore. See Viewer.

  What's next

  - Hook graft into your agent: Integrations.
  - Tune the gate: Verify & Gating (Verify-and-Gating).
  - Share a graph across machines: Profiles.