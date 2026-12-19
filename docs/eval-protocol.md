# Evaluation protocol

1. **Paper set:** papers in `pwc-archive/evaluation-tables` with an arXiv ID, a retrievable PDF and at least one result.
2. **Split:** dev/test by paper, fixed seed, committed before the first extraction run. Tuning (prompts, aliases, router thresholds) uses dev only. Test is run once per reported configuration.
3. **Unit:** a result tuple (task, dataset, metric, score).
4. **Match:** task, dataset and metric equal after normalisation and alias mapping; score equal at the paper's reported precision. A per-field breakdown shows where errors come from.
5. **Metrics:** tuple-level precision, recall and F1; per-field accuracy; cost and latency per paper. Bootstrap intervals over papers.
6. **Answer-key audit:** hand-check a random sample of misses and label each as an extraction error, an answer-key error or ambiguous. Report the rates.
7. **Comparisons:** API model vs local model vs routed, on the same test papers.
