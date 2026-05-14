# Verify & Gating

  This is the heart of `graft query`. The gate decides whether the top-1 candidate is **STRONG enough to reuse**, **WEAK (banner)**, or a **MISS** that requires fallback / new work.

  ## The three signals

  1. **Cosine** — dot product of L2-normalized BGE-M3 embeddings. Range `[-1, 1]`, in practice `[0, 1]`.
  2. **Lexical Jaccard** — character-trigram set similarity between query text and candidate title. Cheap, catches paraphrase failures of cosine.
  3. **Cross-encoder** *(optional)* — BGE-reranker-v2-m3 on (query, title+body) pair. Range `[0, 1]`.
  4. **NLI** *(optional)* — same CE model, entailment-flavored prompt: "Does X entail Y?". Range `[0, 1]`.

  ## Two gating modes

  ### Two-path (default)

  A candidate enters STRONG via **either** path:

  - **Lex path**: `lex >= 0.15` AND `cosine >= lex_strong_min_vec` (default `0.7`).
  - **Sem path**: `lex >= 0.05` AND `cosine >= sem_strong_min_vec` (default `0.75`) AND `cosine − lex >= sem_strong_lex_margin` (default `0.015`).

  If neither path qualifies for STRONG but `cosine >= weak_hit_min_vec` (default `0.85`): **WEAK**.

  Else: **MISS**.

  ### Fused gate (opt-in)

  Set `verification.use_fused_gate: true`. Score is computed as a weighted sum (`rerank.w_*` are reused).

  - `score >= strong_min_fused` (default `0.70`): **STRONG**.
  - `score >= weak_min_fused` (default `0.50`): **WEAK**.
  - Else: **MISS**.

  ## When to enable the cross-encoder

  - Your corpus has many lexically similar titles with subtly different meanings (legal text, configuration knobs, fine-grained API docs).
  - You see WEAK hits that "look right" but are off-topic on closer reading.
  - You can spare 50–200 ms per query.

  Enable:

  ```yaml
  verification:
    cross_encoder_enabled: true
    cross_encoder_model_path: ~/.graft/profiles/default/models/bge-reranker-v2-m3.gguf

  The cross-encoder is shipped and working as of this release. Earlier README versions called it a stub — that's no longer accurate.

  NLI on top of CE

  Adds an entailment-flavored second pass. Useful for QA-style queries ("does X entail Y?").

  verification:
    cross_encoder_enabled: true
    nli_enabled: true
    nli_prompt_template: |
      Question: {query}
      Answer:   {document}
      Does the answer above directly answer the question?

  Tuning the gate

  Start permissive, tighten as you accumulate STRONG hits you reject manually.

  ┌─────────────────────────────────────────┬────────────────────────────────────────┐
  │                 Symptom                 │              Knob to try               │
  ├─────────────────────────────────────────┼────────────────────────────────────────┤
  │ Too many false STRONGs (wrong topic)    │ raise sem_strong_min_vec (0.75 → 0.80) │
  ├─────────────────────────────────────────┼────────────────────────────────────────┤
  │ Too many MISSes on real topical matches │ lower lex_strong_min_vec (0.7 → 0.6)   │
  ├─────────────────────────────────────────┼────────────────────────────────────────┤
  │ WEAK is too noisy                       │ raise weak_hit_min_vec (0.85 → 0.90)   │
  ├─────────────────────────────────────────┼────────────────────────────────────────┤
  │ Paraphrase matches missed               │ enable cross-encoder                   │
  ├─────────────────────────────────────────┼────────────────────────────────────────┤
  │ QA-style misses entailment              │ enable NLI on top                      │
  └─────────────────────────────────────────┴────────────────────────────────────────┘

  Score percentiles

  graft stats reports the empirical cosine distribution for query_top1 and insert_topk. Use those percentiles to set thresholds:

  query_top1:  p50=0.71  p75=0.82  p90=0.88  p95=0.91  p99=0.94

  Reading: at this corpus' scale, sem_strong_min_vec=0.82 would auto-STRONG the top 25% of queries.