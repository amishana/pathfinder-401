# Changelog and Version History

All notable changes to the Viterbi Pathfinder project.

---

## [v1.0.0] — 2026-12-06 — Final Handoff (D7)

### Added
- **Admin Manage tab (04):** searchable faculty list with Edit and Delete per professor
- **Profile edit mode:** triggered by `?edit=1` URL param; edits research summary, domains, methods, applications, USC email, and links
- **Delete faculty:** from both the Manage tab and the profile edit bar; calls `DELETE /faculty/{id}` with confirmation modal
- **Links management in edit mode:** add/remove links with type dropdown and URL input
- **USC profile auto-link:** scraper now also patches the found USC profile URL into the package's `links` array after approval
- **USC profile scraping on approval:** `scrape_profiles.py` runs automatically in a background thread after a CV is approved; fills education, contact, and USC profile URL
- `PATCH /faculty/{faculty_id}` endpoint: merges edits into the current package and re-embeds via `load_one`
- `DELETE /faculty/{faculty_id}` endpoint: explicitly deletes from all related tables then faculty row
- Error handling on `/search`: returns 503 on DB connection failure, 500 on other errors, with scroll-to-error on the frontend
- Fallback to local JSON files in `/faculty/{id}` when database is unreachable
- "Back to Manage" nav link on profile page when opened in edit mode
- Hash-based tab routing: `Viterbi_Pathfinder_POC.html#manage` opens directly on the Manage tab

### Changed
- Research summary on profile page: changed from large serif display type to normal body text
- Upload page restructured into two-column layout to fit one viewport without scrolling
- Profile Review page given same viewport-fit treatment
- Upload success button changed from yellow to dark high-contrast style
- Headings on pages 02 and 03 set to `var(--cardinal)` red (instead of `var(--accent)` which resolves to gold in dark mode)
- Links in the Profile Review panel are now clickable
- Profile page "Back to search" nav link dynamically switches to "Back to manage" when in edit mode
- Removed "Research funding" section and "Funding summary" sidebar card from profile page

### Fixed
- Delete button in Manage tab was silently broken: `JSON.stringify` double quotes inside HTML `onclick` attribute were truncating the handler; switched to `data-` attributes
- Hash routing was running before `API_BASE` was declared, causing "Cannot access API_BASE before initialization" error
- Links in profile review panel were showing `[object Object]` instead of clickable URLs

---

## [v0.3.0] — 2026-11-16

### Added
- Merge of Abby's UI redesign (new theme, card layout, typography)
- Upload success button card pattern preserved from prior implementation
- `scrape_profiles.py`: USC Viterbi directory scraper with web search fallback
- `BAAI/bge-small-en-v1.5` embedding model integrated into search pipeline

### Changed
- Removed italic styling from "information" and "CVs" headings; kept "Viterbi" in yellow
- "Add faculty information" heading kept on one line with `white-space: nowrap`
- Press Enter in search bar now scrolls to results

---

## [v0.2.0] — 2026-11-01

### Added
- CV upload pipeline: PDF → PyMuPDF → Trojan AI Gateway structuring → draft review → Supabase
- Profile Review tab (03): view pending drafts, compare against uploaded CV, approve/reject
- Faculty profile page (`profile.html`) with research summary, publications, honors, patents, links
- Hybrid search backend: BM25 + cosine similarity + Reciprocal Rank Fusion

---

## [v0.1.0] — 2026-10-01

### Added
- Initial project setup: FastAPI backend, Supabase schema, Viterbi search frontend
- Faculty JSON package schema and initial data ingestion scripts
- Search bar with basic semantic search
