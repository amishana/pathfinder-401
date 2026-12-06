# Operations Runbook

## Monitoring and Logs

The backend logs all requests and errors to stdout (the terminal where uvicorn is running). Key log lines to watch:

| Log pattern | Meaning |
|-------------|---------|
| `search: database connection error` | Supabase is unreachable — check DATABASE_URL and Supabase status |
| `search: unexpected error` | Unexpected backend error — full traceback follows |
| `scrape VIT-FAC-XXXX: error (non-fatal)` | USC profile scrape failed for one faculty member — others unaffected |
| `faculty_update VIT-FAC-XXXX failed` | PATCH save failed — check DATABASE_URL and Supabase connection |
| `faculty_delete VIT-FAC-XXXX failed` | DELETE failed — check if faculty ID exists and DB is reachable |

There is no persistent log file by default. To capture logs to a file:

```bash
arch -arm64 activate/bin/python3 -m uvicorn api:app --reload 2>&1 | tee api.log
```

---

## Common Incidents and Fixes

### Search returns 503 "Database unavailable"
- Supabase is unreachable or the connection has timed out.
- Check that `DATABASE_URL` uses port **6543** (transaction pooler), not 5432.
- Restart uvicorn — the connection is re-established at startup.

### "AuthenticationError: Expired Key" in logs
- The Trojan AI Gateway API Key has expired.
- Generate a new key and update `OPENAI_API_KEY` in `.env`.
- Restart uvicorn.

### CV upload fails at the "Processing…" stage
- Usually a Trojan AI Gateway API error (expired key, rate limit, or malformed PDF).
- Check the uvicorn terminal for a 422 or 502 error and the detail message.
- Confirm the PDF contains extractable text (not a scanned image).

### Backend won't start: `ModuleNotFoundError`
- A dependency is missing from the virtual environment.
- Run: `arch -arm64 activate/bin/pip install -r requirements.txt`
- For scraper specifically: `arch -arm64 activate/bin/pip install beautifulsoup4 requests`

### `arch: activate/bin/python3 isn't executable`
- You are running the command from the wrong directory.
- Make sure you are inside `viterbi-faculty-search/` before running any `arch -arm64 activate/bin/python3` command.

### Faculty profile shows outdated data
- The database may have an older package version.
- Re-run `load_db.py` for that faculty member, or use the Edit feature in the Manage tab to update fields directly.

### Scraper finds wrong USC profile page
- Run with `--debug` to save the raw HTML: `python ../scrape_profiles.py --debug VIT-FAC-XXXX`
- The HTML is saved to `scrape-debug/VIT-FAC-XXXX.html` for inspection.
- If the directory URL pattern changed, update `DIRECTORY_URL` in `scrape_profiles.py`.

---

## Key Rotation

### Trojan AI Gateway API Key
1. Generate a new Trojan AI Gateway API Key from your USC account.
2. Update `OPENAI_API_KEY` in `.env`.
3. Restart uvicorn.
4. Note the new key's expiry date and set a calendar reminder.

### Supabase DATABASE_URL
1. Go to Supabase dashboard → Project Settings → Database → Connection string.
2. Select **Transaction pooler** and copy the string (port 6543).
3. Update `DATABASE_URL` in `.env`.
4. Restart uvicorn.

---

## Backup and Restore

**Primary backup:** The `faculty-json-outputs/` folder contains the full JSON package for every faculty member. These are committed to git and represent the full source of truth for the database.

To rebuild the entire database from JSON packages:
```bash
cd viterbi-faculty-search
arch -arm64 activate/bin/python3 ../load_db.py
```

**Scrape data backup:** The `scraped-profiles/` folder contains a JSON snapshot of each faculty member's scraped USC profile data (education, contact, photo URL). These are also committed to git and are not overwritten by `load_db.py`.

---

## Scheduled Tasks

There are no automated scheduled tasks currently running. The following should be run manually as needed:

| Task | Command | When |
|------|---------|------|
| Reload all faculty to DB | `python ../load_db.py` | After bulk JSON edits |
| Scrape all USC profiles | `python ../scrape_profiles.py` | After bulk faculty additions |
| Scrape one faculty member | `python ../scrape_profiles.py VIT-FAC-XXXX` | After manual profile addition |

---

## Post-Handoff Ownership

After the course ends, the stakeholder should:
1. Transfer ownership of the GitHub repository to their own account.
2. Update `DATABASE_URL` if the Supabase project is migrated.
3. Renew the Trojan AI Gateway API Key before it expires.
4. Ensure the backend is running on a persistent server if the tool needs to be always-on.
