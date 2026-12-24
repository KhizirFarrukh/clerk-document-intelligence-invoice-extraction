# Clerk: Document Intelligence / Invoice Extraction

Extract structured fields from scanned invoices and receipts with LayoutLM and an OCR-free Donut model. Covers spatial-text embeddings, key-value linking, and per-field confidence gating for human review.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Invoices and receipts are still typed in by hand, slowly and with errors.

| | |
|---|---|
| **Input** | A scanned document |
| **Output** | structured fields with confidence |
| **Category** | Document AI |
| **Difficulty** | Advanced |

## Planned work

1. **OCR and layout**
2. **LayoutLM**
3. **Donut**
4. **Confidence gating**
5. **Validate**

The end product: an upload app with an editable review screen.

## Data

FUNSD forms, CORD receipts and DocVQA (registration). Check each licence.

- <https://guillaumejaume.github.io/FUNSD/>
- <https://huggingface.co/datasets/naver-clova-ix/cord-v2>
- <https://www.docvqa.org/>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd clerk-document-intelligence-invoice-extraction
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, transformers, Tesseract or PaddleOCR, FastAPI, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
