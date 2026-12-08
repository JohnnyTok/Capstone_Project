# AI Product Evaluator Pro

An AI-powered customer review sentiment analysis platform combining a **Streamlit** web dashboard and a **FastAPI** REST API. It automates multilingual review ingestion (CSV/Excel, URL scraping, and HTTP JSON), dual-engine sentiment classification (**VADER** and **RoBERTa**), real-time anomaly monitoring, and executive PDF/Excel reporting.

## Key Features

* **Multi-Source Review Ingestion:** Analyze `.csv` / `.xlsx` files (containing a `Review` column), extract review sentences from product URLs, or submit payloads over HTTP.
* **Multilingual NLP Pipeline:** Automatically detects review language (`langdetect`), translates non-English text to English (`deep-translator` with retry & caching), and scores sentiment via **VADER** or **Hugging Face RoBERTa** (`cardiffnlp/twitter-roberta-base-sentiment`, batch size 16, automatic VADER fallback).
* **Configurable Analytics & Alerts:** Tunable positive/negative polarity thresholds, Plotly donut & threshold histogram charts, negative sentiment spike warnings (`> 60%`), and sliding-window volatility monitoring (`deque(maxlen=100)`).
* **Exportable Reports:** Download formatted **PDF** (`fpdf`) executive summaries and multi-sheet **Excel** (`xlsxwriter`) workbooks.
* **Authentication & SaaS Controls:** PBKDF2-HMAC-SHA256 password hashing (260,000 iterations, per-user salt), brute-force lockout (5 attempts / 15 minutes), role-based admin management, 3-tier plan gating (`Free`, `Basic`, `Premium`), and 5-language UI localization (`English`, `Spanish`, `French`, `German`, `Malay`).
* **Production Infrastructure:** SQLite (`WAL` mode) with idempotent startup migrations, optional Redis TTL caching with thread-safe in-memory fallback, layered YAML/environment configuration, and rotating JSON logs.

## Tech Stack

* **Frontend / UI:** Streamlit, `streamlit-option-menu`, custom CSS
* **API:** FastAPI, Pydantic, Uvicorn
* **NLP & Translation:** `vaderSentiment`, `transformers` (RoBERTa), `langdetect`, `deep-translator`, `textblob`
* **Data & Visualization:** `pandas`, `numpy`, `plotly`
* **Storage & Caching:** SQLite (`WAL`), `redis` (with in-memory TTL fallback)
* **Reporting & Config:** `fpdf`, `xlsxwriter`, `PyYAML`
* **Testing:** `pytest`, `unittest.mock`

## Project Structure

```text
Capstone_Project/
├── app.py              # Streamlit entry point, URL analysis, dashboard & routing
├── api.py              # FastAPI REST service (/analyze/single, /analyze/batch, /analyze/text)
├── backend.py          # Model caching, CSV/Excel loader, NLP scoring, charts, DB history & exports
├── auth.py             # PBKDF2 authentication, account lockout, session tokens & auth UI
├── db.py               # Thread-local SQLite WAL connection manager & startup migrations
├── translation.py      # Language detection & English translation pipeline
├── i18n.py             # Dynamic 5-language UI translation helper
├── monitoring.py       # Thread-safe real-time sentiment & volatility monitor
├── cache_manager.py    # Redis & thread-safe in-memory TTL cache
├── config.py           # Layered dataclass, YAML & APP_* environment configuration
├── logger.py           # Rotating JSON logger (app.log & app_errors.log)
├── api_connect.py      # Plan-gated external URL scraping integration
├── admin.py            # Role-gated user & plan administration panel
├── setting.py          # User preferences, model thresholds/engine tuning & account settings
├── subscription.py     # Free / Basic / Premium plan comparison & upgrade flow
├── sidebar.py          # Profile card, translated navigation & session logout
├── styles.py           # Dark dashboard & auth-only CSS themes
├── test_app.py         # Pytest unit & edge-case test suite (21 tests)
├── test_roberta.py     # Standalone RoBERTa inference smoke test
├── reviews.csv/        # Sample dataset (reviews.csv) and sample config.yaml
└── requirements.txt    # Python dependencies
```

## Quick Start

### 1. Clone & Create a Virtual Environment

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python -m venv .venv
```

Activate the environment:
* **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
* **macOS / Linux:** `source .venv/bin/activate`

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

> If you also run the FastAPI server, RoBERTa engine, Redis cache, or tests in a fresh environment, install:
> `pip install fastapi uvicorn pydantic transformers torch redis openpyxl pytest`

### 3. Environment Variables (Optional)

Configuration loads defaults from `AppConfig`, overrides from `config.yaml` (if present), and then applies environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | Placeholder | Set a strong random key before deploying |
| `DATABASE_URL` | `users.db` | SQLite database file path |
| `USE_REDIS` | `False` | Set `True` to enable Redis caching (falls back to memory if unreachable) |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL |
| `APP_DEBUG` | `False` | Enable debug mode (`APP_*` overrides any `AppConfig` field) |

### 4. Run the Application

**Streamlit Web Dashboard:**
```bash
streamlit run app.py
```

**FastAPI REST Server (optional, in a separate terminal):**
```bash
uvicorn api:app --host 127.0.0.1 --port 8000 --reload
```
Interactive API docs are available at `http://127.0.0.1:8000/docs`.

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Service status and version |
| `GET` | `/health` | Health check |
| `GET` | `/info` | API metadata and available endpoints |
| `POST` | `/analyze/single` | Analyze one review (`text`, `product_id`, optional `user_id`) |
| `POST` | `/analyze/batch` | Analyze 1–1,000 reviews in a single batch |
| `POST` | `/analyze/text` | Analyze a standalone `text` payload |

## Running Tests

```bash
pytest test_app.py
```

To verify downloading and running the RoBERTa transformer locally (~500 MB model download on first run):
```bash
python test_roberta.py
```

## Screenshots

> Add 2–3 screenshots here (Login screen, Sentiment Dashboard charts, and PDF/Excel export view) — GitHub repositories with screenshots get much better engagement.

## License

Specify your license (e.g., MIT License).
