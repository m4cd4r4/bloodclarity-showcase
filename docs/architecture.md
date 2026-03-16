# BloodClarity - Architecture

## Overview

BloodClarity is a single-page application that runs entirely in the browser. The constraint "no data leaves the device" is architectural - there is no backend API, no database, no telemetry endpoint. This is not a configuration option; it is the design.

---

## Data flow

```
User uploads PDF
       ↓
PDF.js text extraction
       ↓
Tesseract.js OCR (for scanned PDFs)
       ↓
ML classifier (DeBERTa-v3 NER via ONNX Runtime Web)
       ↓
Biomarker triples: { name, value, unit }
       ↓
Unit normalisation
       ↓
Zustand store (in-memory)
       ↓
IndexedDB persistence (browser-local)
       ↓
React UI render
```

At no point does data leave the browser. The Vercel hosting serves only static assets - HTML, JS, and the ML model weights. Once loaded, the application operates offline.

---

## PDF parsing pipeline

Australian pathology PDFs arrive in two forms:

**Digital PDFs** - PDF.js extracts structured text. The raw text is passed to the ML model as token sequences.

**Scanned PDFs** - PDF.js renders pages to canvas. Tesseract.js runs OCR on the canvas images via a Web Worker to avoid blocking the main thread. The OCR output is then processed the same way as digital text.

Both paths produce the same intermediate representation: a list of raw text segments with approximate positional data (line, column estimate).

---

## ML extraction model

### Problem

No single parsing strategy covers all Australian pathology formats. Each lab uses different:
- Table structures (some use HTML-like tables, some use plain whitespace-delimited columns)
- Unit conventions (mmol/L vs mg/dL, U/L vs IU/L)
- Biomarker names (e.g. "Haemoglobin" vs "Hgb" vs "Hb")
- Reference range formats (`3.5 - 5.5` vs `3.5-5.5` vs `[3.5, 5.5]`)

### Approach

DeBERTa-v3 fine-tuned as a Named Entity Recognition (NER) model, running in-browser via ONNX Runtime Web. The model identifies biomarker name, raw value, and raw unit as entities within the tokenised text sequence.

A page classifier runs first to skip non-results pages (cover letters, consent forms, billing pages), so the NER model only processes relevant content.

A post-processing layer handles:
- Unit normalisation to canonical form for trending
- Reference range extraction and parsing
- Confidence scoring (low-confidence extractions flagged for user review)

### Accuracy

**99.58% F1 score** measured across 85 real-world pathology PDFs from 14 regions, with manually verified ground truth annotations.

---

## Biomarker database

163+ biomarkers across 24 categories:

- Full Blood Count (FBC/CBC)
- Metabolic panel (glucose, HbA1c, insulin)
- Lipids (cholesterol, HDL, LDL, triglycerides)
- Liver function (ALT, AST, GGT, bilirubin, albumin)
- Kidney function (creatinine, eGFR, urea)
- Thyroid (TSH, T3, T4)
- Iron studies (serum iron, ferritin, transferrin, TIBC)
- Vitamins and minerals (B12, folate, D, zinc, magnesium)
- Hormones (testosterone, oestradiol, FSH, LH, prolactin, DHEA-S)
- Inflammatory markers (CRP, ESR)
- Electrolytes (sodium, potassium, chloride, bicarbonate)

Each entry includes:
- Canonical name and common aliases
- Reference ranges by age group and sex (where clinically relevant)
- Plain-English explanation of function
- Plain-English interpretation of high/low results
- Unit variants and conversion factors

---

## Storage

All persistence uses IndexedDB via the `idb` library. Three object stores:

| Store | Contents |
|-------|----------|
| `uploads` | Original PDF metadata (filename, date, upload ID) - not the file itself |
| `results` | Parsed biomarker results keyed by upload ID |
| `settings` | User preferences (unit system, display options) |

The PDF binary is not stored. Only the extracted results are persisted.

---

## State management

Zustand store with four slices:

- `uploads` - list of processed uploads
- `activeUpload` - currently selected upload ID
- `results` - all parsed biomarker data indexed by upload ID
- `ui` - view state (active tab, modal open, etc.)

State hydrates from IndexedDB on load. All mutations write through to IndexedDB immediately.

---

## Export

Three export formats, all generated client-side:

**PDF report** - jsPDF + html2canvas renders the current dashboard view to a PDF. Includes the BloodClarity branding, result tables, and trend charts if multiple uploads exist.

**CSV** - raw biomarker data as a flat CSV. One row per biomarker per upload.

**JSON** - full structured export of all uploads and results in a documented schema. Can be re-imported to restore a session.

---

## Build and deployment

Built with Vite. Output is a static bundle of HTML, CSS, JS, and the ML model weights file.

Deployed to Vercel as a static site. No serverless functions, no API routes. The entire application is the static bundle.

The ONNX model weights are served from the same static bundle and cached by the browser after first load.

---

## Security notes

- No authentication surface (no accounts, no sessions)
- No API endpoints (no injection vectors)
- No external runtime dependencies after initial load
- CSP headers set via `vercel.json` - no inline scripts, no eval
- HTTPS enforced
- No cookies (nothing to protect)

The threat model is narrow: the only sensitive data is the user's blood test results, and those never leave the browser.
