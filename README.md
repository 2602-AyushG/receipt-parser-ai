# ReceiptParser-AI – Intelligent Receipt Processing Pipeline

> A modular AI pipeline that ingests receipt PDFs, extracts structured data via LLM, and delivers results ready to export or persist — powered by LangGraph, OpenAI, and FastAPI.

---

## What does it do?

- Validates and reads receipt PDFs (up to 10 MB).
- Extracts text from the first pages using PyMuPDF / pdfplumber / PyPDF2 depending on availability.
- Cleans and normalizes raw extracted text.
- Passes cleaned content to an LLM (OpenAI) with specialized prompts for Peruvian receipts, returning structured JSON with: customer data, line items, payment method, currency, subtotal, VAT (IGV), total, and withholding (detracción).
- Supports downloading an Excel file with results and optional persistence to PostgreSQL.

---

## Tech Stack

| Layer | Tools |
|---|---|
| **Backend** | FastAPI, Uvicorn |
| **Orchestration** | LangGraph (StateGraph + MemorySaver) |
| **LLM** | OpenAI (`gpt-4o-mini` by default) |
| **PDF Parsing** | PyMuPDF (fitz), pdfplumber, PyPDF2 |
| **Data / Validation** | Pydantic, pydantic-settings |
| **Database** | asyncpg (PostgreSQL) — optional |
| **Excel Export** | openpyxl |
| **Frontend** | Vanilla HTML / CSS / JS |
| **Container** | Docker (multi-stage) |

---

## Architecture and Pipeline Flow

**File:** `pipeline.py` (LangGraph)

Sequential node flow:

```
document_ingestion → text_extraction → text_cleaning → llm → END
```

### Nodes (`nodes/` folder)

**Node 1 – Ingestion** (`ingestion.py`)
Validates file existence, size (≤ `settings.max_pdf_size_mb`), PDF integrity, and text extractability. Selects the most reliable extraction method and stores metadata in `logging.debug_info`.

**Node 2 – Extraction** (`extraction.py`)
Extracts text from up to 3 pages using the validated method. Stores raw content in `state.text_content.raw_text` along with page statistics.

**Node 3 – Cleaning** (`cleaning.py`)
Normalizes casing and whitespace; computes cleaning metrics. Saves normalized text to `state.text_content.cleaned_text`.

**Node 4 – LLM** (`llm.py`)
Builds prompts via `models/prompts.py`, calls OpenAI, parses the JSON response, and stores results in `state.extracted_data`. Updates metrics and sets `status = COMPLETED`.

---

## Pipeline State

**Main model:** `models/state.py` (Pydantic)

- `document_info` — file path, name, size
- `text_content` — raw and cleaned text
- `processing_control` — current stage, status (`PROCESSING` / `COMPLETED` / `FAILED`)
- `metrics` — tokens used, processing time, cost estimate, LLM model
- `quality` — confidence score, completeness score
- `logging` — messages, errors, warnings, debug info
- `extracted_data` — structured LLM output (customer, items, totals, withholding)

**Configuration:** `models/settings.py`
Reads from `.env`. Required variables: `OPENAI_API_KEY` and `DATABASE_URL` (if using DB). Others include LLM model, temperature, PDF size limits, etc.

---

## API Reference (FastAPI)

**File:** `main.py`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/upload` | Upload a receipt PDF. Returns `job_id` and initial status. Processing runs in background. |
| `GET` | `/status/{job_id}` | Poll job status (`PENDING` / `PROCESSING` / `COMPLETED` / `FAILED`). |
| `GET` | `/result/{job_id}` | Fetch complete result once `COMPLETED`. |
| `POST` | `/guardar-factura` | Save receipt data to PostgreSQL. Requires DB. |
| `POST` | `/guardar-factura-excel` | Generate and download an Excel file from submitted data. |
| `GET` | `/facturas` | List saved receipts (paginated). Requires DB. |

> The app starts without a DB connection. Save/list endpoints return `503` if no DB is available.

---

## Lightweight Frontend

**Path:** `frontend/`

- `index.html` — Drag-and-drop or file-picker UI with a progress bar and an editable results form.
- `script.js` — Calls `/upload`, `/status`, `/result`; populates the form with `extracted_data`; handles Excel download via `/guardar-factura-excel`.
- `styles.css` — Modern, responsive styling.

**Usage:** Open `frontend/index.html` in a browser with the backend running at `http://localhost:8000` (CORS enabled for local development).

---

## Requirements and Configuration

**Prerequisites**
- Python 3.11+
- OpenAI API key (format `sk-...`)
- PostgreSQL (optional, for persistence)

**Minimum `.env` file in project root:**
```env
OPENAI_API_KEY=sk-XXXX
DATABASE_URL=postgresql://user:pass@host:5432/dbname  # optional
TEMP_DIR=./temp
LLM_MODEL=gpt-4o-mini
```

---

## Running Locally (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Then open `frontend/index.html` directly or serve it with any static file server.

---

## Docker

```bash
docker build -t receipt-processing:latest .
docker run \
  -e OPENAI_API_KEY=sk-XXXX \
  -e DATABASE_URL=postgresql://user:pass@host:5432/dbname \
  -p 8000:8000 \
  receipt-processing:latest
```

---

## Folder Structure

```
.
├── main.py           # FastAPI app
├── pipeline.py       # LangGraph orchestration
├── database.py       # Async PostgreSQL manager (optional)
├── models/           # State, settings, prompts
├── nodes/            # Pipeline nodes: ingestion, extraction, cleaning, llm
├── utils/            # PDF, LLM, Excel, and API helpers
├── frontend/         # Lightweight UI (HTML / JS / CSS)
├── requirements.txt  # Python dependencies
├── Dockerfile        # Deployment image
└── temp/             # Temporary processing files
```

---

## API Examples

**Upload a receipt**
```bash
curl -X POST "http://localhost:8000/upload" \
  -F "file=@receipt.pdf"
```
```json
{
  "job_id": "abc123",
  "status": "PENDING",
  "message": "Receipt uploaded successfully"
}
```

**Check processing status**
```bash
curl "http://localhost:8000/status/abc123"
```

**Fetch extracted results**
```bash
curl "http://localhost:8000/result/abc123"
```
```json
{
  "status": "COMPLETED",
  "extracted_data": {
    "customer": {
      "ruc": "20123456789",
      "name": "ACME Corp",
      "address": "Av. Example 123"
    },
    "items": [
      {
        "description": "Product A",
        "quantity": 10,
        "unit_price": 100.00,
        "total": 1000.00
      }
    ],
    "payment": {
      "method": "Credit",
      "currency": "PEN"
    },
    "totals": {
      "subtotal": 1000.00,
      "igv": 180.00,
      "total": 1180.00,
      "detraccion": 59.00
    }
  },
  "metrics": {
    "tokens_used": 1500,
    "processing_time": 3.5,
    "cost_estimate": 0.002
  }
}
```

---

## Notes and Limitations

- Only the first 3 pages of a PDF are processed (adjustable in settings).
- The LLM is prompted to respond strictly in JSON; if no extractable text is found, the job fails with a descriptive error.
- PostgreSQL persistence assumes `facturas` and `factura_items` tables exist — create them before using the save endpoint.

---
