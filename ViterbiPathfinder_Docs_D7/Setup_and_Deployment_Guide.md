# Setup and Deployment Guide

## Prerequisites

- Python 3.12
- Apple Silicon Mac (M1/M2/M3) — all Python commands require `arch -arm64`
- A Supabase project with the schema applied (see Database Setup below)
- A Trojan AI Gateway API Key (USC)

---

## Environment Variables

Copy `.env.example` to `.env` in the repo root and fill in the values:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Supabase **transaction pooler** connection string. Use port **6543**, not 5432. Format: `postgresql://postgres.[project-ref]:[password]@aws-0-[region].pooler.supabase.com:6543/postgres` |
| `OPENAI_API_KEY` | Trojan AI Gateway API Key for CV structuring. Keys expire — check the expiry date and rotate before handoff. |

> **Never commit `.env` to git.** It is in `.gitignore`. Send secrets to the stakeholder securely (not by email).

---

## Local Run

```bash
# 1. Enter the backend directory
cd viterbi-faculty-search

# 2. Create and activate the virtual environment
#    (skip if the 'activate' folder already exists)
arch -arm64 python3 -m venv activate
source activate/bin/activate

# 3. Install Python dependencies
arch -arm64 activate/bin/pip install -r requirements.txt

# 4. Install scraper dependencies (if not already installed)
arch -arm64 activate/bin/pip install beautifulsoup4 requests

# 5. Start the backend
arch -arm64 activate/bin/python3 -m uvicorn api:app --reload
```

The backend starts at `http://127.0.0.1:8000`. Open `Viterbi_Pathfinder_POC.html` in a browser.

> **Troubleshooting:** If you see `arch: activate/bin/python3 isn't executable`, make sure you are inside the `viterbi-faculty-search/` directory before running the command.

---

## Database Setup

The Supabase schema is defined in `schema.sql` at the repo root.

To apply it to a fresh Supabase project:

1. Open the Supabase dashboard → SQL editor.
2. Paste the contents of `schema.sql` and run it.
3. Enable the `pgvector` extension: **Database → Extensions → vector → Enable**.
4. Copy the **Transaction pooler** connection string (port 6543) into `DATABASE_URL` in `.env`.

To reload all faculty JSON packages into the database from scratch:

```bash
cd viterbi-faculty-search
arch -arm64 activate/bin/python3 ../load_db.py
```

---

## Loading Faculty Data

Faculty data lives in `faculty-json-outputs/VIT-FAC-*.json`. These are the source of truth.

To add or update a single faculty member from their JSON package:

```bash
cd viterbi-faculty-search
arch -arm64 activate/bin/python3 -c "
import cv_upload, load_db, json
pkg = json.load(open('../faculty-json-outputs/VIT-FAC-XXXX.json'))
with cv_upload.connect() as conn:
    load_db.load_one(conn, pkg, model)
"
```

To scrape USC profile data for all faculty (run after initial load):

```bash
arch -arm64 activate/bin/python3 ../scrape_profiles.py
```

To scrape a single faculty member:

```bash
arch -arm64 activate/bin/python3 ../scrape_profiles.py VIT-FAC-0001
```

Use `--dry-run` to preview results without writing to the database.

---

## Smoke Test

After starting the backend, verify the following:

1. `http://127.0.0.1:8000/faculty` returns a JSON list of faculty members.
2. `http://127.0.0.1:8000/search?q=robotics` returns search results.
3. The Search tab in `Viterbi_Pathfinder_POC.html` returns results for a test query.
4. The Upload tab accepts a PDF and shows a generated draft.
5. Approving a draft shows it in the Manage tab.
