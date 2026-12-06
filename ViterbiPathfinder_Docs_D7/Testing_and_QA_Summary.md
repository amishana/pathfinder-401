# Testing and QA Summary

## What Was Tested

Testing covered four main areas:

### 1. Extraction Accuracy
Generated faculty profiles were compared field-by-field against the source CVs. Checks included:
- Research summary accuracy and completeness
- Correct parsing of appointment titles and departments
- Publication year, venue, and author accuracy
- Correct identification of awards vs. research grants

### 2. Data Integrity
- Duplicate detection: uploading the same CV twice should not create two records
- Repeat loads: re-running `load_db.py` on existing faculty should update, not duplicate
- Package version tracking: each load increments the version number correctly
- Missing section handling: CVs without publications, honors, or patents sections load without errors

### 3. Failure Recovery
- Incomplete inputs: CVs with minimal content (single page, missing sections) are handled gracefully
- Database rollback: if a load fails mid-way, the database is not left in a partial state
- API key expiry: endpoints return a clear error message rather than crashing
- Supabase connection failure: search and faculty endpoints return 503/fallback responses, not unhandled exceptions

### 4. Search Quality
- Expected faculty appear in results for queries matching their research areas
- Faculty with relevant publications rank above those with only tangential matches
- Supporting evidence shown per result matches the query
- Both keyword-specific queries (e.g. "BERT") and natural language queries (e.g. "researchers studying language models") return relevant results

---

## Test Suite

A test suite of 100+ cases was written covering:

| Test area | Cases |
|-----------|-------|
| Profile generation (CV → JSON) | Variety of CV formats and lengths |
| Duplicate uploads | Same faculty uploaded twice in both "new" and "existing" modes |
| Database rollback | Simulated mid-load failure |
| Unusual name formats | Apostrophes, hyphens, nicknames, two-word last names |
| Missing required fields | CVs missing publications, appointments, or research sections |
| Empty search results | Queries with no matching faculty |

**All test cases passed.**

---

## Known Issues and Gaps

| Issue | Severity | Notes |
|-------|----------|-------|
| Scraper breaks if USC directory page layout changes | Medium | CSS selectors may need updating; use `--debug` flag to inspect raw HTML |
| Profile picture not reliably extracted | Low | `og:image` selector works on some pages but not all Viterbi directory pages |
| LLM occasionally misclassifies a research grant as an honor | Low | Human review step catches these before DB write |
| DuckDuckGo rate-limits the scraper | Low | 1.5s delay between requests helps; wait a few minutes if search returns no results |
| No test coverage for the frontend JS | Low | Manual testing only; no automated browser tests |

---

## How to Run Tests

The test suite lives in `viterbi-faculty-search/tests/`. To run:

```bash
cd viterbi-faculty-search
arch -arm64 activate/bin/python3 -m pytest ../tests/ -v
```

> Note: Tests that write to the database require a live `DATABASE_URL`. Tests that only test CV parsing can run without it.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| pytest | Test runner |
| PyMuPDF | PDF text extraction validation |
| Trojan AI Gateway | CV structuring (integration tests) |
| psycopg3 | Database write/read verification |
| Manual review | Profile accuracy vs. source CV |
