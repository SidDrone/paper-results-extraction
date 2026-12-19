# extract
LLM extraction into a validated schema.

Planned files:
- `schema.py`: Pydantic models: `Result(task, dataset, metric, score, model_name, split, source_table, source_row)`, `PaperResults(arxiv_id, results)`
- `prompts.py`: system and user prompts; the table is passed as a grid with its caption
- `clients/api.py`: hosted model client with structured output
- `clients/ollama.py`: local Qwen2.5-7B via Ollama with JSON mode
- `run.py`: extract → validate → one repair retry with the validation error → store
- `normalise.py`: number parsing (%, ±, bold markers), metric direction (higher or lower is better)
