# Smart PDF Analyzer

**A Python web app for exploring PDF documents using classical natural language processing (NLP).**

[![Open live demo](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://smart-pdf-analyser.streamlit.app/)
[![Tests](https://github.com/Jas-sre/smart-pdf-analyser/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Jas-sre/smart-pdf-analyser/actions/workflows/tests.yml)
![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
[![MIT License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Upload a text-based PDF to view document statistics, find its most relevant passages using BM25 search, and extract key sentences. Built from scratch as a CS50 final project, without AI APIs, pre-trained language models, or embedding models.

## Live demo

[**Try Smart PDF Analyzer →**](https://smart-pdf-analyser.streamlit.app/)

1. Upload a PDF with extractable English text.
2. Choose **Statistics**, **Smart Search**, or **Key Sentences**.
3. Explore the results and use the original page numbers to locate relevant passages.

![Live Smart PDF Analyzer statistics dashboard showing two pages, 76 words, reading time and the top document keywords](https://github.com/user-attachments/assets/65940dfc-7b64-4303-a3dc-200530ef34a0)

*Actual live app screenshot using a synthetic two-page PDF about renewable energy.*

## Features

| Feature | What it does |
| --- | --- |
| Document statistics | Pages, words, sentences, characters, average words per page and estimated reading time. |
| Page statistics | Per-page word, sentence and character counts with top keywords. |
| Keyword extraction | Identifies useful document-wide and per-page terms using keyword frequency and TF-IDF-style scoring. |
| BM25 search | Ranks source sentences against a text query, retaining their page numbers and relevance scores. |
| Extractive summary | Surfaces sentences that overlap with the document's most important keywords. |
| PDF preview | Lets you view the uploaded PDF alongside your analysis. |
| Session controls | Start a new analysis or clear cached results. |

## How it works

```mermaid
flowchart LR
    A["PDF upload"] --> B["Extract page text<br/>pypdf"]
    B --> C["Tokenize & normalize"]
    C --> D["Document statistics"]
    C --> E["TF-IDF-style keywords"]
    C --> F["BM25 sentence ranking"]
    E --> G["Extract key sentences"]
    D --> H["Streamlit results"]
    F --> H
    G --> H
```

- **Normalization:** lowercasing, punctuation stripping, English stop-word filtering and a basic plural stemmer (e.g. `forms` → `form`).
- **Keyword scoring:** sublinear term frequency with an approximate sentence-level IDF calculation.
- **BM25 ranking:** term-frequency saturation, length normalization and smoothed inverse document frequency, with `k1=1.5` and `b=0.75`.
- **Extractive summaries:** rank original sentences by overlap with top document keywords; the app does not generate new text.
- **Caching:** Streamlit caches repeated calculations and uses session state to retain the current analysis.

## Technology stack

- **Python** — application and NLP implementation
- **Streamlit** — interactive web interface
- **pypdf** — PDF text extraction
- **pandas** — tabular page statistics
- **pytest** — automated unit tests

## Running locally

Requires Python **3.12 or later**.

```bash
git clone https://github.com/Jas-sre/smart-pdf-analyser.git
cd smart-pdf-analyser

python -m venv .venv
source .venv/bin/activate      # Linux / macOS
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt
python -m streamlit run project.py
```

Open [http://localhost:8501](http://localhost:8501) and upload a PDF. The repository includes `pdf-test.pdf` for experimentation.

### Tests

```bash
python -m pytest -q
```

The existing test suite covers word normalization, keyword extraction, reading-time formatting, per-page statistics and document-level aggregation. GitHub Actions runs these tests on Python 3.12 for code and dependency changes, including pull requests to `main`.

## Project structure

```text
smart-pdf-analyser/
├── project.py                    # PDF extraction, statistics and Streamlit UI
├── nlp.py                        # NLP and search algorithms
├── test_smart_pdf_analyser.py    # pytest unit tests
├── requirements.txt              # Python dependencies
├── pdf-test.pdf                  # Sample PDF
├── LICENSE
└── README.md
```

### Core functions

- `extract_pages`, `get_page_stats`, `get_document_stats`, `format_reading_time` (`project.py`) handle PDF extraction and document analysis.
- `normalize_word`, `get_keywords`, `compute_tfidf`, `bm25_search`, `get_key_sentences` (`nlp.py`) underpin the NLP and search features.

## Design decisions

I wanted this project to be self-contained and understandable from first principles. Implementing classical NLP myself helped me understand how relevance scoring works rather than relying on a black-box API.

- **Why Streamlit?** It let me build an interactive interface in Python rather than needing a separate frontend.
- **Why BM25?** In my initial TF-IDF and cosine-similarity experiments, highly frequent terms could dominate results. BM25 gives repeated terms diminishing returns and accounts for sentence length.
- **Why simple stemming?** A lightweight plural rule keeps the algorithm dependency-free, although it is not a full stemmer.
- **Why caching?** Widget interactions rerun Streamlit scripts; caching avoids unnecessary recomputation.

## Known limitations

- One uploaded PDF at a time.
- English-focused tokenization and a simple plural rule.
- Text-based PDFs only; scanned PDFs need OCR first.
- Basic sentence splitting can mishandle abbreviations and initials.
- Keyword-based search is lexical, not semantic or generative Q&A.
- The TF-IDF-style document keyword scorer is an approximation rather than a full corpus-level implementation.

## What I learned

Implementing TF-IDF and BM25 from scratch deepened my understanding of classical NLP, algorithm debugging and caching. Writing unit tests helped me catch problems with token filtering and document statistics, while the reading-time formatter and page-level results made the application easier to use.

## License and acknowledgments

MIT License. See [LICENSE](LICENSE).

- [CS50](https://cs50.harvard.edu/) — inspiration and structured learning.
- Robertson, S. & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.*
