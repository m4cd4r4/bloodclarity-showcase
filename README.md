# BloodClarity

**Blood test interpretation. 31 international lab formats. 100% free. 100% private.**

Live at [bloodclarity.com](https://bloodclarity.com)

![Status](https://img.shields.io/badge/status-Production-green.svg?style=flat-square)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local-purple.svg?style=flat-square)
![Price](https://img.shields.io/badge/price-Free-brightgreen.svg?style=flat-square)
![Formats](https://img.shields.io/badge/formats-31%20International-blue.svg?style=flat-square)

---

Upload a blood test PDF and get instant plain-English explanations of every result. Flags what is out of range, explains what each biomarker means, and tracks trends across multiple tests over time.

Built with a privacy-first constraint: all processing happens in the browser. No data leaves the device, no account required, no server ever sees your results.

**Validated:** 99.58% F1 score (DeBERTa-v3 NER) across 85 blood test PDFs from 14 regions.

---

## Screenshots

**Landing page**

![Landing page](screenshots/landing-desktop.png)

**Dashboard** - Health Score, biomarker counts, highlights, category overview

![Dashboard](screenshots/dashboard-desktop.png)

**Mobile**

| Landing | Dashboard |
|---------|-----------|
| ![Mobile landing](screenshots/landing-mobile.png) | ![Mobile dashboard](screenshots/dashboard-mobile.png) |

---

## Key results

| Metric | Result |
|--------|--------|
| Extraction accuracy | **99.58% F1** (DeBERTa-v3 NER, 85 PDFs, 14 regions) |
| Lab formats supported | **31** across 14 regions |
| Biomarkers covered | **163+** across 24 categories |
| Data sent to server | **Zero** |
| Account required | No |

---

## How it works

Every step runs in the browser. Nothing is sent to a server.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#0f172a', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#10b981', 'lineColor': '#10b981', 'secondaryColor': '#1e293b', 'tertiaryColor': '#160d2e'}}}%%
flowchart TD
    classDef input fill:#0f2d2a,stroke:#10b981,color:#6ee7b7,font-weight:bold
    classDef parse fill:#160d2e,stroke:#8b5cf6,color:#c4b5fd
    classDef ml    fill:#0c1a2e,stroke:#38bdf8,color:#7dd3fc,font-weight:bold
    classDef store fill:#1c1400,stroke:#f59e0b,color:#fcd34d
    classDef out   fill:#0f2d2a,stroke:#10b981,color:#6ee7b7

    Upload(["📄 PDF Upload\nbrowser only"]):::input

    subgraph LOCAL["🔒 100% Local — your data never leaves this device"]
        direction LR
        Parser["PDF.js\nnative text extraction"]:::parse
        OCR["Tesseract.js\nclient-side OCR\nfor scanned pages"]:::parse
        Class["Page Classifier\nskip cover letters\nprocess results pages"]:::ml
        NER["DeBERTa-v3 NER\nONNX Runtime Web\n163+ biomarkers"]:::ml
        DB[("IndexedDB\ndevice storage\nno server")]:::store
    end

    Dashboard["📊 Dashboard\nhealth score · trends\nflagged results"]:::out
    Export["📤 Export\nPDF · CSV · JSON"]:::out

    Upload --> Parser & OCR
    Parser & OCR --> Class
    Class --> NER
    NER --> DB
    DB --> Dashboard & Export
```

---

## Features

- **PDF Upload** - Import pathology reports from 31 international lab formats
- **Page Classification** - Automatically skips cover letters, processes only results pages
- **Smart Parsing** - ML-powered biomarker extraction (DeBERTa-v3 NER, runs in-browser via ONNX)
- **Visual Dashboard** - Health score, category breakdowns, and flagged results
- **Smart Trend Analysis** - Context-aware "Improving" vs "Monitor" badges based on optimal direction for each biomarker
- **Trend Tracking** - Compare results over time with interactive charts
- **Unlimited Sessions** - Store as many tests as needed
- **Export** - PDF reports, CSV spreadsheets, JSON backup — all generated client-side
- **SI and conventional units** - Automatic conversion between mmol/L and mg/dL
- **PWA** - Installable as an app, works offline after first load

---

## Supported lab formats (31 formats, 14 regions)

| Region | Providers |
|--------|-----------|
| **Australia** | RCPA Standard, Clinipath, PathWest, Laverty, QML, Sonic Healthcare |
| **United States** | LabCorp, Quest Diagnostics |
| **United Kingdom** | NHS Standard, Private UK Labs |
| **India** | Drlogy, Lal PathLabs, Sterling Pathology |
| **Canada** | LifeLabs |
| **New Zealand** | Generic NZ |
| **South Africa** | Lancet, PathCare |
| **Singapore** | Generic SG |
| **Europe** | Synlab, Generic EU |
| **Pakistan** | Chughtai Lab |
| **Nigeria, Bangladesh, Ireland** | Generic formats |

---

## Biomarkers (163+ across 24 categories)

| Category | Example markers |
|----------|-----------------|
| Metabolic | Glucose, HbA1c, Fasting Insulin |
| Haematology | Haemoglobin, WBC, Platelets, RBC, MCV |
| Lipids | Total Cholesterol, HDL, LDL, Triglycerides |
| Thyroid | TSH, Free T4, Free T3 |
| Liver | AST, ALT, GGT, ALP, Bilirubin, Albumin |
| Kidney | Creatinine, eGFR, Urea, Uric Acid |
| Iron Studies | Iron, Ferritin, Transferrin, Saturation |
| Vitamins | Vitamin D, B12, Folate |
| Electrolytes | Sodium, Potassium, Chloride, Bicarbonate |
| Hormones | Testosterone, Oestrogen, Cortisol, DHEA-S |
| Inflammation | CRP, ESR |
| Cardiac | Troponin, BNP, CK-MB |
| Coagulation | PT, INR, APTT, Fibrinogen |
| Tumor Markers | PSA, CEA, CA-125 |
| + more | Bone health, autoimmune, blood gases, gut health |

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Framework | React 18 + TypeScript |
| Styling | Tailwind CSS |
| State | Zustand |
| Storage | IndexedDB — local only, never uploaded |
| PDF parsing | PDF.js |
| OCR fallback | Tesseract.js (Web Worker) |
| ML extraction | DeBERTa-v3 NER via ONNX Runtime Web |
| Charts | Recharts |
| Build | Vite |
| Hosting | Vercel (static only, no serverless functions) |

---

## Privacy

BloodClarity processes everything locally:

1. **No server communication** - all processing in the browser
2. **No cloud storage** - data stored only in the browser's IndexedDB
3. **No analytics** - no tracking, no telemetry
4. **No data collection** - the server cannot see health data because health data never reaches the server
5. **Full data control** - export, backup, or delete at any time

The Vercel hosting serves only static assets - HTML, JS, and the ML model weights. Once loaded, the application operates offline.

---

## Security

- CSP headers via `vercel.json` - no inline scripts, no eval
- HTTPS enforced, HSTS with 2-year max-age
- `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`
- Permissions-Policy disables camera, microphone, geolocation
- File uploads validated for type and size (25MB max)
- React JSX escaping throughout (no raw innerHTML with user data)

---

## Disclaimer

BloodClarity is for informational purposes only and does not constitute medical advice. Always consult with a qualified healthcare provider for interpretation of blood test results. Reference ranges may vary between laboratories.

---

[bloodclarity.com](https://bloodclarity.com) · [support@bloodclarity.com](mailto:support@bloodclarity.com)
