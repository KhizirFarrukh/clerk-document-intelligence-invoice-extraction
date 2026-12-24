# Document Intelligence / Invoice Extraction

**Project name:** Clerk
**Category:** Document AI
**Difficulty:** Advanced

## Overview

Extract structured fields from scanned invoices and receipts with LayoutLM and an OCR-free Donut model. Covers spatial-text embeddings, key-value linking, and per-field confidence gating for human review.

## Motivation

Invoices and receipts are still typed in by hand, slowly and with errors.

## Problem definition

- **Input:** A scanned document
- **Output:** structured fields with confidence

## Data

FUNSD forms, CORD receipts and DocVQA (registration). Check each licence.

- <https://guillaumejaume.github.io/FUNSD/>
- <https://huggingface.co/datasets/naver-clova-ix/cord-v2>
- <https://www.docvqa.org/>

## Approach

- **OCR and layout:** Extract words and boxes.
- **LayoutLM:** Token classification and key-value linking.
- **Donut:** OCR-free generation of JSON.
- **Confidence gating:** Route doubtful fields to review.
- **Validate:** Totals and date consistency rules.

**Models compared:** Regex over OCR, LayoutLMv3, Donut.

## How success is measured

Field-level F1, exact-document accuracy and the share auto-accepted at a target precision.

## Challenges

- OCR errors cascade.
- Real documents contain personal data.

## Deliverable

An upload app with an editable review screen.

## Technology

Python, transformers, Tesseract or PaddleOCR, FastAPI, Streamlit

## Possible extensions

- Learn from reviewer corrections.
