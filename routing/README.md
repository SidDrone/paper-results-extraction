# routing
Send each paper to the cheapest model that handles it well.

Planned files:
- `features.py`: per-paper signals: number of tables, cells per table, merged headers, numeric density
- `router.py`: rule (later, a small classifier) choosing local vs API, tuned on dev only
- `costs.py`: token counts → cost per paper; latency per paper; totals per 1,000 papers
