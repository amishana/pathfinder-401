# Backlog, Known Issues, and Roadmap

## What Is Done

- [x] Hybrid search (BM25 + cosine embedding + Reciprocal Rank Fusion)
- [x] CV upload pipeline: PDF → LLM structuring → admin review → Supabase
- [x] Faculty profile pages with research summary, publications, honors, patents, links
- [x] USC Viterbi directory scraper — runs automatically after CV approval
- [x] Admin Manage tab: search all faculty, edit profile fields, delete faculty
- [x] Profile edit mode: research fields, email, links management, delete
- [x] Error handling on all API endpoints (503 for DB outage, 500 for server errors, 422 for bad input)
- [x] Fallback to local JSON if database is unreachable
- [x] JSON packages as committed source of truth in git

---

## Known Bugs

| Bug | Priority | Workaround |
|-----|----------|-----------|
| Scraper sometimes misses profile picture | Low | Add manually via Edit in Manage tab |
| LLM rarely misclassifies grants as honors | Low | Caught during human review; reject and re-upload |
| DuckDuckGo rate-limits scraper during bulk runs | Low | Add `--no-search` flag and add URLs manually |
| Faculty with names containing apostrophes (e.g. O'Brien) may not match correctly in Manage tab search | Low | Search by partial name |

---

## Prioritized Next Steps

1. **Scrape the web to keep CVs and resumes up to date** — continuously pull from Google Scholar and other sources so faculty profiles stay current without manual re-uploads.
2. **Update professors in the database automatically** — detect when faculty join or leave USC (e.g. via directory changes) and add or remove them from the database without admin intervention.
3. **Query using a link** — allow users to paste a URL (grant solicitation, research brief, project page) into the search bar; the LLM reads the page and returns the best-matched professors.
4. **Link all active awards in each profile** — surface award numbers, unique IDs, monthly report links, and connections to USC static reports directly on the faculty profile page.
5. **Deploy the website** — host the frontend and backend on Vercel (or equivalent) so the tool is always-on and accessible without running a local server.
6. **Extend to a larger faculty base** — the current dataset covers 16 faculty members; scale ingestion and search to 100+ Viterbi faculty.

---

## Technical Debt

- `psycopg3` requires `prepare_threshold=None` for every connection — this is documented in the code but should be enforced via a shared `connect()` helper used everywhere.
- CSS for `Viterbi_Pathfinder_POC.html` and `profile.html` is inline in each file; a shared stylesheet beyond `theme.css` would reduce duplication.
- Draft files are stored as local JSON in the `cv-drafts/` folder; these should be moved to Supabase storage for persistence across server restarts.
