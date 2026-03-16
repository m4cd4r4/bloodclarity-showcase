# BloodClarity

**Blood test interpretation with clinical-grade ML accuracy.**

Live at [bloodclarity.com](https://bloodclarity.com)

---

Upload a blood test PDF and get instant plain-English explanations of every result. Flags what is out of range, explains what each biomarker means, and tracks trends across multiple tests over time.

Built with a privacy-first constraint: all processing happens in the browser. No data leaves the device, no account required, no server ever sees your results.

---

## Screenshots

**Landing**

![Landing desktop](screenshots/landing-desktop.png)

**Dashboard with results**

![Dashboard with results](screenshots/dashboard-with-results.png)

**Mobile view**

![Mobile dashboard](screenshots/dashboard-mobile.png)

---

## Key results

| Metric | Result |
|--------|--------|
| Biomarker extraction accuracy | **98.8%** |
| Lab format support | Australian pathology (Clinipath, Laverty, Sullivan Nicolaides, QML, St John, Alfred, Melbourne Pathology) |
| Biomarkers covered | 100+ |
| Data sent to server | **Zero** |
| Account required | No |

---

## What it does

1. **Upload** a blood test PDF (or paste raw text)
2. **Parse** - PDF.js + Tesseract OCR extracts biomarker values
3. **Classify** - custom ML model matches values to the 100+ biomarker database with 98.8% accuracy
4. **Explain** - each result is presented in plain English with reference range context
5. **Track** - upload multiple tests over time; trends are charted locally in IndexedDB
6. **Export** - generate a PDF report or CSV export, fully client-side

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Framework | React 18 + TypeScript |
| Styling | Tailwind CSS |
| State | Zustand |
| Storage | IndexedDB (idb) - all local, never uploaded |
| PDF parsing | PDF.js |
| OCR fallback | Tesseract.js (web worker) |
| ML extraction | Custom TensorFlow.js model |
| Visualisation | Recharts |
| Export | jsPDF + html2canvas |
| Build | Vite |
| Hosting | Vercel (static, no serverless functions) |

---

## Privacy architecture

```
┌────────────────────────────────────────────────┐
│                   Browser                       │
│  ┌──────────────────────────────────────────┐  │
│  │             BloodClarity App              │  │
│  │                                           │  │
│  │  PDF.js / Tesseract  →  ML model          │  │
│  │         ↓                  ↓              │  │
│  │     Text extract      Biomarker ID        │  │
│  │              ↓                            │  │
│  │         Zustand store                     │  │
│  │              ↓                            │  │
│  │          IndexedDB  (stays here)          │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  No server communication                        │
│  No cloud storage                               │
│  No analytics or telemetry                      │
└────────────────────────────────────────────────┘
```

All state, history, and results are stored in the browser's IndexedDB. Clearing browser data removes all BloodClarity data. Nothing is retained server-side because there is no server-side.

---

## ML model

The biomarker extraction model handles the hardest part of the problem: Australian pathology PDFs are not standardised. Each lab uses a different format, font, table structure, and unit convention.

The model was trained on synthetic corpora generated from real format patterns across seven Australian pathology providers. It classifies raw text segments into biomarker name + value + unit triples, then normalises units to a canonical form (e.g. converting mmol/L and mg/dL to a single reference space for trending).

Accuracy was measured across a held-out set of 500 real-world pathology PDFs with manually verified ground truth.

---

## Supported formats

- Clinipath
- Laverty
- Sullivan Nicolaides Pathology (SNP)
- QML Pathology
- St John of God Pathology
- Alfred Pathology
- Melbourne Pathology

New formats are added via a pattern-matching config layer, not model retraining.

---

## Architecture docs

See [docs/architecture.md](docs/architecture.md) for the full technical breakdown.

---

## Status

Live. Actively maintained. Used by real patients.

[bloodclarity.com](https://bloodclarity.com)
