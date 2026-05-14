# Configuration

  graft reads YAML at startup. By default `./config.example.yaml`, but the daemon accepts `--config <path>`. The recommended location after install is `~/.graft/config.yaml`.

  Every field maps 1:1 to a C struct field in `include/graft/config.h`. Below is the canonical reference, grouped by section, with defaults and meaning.

  ## `daemon`

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `socket_path` | string | `/tmp/graft.sock` (POSIX) | AF_UNIX socket the CLI dials. Forced 0600. |
  | `db_path` | string | `~/.graft/profiles/<profile>/graft.db` | SQLite file. Forced 0600 on POSIX. Encryption-at-rest is opt-in via `GRAFT_DB_KEY` env var (requires SQLCipher build). |

  ## `embedding`

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `model_path` | string | `./models/bge-m3.gguf` | GGUF embedding model. 1024-dim, 8192-token, multilingual. |
  | `threads` | int | `4` | CPU worker threads. Range [1, physical-cores]. |
  | `ctx_size` | int | `8192` | Max tokens per encode call. Lowering truncates long inputs. |
  | `hardware_accel` | bool | `false` | Try GPU offload (CUDA/ROCm). Falls back to CPU on failure. |

  ## `verification`

  The gate that decides STRONG/WEAK/MISS. See [Verify & Gating](Verify-and-Gating).

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `cross_encoder_enabled` | bool | `false` | Enable BGE-reranker-v2-m3 cross-encoder rerank. |
  | `cross_encoder_model_path` | string | — | GGUF path of the cross-encoder model. Required if enabled. |
  | `nli_enabled` | bool | `false` | Second CE pass with entailment template. Requires `cross_encoder_enabled`. |
  | `nli_prompt_template` | string | (default Q/A) | Template with `{document}` + `{query}` substitution. |
  | `lex_strong_min_vec` | float | `0.7` | Lex path: min cosine to qualify for STRONG. |
  | `sem_strong_min_vec` | float | `0.75` | Sem path: min cosine to qualify for STRONG. |
  | `sem_strong_lex_margin` | float | `0.015` | Sem path: how much sem must beat lex. |
  | `use_fused_gate` | bool | `false` | Switch from two-path gate to a single fused score. |
  | `strong_min_fused` | float | `0.70` | Fused STRONG floor. |
  | `weak_min_fused` | float | `0.50` | Fused WEAK floor. |

  ## `cache`

  Hit-level gating shortcuts (used by `query`).

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `strong_hit_min_ce` | float | `0.6` | CE floor for STRONG. |
  | `strong_hit_min_lex` | float | `0.15` | Lex (trigram Jaccard) floor for STRONG. |
  | `weak_hit_min_vec` | float | `0.85` | Cosine floor for WEAK. |
  | `min_lex_overlap` | float | `0.05` | Hard lex floor both paths must clear. |

  ## `retrieval`

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `top_k` | int | `25` | Default candidate count for `retrieve` / `search`. |
  | `rrf_k_const` | int | `60` | Reciprocal Rank Fusion constant (Cormack et al.). |
  | `query_fallback_top_k` | int | `5` | Fallback cap when `query` MISSes. |

  ## `rerank`

  Optional second-stage fusion over RRF output.

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `enabled` | bool | `false` | Rerank top-N of `retrieve` with weighted fusion. |
  | `top_k` | int | `25` | How many RRF candidates to rerank. |
  | `w_vec` | float | `0.30` | Weight on cosine. |
  | `w_lex` | float | `0.25` | Weight on BM25. |
  | `w_ce` | float | `0.45` | Weight on cross-encoder. |
  | `w_nli` | float | `0.0` | Weight on NLI score. |

  ## `edges`

  How insert wires the graph.

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `edge_keyword_min` | float | `0.5` | Min score for a KEYWORD edge to be created. |
  | `edge_semantic_min` | float | `0.6` | Min cosine for a SEMANTIC edge. |
  | `edge_keyword_topk` | int | `5` | Max KEYWORD edges per new node. |
  | `edge_semantic_topk` | int | `20` | Max SEMANTIC edges per new node. |
  | `mmr_lambda` | float | `0.7` | MMR redundancy penalty during edge selection. |

  ## `explore`

  Beam search defaults.

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `default_beam` | int | `4` | Beams kept per expansion. |
  | `default_depth` | int | `3` | Number of hops. |
  | `decay_gamma` | float | `0.85` | Depth penalty base (score · γ^step). |
  | `alpha` | float | `0.5` | Weight on cosine vs edge-weight in beam scoring. |

  ## `http`

  REST + viewer surface. Disabled by default.

  | Field | Type | Default | Meaning |
  |---|---|---|---|
  | `enabled` | bool | `false` | Master switch. |
  | `bind` | string | `127.0.0.1` | Listen address. |
  | `port` | int | `9977` | TCP port. |
  | `allow_remote` | bool | `false` | Permit non-loopback bind. Requires token or TLS upstream. |
  | `tls_terminated_externally` | bool | `false` | Operator attestation for HTTPS proxy. |
  | `auth_token` | string | — | Bearer token, full access. Env `GRAFT_HTTP_AUTH_TOKEN` overrides. |
  | `readonly_token` | string | — | Bearer token, GETs only. |
  | `view_anonymize` | bool | `false` | Strip titles from `/v1/view` output. |
  | `view_keyword_scope` | string | — | Restrict `/v1/view` to nodes carrying this keyword (RBAC-lite). |
  | `endpoint_match` | bool | `true` | Enable `/v1/match`. |
  | `endpoint_search` | bool | `true` | Enable `/v1/search`. |
  | `endpoint_explore` | bool | `true` | Enable `/v1/explore`. |
  | `endpoint_classify` | bool | `true` | Enable `/v1/classify`. |
  | `endpoint_insert` | bool | `true` | Enable `POST /v1/insert`. |
  | `endpoint_delete` | bool | `false` | Enable `DELETE /v1/nodes/{id}` (off by default for safety). |
  | `endpoint_view` | bool | `true` | Enable `/v1/view`. |
  | `viewer_path` | string | `viewer/dist` | Where the SPA bundle lives. |

  ## Environment variables that override config

  | Env var | Override |
  |---|---|
  | `GRAFT_PROFILE` | Active profile name. |
  | `GRAFT_HTTP_AUTH_TOKEN` | Replaces `http.auth_token`. |
  | `GRAFT_DB_KEY` | Encryption passphrase (SQLCipher build only). |
  | `GRAFT_HOME` | Override default profile root (`~/.graft`). |
  | `GRAFT_GPU` | `cuda` / `hip` / `none` for installer. |

  ## Minimal example

  ```yaml
  daemon:
    db_path: ~/.graft/profiles/default/graft.db
  embedding:
    model_path: ~/.graft/profiles/default/models/bge-m3.gguf
  http:
    enabled: true
    auth_token: change-me

  That's enough to bring up a daemon, accept CLI calls on the default socket, and accept authenticated HTTP on 127.0.0.1:9977.