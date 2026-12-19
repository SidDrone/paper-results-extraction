# eval
Score extraction against the Papers with Code archive.

Planned files:
- `load_pwc.py`: read `pwc-archive/evaluation-tables` and `papers-with-abstracts`; join to arXiv IDs
- `split.py`: dev/test split by paper, frozen and committed (`splits/dev.txt`, `splits/test.txt`) before any extraction run
- `aliases.py`: task, dataset and metric aliases mined from the archive's own name variants
- `match.py`: tuple matching: normalised task, dataset and metric; score equal at the precision the paper reports
- `score.py`: tuple-level and per-field precision, recall and F1, with bootstrap intervals over papers
- `audit.py`: sample misses for hand review, to separate extraction errors from answer-key errors
