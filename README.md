<p align="center">
  <img src="assets/doc-verification-banner.svg" alt="Doc Verification AI — Automated OCR &amp; Credential Verification" width="100%" />
</p>

<p align="center">
  <strong>A Streamlit-powered toolkit for extracting, normalizing, and verifying identity &amp; credential documents.</strong><br/>
  OCR &amp; PDF parsing · Model-assisted JSON extraction · Rule-based scoring · Human-friendly review UI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/PDF-PyMuPDF%20%2B%20OCR-10B981?style=flat-square" alt="PyMuPDF & OCR" />
  <img src="https://img.shields.io/badge/AI-Gemini%20Fallback%20(Optional)-38BDF8?style=flat-square" alt="Gemini Optional" />
  <img src="https://img.shields.io/badge/Tests-pytest-FBBF24?style=flat-square&logo=pytest&logoColor=0B1220" alt="pytest" />
</p>

---

## ✨ Highlights

- **📄 End-to-End Document Pipeline** — upload PDFs or images, extract fields (name, DOB, ID numbers, marks, scores, organization), normalize formats, and generate clear verification scores.
- **🧩 Modular Processing Architecture** — clean separation between OCR/PDF helpers, multi-model extraction, and verification scoring.
- **🤖 Optional Cloud AI with Local Fallback** — supports Google GenAI (Gemini) multi-model fallback when API keys are supplied, while remaining runnable with local OCR and heuristics without mandatory paid cloud services.
- **🔎 Per-Field Diagnostics & Review UI** — displays match scores, verification reasons, and field-level diagnostics inside an interactive Streamlit dashboard.
- **🧪 Demo Cases & Automated Tests** — includes sample records (`data/demo_cases.json`) and unit tests covering extraction, date/year checks, database persistence, review flow, and verification logic.

---

## 🏗️ Verification Pipeline

```mermaid
flowchart LR
    U["PDF / Image Upload<br/>app.py (Streamlit)"] --> O["OCR &amp; PDF Parsing<br/>modules/ocr.py"]
    O --> E["Field Extraction<br/>modules/extractor.py"]
    E --> V["Rule &amp; Model Verification<br/>modules/verifier.py"]
    V --> DB[("Persistence<br/>database.py")]
    V --> UI["Score &amp; Field Diagnostics<br/>Review UI"]
```

| Module | Responsibility |
| :--- | :--- |
| **`app.py`** | Streamlit UI, file uploads, demo case loader, and review dashboard |
| **`modules/ocr.py`** | PDF text extraction (PyMuPDF) and image/OCR preprocessing helpers |
| **`modules/extractor.py`** | Multi-model fallback extraction, JSON matching, and field normalization |
| **`modules/verifier.py`** | Verification rules, scoring, date/year checks, and case diagnostics |
| **`database.py`** | Lightweight persistence helpers for saving verified cases |

---

## 🚀 Quick Start

```bash
git clone https://github.com/DocVerificationAI/Doc_Verification_AI.git
cd Doc_Verification_AI
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Run the Streamlit app:

```bash
python -m streamlit run app.py
```

Open **`http://localhost:8501`** and upload a PDF or image to test the verification flow.

### Optional Configuration (`.env`)

The app loads `.env` automatically. API keys are optional — local OCR and heuristics run even without cloud credentials:

```env
GOOGLE_API_KEY=your_gemini_api_key
```

---

## 🧪 Testing

Run the test suite with `pytest`:

```bash
pytest
```

Included tests:
- `test_extractor.py` — field extraction & JSON matching
- `test_verifier.py` — verification logic & scoring
- `test_date_year_verification.py` — date/year normalization & checks
- `test_database.py` — database persistence helpers
- `test_review_flow.py` — end-to-end review workflow
- `test_gemini.py` — optional Gemini integration checks

---

## 📁 Project Structure

```text
Doc_Verification_AI/
├── assets/
│   └── doc-verification-banner.svg   # Custom vector hero banner
├── data/
│   └── demo_cases.json               # Sample demo verification cases
├── modules/
│   ├── ocr.py                        # Image / PDF parsing & OCR helpers
│   ├── extractor.py                  # Multi-model & rule-based extraction
│   └── verifier.py                   # Verification pipeline & scoring
├── app.py                            # Streamlit UI & orchestration
├── database.py                       # Lightweight persistence helpers
├── requirements.txt                  # Python dependencies
├── test_*.py                         # pytest verification test suite
└── README.md
```

---

<p align="center">
  Part of the <strong>DocVerificationAI</strong> organization
</p>
