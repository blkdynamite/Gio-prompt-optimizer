# Retrieval eval results

Golden set: **77 queries** (gio 27, click 25, express 25; every referenced path
validated against the pinned repos). **Lexical BM25 always builds and is what you get with zero installs** (the default
`model2vec` backend falls back to it automatically): it needs no installs or model downloads, it was the fastest ranker by 5–40×, and in the
embedding comparison it was not beaten by hybrid fusion (see
[Design decision: why lexical comes first](#design-decision-why-lexical-comes-first)).
The lexical row is re-verified in CI on every push via the `retrieval-eval` job in
[`.github/workflows/benchmark.yml`](../.github/workflows/benchmark.yml), which fails
the build below 80% hit@5 and uploads the regenerated report as the
`retrieval-report` artifact.

## Lexical baseline (77 queries)

Generated 2026-09-06 at commit `631985c` — `python3 scripts/eval_retrieval.py --backends none`
(re-run at the current HEAD; the golden set has 27 gio, 25 click, 25 express queries).

| config | hit@1 | hit@5 | MRR@10 | tokens-to-task | ctx-tokens@5 | p50 ms | p95 ms |
|---|---|---|---|---|---|---|---|
| lexical (BM25) | 64% | 87% | 0.74 | 557 | 1565 | 19 | 26 |

### hit@5 by query type

| config | conceptual | cross-file | identifier |
|---|---|---|---|
| lexical (BM25) | 84% | 100% | 100% |

## Design decision: why lexical comes first

The embedding comparison (28 queries, all backends) found:

- **Lexical BM25 is remarkably strong** and 5–40× faster than any embedding config.
- Among embedding backends, **fastembed** was best and **model2vec** weakest.
- **Hybrid fusion did not beat the best single ranker.** That is a property of
  equal-weight RRF, not a bug (see `references/fusion-analysis.md`).

The gaps were within noise at n=28, so lexical stays the guaranteed baseline: zero
installs, the lowest latency, and quality that matched the others. Embeddings remain
an opt-in for vocabulary-mismatch queries.

### Re-running the embedding comparison on the 77-query set

The embedding backends download models from Hugging Face once, so run this on any
machine with access to it (Colab works):

```bash
pip install -r scripts/requirements-semantic-full.txt
python3 scripts/eval_retrieval.py --backends model2vec,fastembed,st --out eval/RESULTS.md
```

Methodology: every metric above is deterministic and locally reproducible — no
LLM, no API keys, no cost. `tokens-to-task` estimates tokens (chars/4) an agent
reads down the ranked list before the first relevant chunk; latency is
cold-CLI end-to-end (index load + backend load included). Relevance labels live
in `eval/golden_queries.jsonl`; external repos are pinned in `eval/repos.json`.
LLM-judged answer quality is a separate, opt-in harness in `eval/promptfoo/`.
