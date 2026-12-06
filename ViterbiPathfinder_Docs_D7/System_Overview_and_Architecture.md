# System Overview and Architecture

## Problem and Audience

AI-assisted faculty research search engine for the USC Viterbi School of Engineering. Allows Viterbi staff and industry partners to seamlessly find the right faculty expert using natural language or keyword search.

---

## Features Delivered

| Feature | Description |
|---------|-------------|
| Hybrid search | Natural language and keyword search across all faculty research data |
| CV upload pipeline | Upload a faculty CV → LLM structures it → admin reviews → approved to database |
| Faculty profiles | Per-faculty page showing research summary, publications, honors, patents, links |
| USC profile scraping | After approval, automatically finds and scrapes the faculty's Viterbi directory page |
| Admin manage tab | Search all faculty by name, edit their profile fields, or delete them |
| Profile edit mode | Edit research fields, email, links directly from the profile page |

---

## Architecture

```
Browser (HTML/JS)
    │
    ├── Viterbi_Pathfinder_POC.html   (tabs: Search · Upload · Review · Manage)
    └── profile.html                   (faculty profile + edit mode)
         │
         │  HTTP (localhost:8000)
         ▼
    FastAPI backend  (viterbi-faculty-search/api.py)
         │
         ├── Search path:
         │     query → embed (BAAI/bge-small-en-v1.5) → hybrid search (search_db.py)
         │          └── BM25 keyword + cosine similarity → Reciprocal Rank Fusion → results
         │
         ├── Upload path:
         │     PDF → PyMuPDF text extraction → Trojan AI Gateway LLM → structured JSON draft
         │          └── admin review → approve → load_one() → Supabase + re-embed
         │               └── background: scrape_profiles.py → USC directory page
         │
         ├── Profile path:
         │     GET /faculty/{id} → current_package() from Supabase
         │          └── PATCH /faculty/{id} → merge edits → load_one() → re-embed
         │
         └── Supabase (Postgres + pgvector)
               ├── faculty           (canonical_name, usc_profile, title, education, contact)
               ├── package_versions  (versioned JSON packages)
               ├── evidence          (embedded text chunks for search)
               ├── publications
               ├── awards
               └── patents
```

---

## Data Flow

1. **Ingest:** A faculty CV (PDF) is uploaded via the browser. PyMuPDF extracts the text. The Trojan AI Gateway structures it into a JSON package matching the faculty schema (name, appointments, research summary, domains, methods, applications, publications, honors, patents, links).

2. **Review:** The structured draft is stored locally (not yet in Supabase). An admin reviews the generated fields against the uploaded PDF and approves or rejects.

3. **Approve:** On approval, `load_one()` writes the package to Supabase, generates 384-dimensional embeddings for all evidence fields using BAAI/bge-small-en-v1.5, and stores them in the `evidence` table with pgvector. A background thread runs `scrape_profiles.py` to find the faculty's USC Viterbi directory page and fill in additional profile fields.

4. **Search:** A user query is embedded and hybrid-searched: cosine similarity against the evidence vectors is combined with BM25 keyword ranking using Reciprocal Rank Fusion (RRF). Results are ranked by faculty-level score, with the top matching evidence shown per result.

5. **Source of truth:** JSON packages are also saved to `faculty-json-outputs/` and committed to git. The database can be rebuilt from these files using `load_db.py`.

---

## Key Design Choices

| Choice | Reason |
|--------|--------|
| Embedding model (BAAI/bge-small-en-v1.5, 384-dim) | Efficient, runs locally, no per-query API cost |
| Hybrid search (BM25 + cosine + RRF) | Keyword search catches exact name/acronym matches; semantic handles natural language |
| JSON packages as source of truth | Database can always be rebuilt; version history preserved in git |
| Human review step before DB write | Prevents hallucinated or incorrect faculty data from entering the database |
| `prepare_threshold=None` on psycopg3 | Required for Supabase transaction pooler (port 6543); prepared statements are unsupported there |
| `arch -arm64` on Apple Silicon | Embedding model and native libraries require ARM execution on M-series Macs |

---

## Known Limits

- Backend must be running locally; there is no persistent hosted API (see Backlog).
- Scraper relies on USC Viterbi directory page structure; layout changes may break field extraction.
- Trojan AI Gateway API Key expires and must be renewed manually.
- DuckDuckGo rate-limits the scraper's web search if too many requests are made in short succession.
- The LLM can hallucinate or misparse fields from ambiguous CV formatting; human review mitigates this.
