# Viterbi Pathfinder — Quick Start

**Purpose:** AI-assisted faculty research search engine for the USC Viterbi School of Engineering. Lets research offices, industry partners, and students find the right faculty expert using natural language or keyword search.

**Stack:** FastAPI · Supabase (Postgres + pgvector) · Trojan AI Gateway · BAAI/bge-small-en-v1.5 · Vanilla HTML/JS/CSS

---

## Local Run (5 steps)

> Requires Python 3.12, Apple Silicon Mac (all Python commands use `arch -arm64`)

```bash
# 1. Clone and enter the repo
git clone <repo-url>
cd pathfinder-401

# 2. Create and activate the virtual environment
cd viterbi-faculty-search
python3 -m venv activate
source activate/bin/activate

# 3. Install dependencies
arch -arm64 activate/bin/pip install -r requirements.txt

# 4. Configure environment variables
cp ../.env.example ../.env
# Edit .env — fill in DATABASE_URL and USC_AI_GATEWAY_API_KEY

# 5. Start the backend
arch -arm64 activate/bin/python3 -m uvicorn api:app --reload
```

Open `Viterbi_Pathfinder_POC.html` in your browser. The backend runs at `http://127.0.0.1:8000`.

---

## Key Files

| File | Purpose |
|------|---------|
| `Viterbi_Pathfinder_POC.html` | Main frontend (search, upload, review, manage tabs) |
| `profile.html` | Individual faculty profile page |
| `viterbi-faculty-search/api.py` | FastAPI backend — all HTTP endpoints |
| `cv_upload.py` | CV upload, draft management, approval flow |
| `structure_cv.py` | Trojan AI Gateway CV → structured JSON |
| `search_db.py` | Hybrid search (BM25 + cosine + RRF) |
| `load_db.py` / `load_one.py` | Write faculty packages to Supabase |
| `scrape_profiles.py` | USC Viterbi directory scraper |
| `faculty-json-outputs/` | Canonical JSON packages (source of truth) |

---

## Further Docs

- [System Overview and Architecture](System_Overview_and_Architecture.md)
- [Setup and Deployment Guide](Setup_and_Deployment_Guide.md)
- [API and Data Reference](API_and_Data_Reference.md)
- [Operations Runbook](Operations_Runbook.md)
- [Testing and QA Summary](Testing_and_QA_Summary.md)
- [Backlog and Known Issues](Backlog_Known_Issues_Roadmap.md)
- [Changelog and Version History](ChangeLog_and_Version_History.md)
- [Handoff Checklist](Handoff_Checklist_and_Verification_Log.md)
