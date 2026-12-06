# Handoff Checklist and Verification Log

*Date of handoff: December 2026*

---

## Checklist

### Code and Repository
- [ ] Stakeholder has OWNER or ADMIN access to the GitHub repository
- [ ] Default branch (`main`) is correct and up to date
- [ ] All branches merged or documented
- [ ] Final version tagged in git (e.g. `v1.0.0-d7`)
- [ ] `.env.example` is in the repo root with all required variables documented
- [ ] `.env` is NOT committed (verify with `git log --all -- .env`)

### Accounts and Access
- [ ] Supabase project ownership transferred to stakeholder
- [ ] Stakeholder can log into Supabase dashboard and see the database
- [ ] Trojan AI Gateway API Key transferred securely to stakeholder (not via email or Slack)
- [ ] Any other service accounts (Vercel, etc.) transferred to stakeholder

### Secrets and Config
- [ ] `DATABASE_URL` (Supabase transaction pooler, port 6543) confirmed working for stakeholder
- [ ] `OPENAI_API_KEY` (Trojan AI Gateway) confirmed working; expiry date noted: _______________
- [ ] `.env.example` updated to reflect all current environment variables

### Data
- [ ] All faculty JSON packages in `faculty-json-outputs/` are committed and up to date
- [ ] `scraped-profiles/` snapshots committed
- [ ] Database has been verified to contain all expected faculty records
- [ ] Stakeholder can run `load_db.py` to rebuild the database if needed

### Documentation
- [ ] All docs in `Project_Docs_D7/` are complete and accurate
- [ ] README_QuickStart.md tested: a new developer followed it and successfully ran the backend
- [ ] API_and_Data_Reference.md endpoint examples verified against the running backend
- [ ] Operations_Runbook.md reviewed with stakeholder

### Verification
- [ ] Stakeholder can clone the repo, configure `.env`, and start the backend locally
- [ ] Search returns results for a test query
- [ ] A test CV can be uploaded, reviewed, and approved end-to-end
- [ ] Manage tab shows all faculty; Edit and Delete work correctly
- [ ] USC profile scrape runs after approval (check uvicorn logs)

### Expiry Dates
| Item | Expiry Date | Impact if Expired |
|------|-------------|-------------------|
| Trojan AI Gateway API Key | _______________ | CV uploads fail with "Authentication Error" |
| Supabase free tier (if applicable) | _______________ | Database paused; search and profiles fail |

---

## Verification Log

| Step | Verified by | Date | Notes |
|------|-------------|------|-------|
| Backend starts and /faculty returns data | | | |
| Search returns results | | | |
| CV upload end-to-end (upload → review → approve) | | | |
| Scraper runs and fills USC profile after approve | | | |
| Manage tab: edit and delete work | | | |
| Stakeholder access to Supabase | | | |
| Stakeholder access to GitHub repo | | | |
| Stakeholder confirmed receipt of secrets | | | |

---

## Stakeholder Sign-Off

> I confirm that I have received access to all code, accounts, and credentials listed above, and that I can successfully run and deploy the Viterbi Pathfinder system.

**Name:** _______________________________

**Date:** _______________________________

**Signature:** _______________________________
