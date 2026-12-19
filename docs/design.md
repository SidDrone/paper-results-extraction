# Design

```
arXiv listing ──► ingest (PDF → text + tables) ──► router ──► extractor (local | API)
                                                        │
                                       validate + repair retry (Pydantic)
                                                        │
                                       PostgreSQL (results + provenance)
                                                        │
                                       FastAPI ──► React leaderboard
```

**Provenance first.** Every stored number keeps its paper, table and row, so any leaderboard entry can be traced back to the exact cell it came from.

**Two models, one schema.** The local and API extractors share the schema, prompts and validator, so their outputs are directly comparable and the router can swap freely between them.

**The answer key is separate from the pipeline.** The Papers with Code archive is used only in `eval/`. The pipeline never sees it, so the scores aren't contaminated.
