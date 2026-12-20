# 🏥 Secure EHR Insight — Zero-Trust Clinical RAG & Validator

> **A HIPAA-conscious, AI-powered clinical record assistant that lets healthcare teams ask questions about a patient's medical history in plain English — without ever exposing raw patient identity (PHI/PII) to external AI models or allowing the AI to give unauthorized medical advice.**

🌐 **Live Demo:** [https://secure-ehr-clinical.duckdns.org/](https://secure-ehr-clinical.duckdns.org/)

---

## 📖 Part 1: For Everyone (Non-Technical Overview)

### What Problem Does This Project Solve?
Hospitals and clinics store massive amounts of patient history—prescriptions, lab tests, diagnoses, and doctor notes—across hundreds of thousands of database rows. Searching through these records manually is slow, yet simply plugging patient data into a public AI chatbot (like ChatGPT or DeepSeek) creates **two major risks**:

1. **Privacy & Compliance Risk (HIPAA Violation):** Sending a patient's name, Social Security Number, phone number, hospital name, or dates to a third-party AI API leaks sensitive Protected Health Information (PHI).
2. **Clinical Liability Risk (Unsafe Advice):** General-purpose AI models will happily answer *"What antibiotic should I prescribe?"* or *"Should I increase this dosage?"*—which is dangerous and legally prohibited for a record-retrieval tool.

### How This Project Solves It
**Secure EHR Insight** puts **two automated security checkpoints** between the hospital database and the AI:

1. **Privacy Shield (Before AI sees anything):** Every retrieved medical record is scanned locally on your own server. Names, SSNs, phone numbers, emails, dates, locations, and hospital names are automatically masked (e.g., `<PERSON>`, `<US_SSN>`, `<DATE_TIME>`) *before* leaving your network.
2. **Medical Advice Firewall (Before AI answers):** Every user question is checked by a dedicated safety guardrail. Questions about **past records** (e.g., *"What was the patient's last Furosemide dosage?"*) are answered accurately from the patient's chart. Questions asking for **new diagnoses or prescriptions** are immediately blocked with a compliance notice.
3. **Patient-Locked Search:** The user selects a specific patient ID in the sidebar, and the database strictly locks all searches to that single patient—preventing cross-patient data leaks.

### Real-World Example

| Step | What Happens |
| :--- | :--- |
| **1. User Asks** | *"What was the patient's last recorded dosage of Furosemide?"* |
| **2. Database Lookup** | System finds the top 5 most relevant historical records **only** for the selected `subject_id`. |
| **3. Local PII Redaction** | Raw text like *"Patient John Doe (SSN: 234-00-1234) at Massachusetts General Hospital on March 15th"* is scrubbed locally to *"Patient `<PERSON>` (SSN: `<US_SSN>`) at `<ORGANIZATION>` on `<DATE_TIME>`"*. |
| **4. Guardrail Check** | Intent is verified as **historical retrieval** (allowed). If the user had asked *"Should I prescribe a higher dose?"*, the guardrail blocks it immediately without calling the LLM for medical advice. |
| **5. Safe Response** | The AI summarizes only the redacted historical facts and appends a mandatory clinical disclaimer. |

---

## ⚙️ Part 2: For Engineers (Technical Deep Dive)

### Architecture Overview

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                         Streamlit Frontend (src/ui/app.py)                │
│  • Fetches embedded patient IDs (5-min TTL cache)                         │
│  • Locks session to selected subject_id                                   │
│  • Appends mandatory diagnostic disclaimer to every response              │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ HTTP (POST /api/v1/chat, GET /api/v1/patients)
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                     FastAPI Backend (src/api/main.py)                     │
│                                                                           │
│  1. Local Query Embedding                                                 │
│     └─ SentenceTransformer: NeuML/bioclinical-modernbert-base-embeddings  │
│        (768-dim vector generated locally)                                 │
│                                                                           │
│  2. Patient-Scoped Vector Search                                          │
│     └─ PostgreSQL + pgvector (<=> cosine distance, LIMIT 5)               │
│        WHERE subject_id = :subject_id AND clinical_embedding IS NOT NULL  │
│                                                                           │
│  3. Zero-Trust PHI/PII Redaction (src/pii_redaction/presidio_service.py)  │
│     └─ Microsoft Presidio + spaCy (en_core_web_lg)                        │
│        + Custom SSN regex (\d{3}-\d{2}-\d{4}) & Hospital deny-list        │
│                                                                           │
│  4. AI Safety Firewall (src/guardrails/config.yml & rails.co)             │
│     └─ NVIDIA NeMo Guardrails (Colang intent routing)                     │
│        Blocks prescriptive/diagnostic prompts before LLM generation       │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ Redacted Context + Safe Prompt Only
                                    ▼
                    Groq API (openai/gpt-oss-120b)
```

### Verified Project Facts & Numbers

All figures below are directly derived from the dataset and source code in this repository:

| Metric / Specification | Verified Value | Source |
| :--- | :--- | :--- |
| **Dataset Size** | **232,158** clinical encounter rows across **31** columns | `data/MIMIC_IV_Trasncript.csv` |
| **Unique Patients & Admissions** | **7** unique `subject_id`s, **13** unique `hadm_id`s | `data/MIMIC_IV_Trasncript.csv` |
| **Clinical Breadth** | **130** unique medications (`drug`), **11** lab/microbiology tests (`test_name`), **19** DRG diagnoses (`description`) | `data/MIMIC_IV_Trasncript.csv` |
| **Embedding Model** | `NeuML/bioclinical-modernbert-base-embeddings` (**768** dimensions, runs locally) | `scripts/04_generate_embeddings.py`, `src/api/main.py` |
| **Vector Search Retrieval** | Native `pgvector` cosine distance (`<=>`), top **5** records per patient (`LIMIT 5`) | `src/api/main.py` |
| **PII Entities Redacted** | **7** entity types (`PERSON`, `PHONE_NUMBER`, `EMAIL_ADDRESS`, `US_SSN`, `LOCATION`, `ORGANIZATION`, `DATE_TIME`) at confidence threshold **0.4** | `src/pii_redaction/presidio_service.py` |
| **Custom Presidio Recognizers** | **2** custom rules: catch-all SSN regex `\d{3}-\d{2}-\d{4}` (score **0.9**) + **3-hospital** deny-list (`Massachusetts General Hospital`, `Mayo Clinic`, `Cleveland Clinic`, score **1.0**) | `src/pii_redaction/presidio_service.py` |
| **Guardrail Intents & Flows** | **2** Colang user intents (`ask for medical advice`, `ask about patient history`) & **1** blocking flow (`prevent medical advice`) | `src/guardrails/rails.co` |
| **API Endpoints** | **3** FastAPI endpoints (`GET /api/v1/patients`, `POST /api/v1/chat`, `POST /api/v1/clinical-query`) | `src/api/main.py` |
| **LLM Engine** | `openai/gpt-oss-120b` via Groq OpenAI-compatible endpoint (`https://api.groq.com/openai/v1`) | `src/guardrails/config.yml` |

---

### Tech Stack

- **Backend API:** FastAPI (`0.141.1`), Uvicorn (`0.53.0`), Pydantic
- **Frontend UI:** Streamlit (`1.64.0`)
- **Database & Vector Store:** PostgreSQL + `pgvector` (`0.3.6`), SQLAlchemy (`2.0.54`), `psycopg` (`3.3.5`)
- **Local Embeddings:** `sentence-transformers` (`6.0.1`), PyTorch (`2.14.0`), `NeuML/bioclinical-modernbert-base-embeddings`
- **PII/PHI Redaction:** Microsoft Presidio (`presidio-analyzer`, `presidio-anonymizer` `2.2.364`) + spaCy (`3.8.16`, `en_core_web_lg`)
- **AI Guardrails & LLM:** NVIDIA NeMo Guardrails (`0.24.1`), Groq (`openai/gpt-oss-120b`)

---

### Repository Structure

```text
├── data/
│   ├── MIMIC_IV_Trasncript.csv          # Cleaned MIMIC-IV clinical transcript dataset (232,158 rows)
│   └── data.txt                         # Dataset & HIPAA compliance reference links
├── instructor_notes/
│   ├── AWS_EC2_Docker_Deployment_Guide.md
│   └── instruction.txt                  # Step-by-step PostgreSQL, pgvector, and app setup notes
├── scripts/
│   ├── 01_ingest_baseline_data.py       # Creates patient_encounters table & loads CSV
│   ├── 02_verify_ingestion.py           # Verifies row count & sample records
│   ├── 03_apply_vector_schema.py        # Adds clinical_embedding vector(768) column
│   ├── 04_generate_embeddings.py        # Generates & stores BioClinical ModernBERT embeddings
│   ├── 05_test_vector_search.py         # Tests pgvector cosine similarity search
│   └── 06_test_guardrails.py            # Tests NeMo Guardrails allow vs. block flows
├── src/
│   ├── api/main.py                      # FastAPI server with startup model loading & 3 endpoints
│   ├── database/schema.sql              # PostgreSQL schema for patient_encounters
│   ├── guardrails/
│   │   ├── config.yml                   # DeepSeek LLM + BioClinical ModernBERT embedding config
│   │   └── rails.co                     # Colang definitions preventing medical advice
│   ├── pii_redaction/
│   │   └── presidio_service.py          # ClinicalPIIRedactor (Presidio + custom SSN & hospital rules)
│   └── ui/app.py                        # Streamlit chat interface
├── .dockerignore
├── .gitignore
├── Dockerfile
├── requirements.txt
└── start.sh
```

---

### 🚀 Setup & Running Locally

#### 1. Prerequisites
- **Python 3.12**
- **PostgreSQL 14+** with the **`pgvector`** extension installed and enabled on your target database:
  ```sql
  CREATE EXTENSION IF NOT EXISTS vector;
  ```
- A **Groq API key** (configured as `OPENAI_API_KEY` for NeMo Guardrails' OpenAI-compatible client).

#### 2. Install Dependencies
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

#### 3. Configure Environment Variables
Create a `.env` file in the project root:
```env
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ehr_db
OPENAI_API_KEY=your_groq_api_key
OPENAI_BASE_URL=https://api.groq.com/openai/v1
OPENAI_API_BASE=https://api.groq.com/openai/v1
```

#### 4. Initialize Database & Vector Embeddings
Run the numbered pipeline scripts in order:
```bash
python scripts/01_ingest_baseline_data.py   # Load 232,158 rows into patient_encounters
python scripts/02_verify_ingestion.py       # Confirm row counts & sample clinical data
python scripts/03_apply_vector_schema.py    # Add clinical_embedding vector(768) column
python scripts/04_generate_embeddings.py    # Generate embeddings (see note below on demo_limit)
python scripts/05_test_vector_search.py     # Verify semantic vector search
python scripts/06_test_guardrails.py        # Verify guardrail allow/block behavior
```

> [!NOTE]
> `scripts/04_generate_embeddings.py` defaults to `demo_limit = 100` and `batch_size = 2` for quick testing. Increase both if you want to vectorize more of the 232,158 rows.

#### 5. Launch the API & UI
Open two terminals in the project root:

**Terminal 1 — FastAPI Backend (port `8000`):**
```bash
uvicorn src.api.main:app --reload
```

**Terminal 2 — Streamlit UI (port `8501`):**
```bash
streamlit run src/ui/app.py
```

---

### 🐳 Production Deployment (AWS EC2 + Docker + Nginx + HTTPS)

The live deployment at [https://secure-ehr-clinical.duckdns.org/](https://secure-ehr-clinical.duckdns.org/) runs as a containerized stack on AWS EC2 (Ubuntu 24.04):

- **Container ([Dockerfile](Dockerfile), [start.sh](start.sh)):** Uses `python:3.12-slim` with **CPU-only PyTorch** (`torch==2.14.0+cpu`, saving ~4–5 GB of CUDA libraries), starts FastAPI (`uvicorn` on `127.0.0.1:8000`), waits for `/openapi.json` readiness, and launches Streamlit (`8501`).
- **Database:** PostgreSQL 14 + `pgvector` (`ehr_db`) with `idx_patient_encounters_subject_id` for fast patient-scoped vector search.
- **Reverse Proxy & SSL:** Nginx proxies HTTPS (`443`) with WebSocket upgrade headers to the container's mapped port, secured with a free Let's Encrypt certificate via Certbot and DuckDNS.

```bash
docker build --pull -t ehr-validator:latest .
docker run -d --name ehr-validator --restart unless-stopped --env-file .env -p 8502:8501 ehr-validator:latest
```

---

### 🔌 API Reference

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/v1/patients` | Returns sorted list of `subject_id`s that have generated embeddings. |
| `POST` | `/api/v1/chat` | Production RAG endpoint: embeds query, retrieves top 5 patient-scoped rows, redacts PHI via Presidio, and runs NeMo Guardrails + Groq (`openai/gpt-oss-120b`). |
| `POST` | `/api/v1/clinical-query` | Health-check/demo endpoint using hardcoded sample PHI to verify redaction + guardrails without a database. |
