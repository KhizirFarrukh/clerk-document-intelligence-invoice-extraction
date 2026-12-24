# Plan: Clerk (Document Intelligence / Invoice Extraction)

## Objective

**Given:** A scanned document.

**Produce:** structured fields with confidence.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: an upload app with an editable review screen.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: FUNSD forms, CORD receipts and DocVQA (registration). Check each licence.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: OCR and layout

Extract words and boxes.

### Phase 2: LayoutLM

Token classification and key-value linking.

### Phase 3: Donut

OCR-free generation of JSON.

### Phase 4: Confidence gating

Route doubtful fields to review.

### Phase 5: Validate

Totals and date consistency rules.

### Phase 6: Package and write up

- Build the deliverable: an upload app with an editable review screen.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Regex over OCR, LayoutLMv3, Donut.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Field-level F1, exact-document accuracy and the share auto-accepted at a target precision.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| OCR errors cascade | Measure them separately |
| Real documents contain personal data | Use public or synthetic samples only |

## Tools

Python, transformers, Tesseract or PaddleOCR, FastAPI, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: OCR and layout
- [ ] Phase 2: LayoutLM
- [ ] Phase 3: Donut
- [ ] Phase 4: Confidence gating
- [ ] Phase 5: Validate
- [ ] Phase 6: Package and write up
