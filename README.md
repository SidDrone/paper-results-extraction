# paper-results-extraction

Extract benchmark results (task, dataset, metric, score) from ML papers with LLMs, score the extraction against an independent answer key, and serve the results as a searchable leaderboard.

Papers with Code used to maintain these tables by hand and by community edits. It shut down in July 2025, and its last snapshot survives on Hugging Face as [`pwc-archive`](https://huggingface.co/pwc-archive). This project uses that snapshot as **ground truth** for papers it covers, and the extraction pipeline to keep the tables growing for papers it doesn't.

**Status: in progress.**

## What it does
1. **Ingest:** a daily arXiv listing (cs.LG, cs.CL, cs.CV, stat.ML) → PDFs → text and tables.
2. **Extract:** an LLM fills a validated Pydantic schema, one record per reported result: task, dataset, metric, score, model name, and the table/line it came from. Invalid output gets one repair retry with the validation error.
3. **Evaluate:** tuple-level precision, recall and F1 against `pwc-archive/evaluation-tables`, on a test split frozen before any tuning.
4. **Route:** a local open model (Qwen2.5-7B via Ollama) handles most papers; only papers with dense results tables go to an API model. Cost and latency are logged per paper.
5. **Serve:** PostgreSQL → FastAPI → a React/TypeScript leaderboard (task → dataset → metric), with state-of-the-art-over-time charts and a link back to the source table for every number.

## Layout
```
ingest/    arXiv listing, PDF download, text + table extraction
extract/   schema, prompts, model clients (API + Ollama), repair retry
eval/      pwc-archive loader, name normalisation, matching rules, tuple F1
routing/   dense-table detector, router, cost accounting
api/       FastAPI service over PostgreSQL
web/       React + TypeScript (Vite) leaderboard
infra/     AWS deployment
docs/      design notes and the evaluation protocol
```

## Evaluation protocol
- **Answer key:** `pwc-archive/evaluation-tables` joined to arXiv IDs via `papers-with-abstracts`. Keep papers with at least one result and an available PDF.
- **Split:** dev / test, frozen and committed before the first extraction run. All tuning happens on dev.
- **Match rule:** task, dataset and metric must match after normalisation (case, punctuation, known aliases from the archive's own variants); score must match to the precision the paper reports. Score `F1` over tuples, and report each field separately so errors can be attributed.
- **Known limits:** the archive is community-edited and frozen at July 2025. Spot-check a sample of "misses" by hand to separate extraction errors from answer-key errors, and report that rate.

## Plan
- [ ] Load the archive, build the paper set, freeze the dev/test split
- [ ] PDF → text + tables; inspect failure cases (multi-column tables, merged headers)
- [ ] Pydantic schema + extraction prompt + repair retry
- [ ] Matching rules and tuple F1; baseline with an API model
- [ ] Improve: table-aware parsing, dataset/metric name normalisation
- [ ] Local Qwen2.5-7B via Ollama: F1, latency, cost against the API model
- [ ] Routing rule (dense tables → API); cost per 1,000 papers
- [ ] PostgreSQL schema; daily arXiv ingest job
- [ ] FastAPI endpoints; React leaderboard and charts
- [ ] Deploy on AWS; CI on GitHub Actions
- [ ] Write up results in `docs/results.md`

## Licence
Code: MIT. The Papers with Code archive is CC-BY-SA-4.0; derived tables keep that licence and attribution.
