# ingest
Fetch papers and turn PDFs into text and tables the extractor can read.

Planned files:
- `arxiv_listing.py`: daily new-submission listing for cs.LG, cs.CL, cs.CV and stat.ML via the arXiv API, rate-limited
- `download.py`: PDF fetch with retries and a content-hash cache
- `pdf_text.py`: page text with reading order kept (PyMuPDF)
- `pdf_tables.py`: table regions → row/column grids, merged headers flattened, captions kept
- `backfill.py`: one-off pull of the papers in the evaluation set
