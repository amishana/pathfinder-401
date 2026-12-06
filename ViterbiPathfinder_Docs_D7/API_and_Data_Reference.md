# API and Data Reference

**Base URL (local):** `http://127.0.0.1:8000`

All endpoints return JSON. No authentication is required (admin-only tool on a local network).

---

## Endpoints

### GET /search

Search faculty by natural language or keywords.

**Query parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Search query |

**Example:**
```
GET /search?q=machine+learning+robotics
```

**Response:**
```json
{
  "query": "machine learning robotics",
  "results": [
    {
      "faculty_id": "VIT-FAC-0001",
      "name": "Jane Smith",
      "score": 0.87,
      "evidence": [
        { "kind": "research_summary", "text": "Current work develops...", "score": 0.91 },
        { "kind": "publication", "text": "Deep learning for robot navigation...", "score": 0.84 }
      ]
    }
  ]
}
```

**Errors:**
- `503` — Database unavailable (Supabase unreachable)
- `500` — Unexpected server error

---

### GET /faculty

List all faculty members in the database.

**Response:**
```json
{
  "faculty": [
    { "faculty_id": "VIT-FAC-0001", "name": "Jane Smith" },
    { "faculty_id": "VIT-FAC-0002", "name": "John Doe" }
  ]
}
```

---

### GET /faculty/{faculty_id}

Get the full JSON package for a faculty member. Falls back to local JSON files if the database is unreachable.

**Example:**
```
GET /faculty/VIT-FAC-0001
```

**Response:** Full faculty package (see Faculty Package Schema below).

**Errors:**
- `404` — Faculty member not found

---

### PATCH /faculty/{faculty_id}

Update a faculty member's research fields, contact info, or links. Saves to Supabase and re-embeds all evidence.

**Request body** (all fields optional):
```json
{
  "summary": "Current work focuses on...",
  "domains": ["Machine Learning", "Robotics"],
  "methods": ["Reinforcement Learning", "Computer Vision"],
  "applications": ["Autonomous Vehicles", "Healthcare"],
  "email": "jsmith@usc.edu",
  "links": [
    { "link_type": "official_profile", "url": "https://viterbi.usc.edu/directory/faculty/Smith/Jane" },
    { "link_type": "google_scholar", "url": "https://scholar.google.com/citations?user=..." }
  ]
}
```

**Response:**
```json
{ "faculty_id": "VIT-FAC-0001", "status": "updated" }
```

**Errors:**
- `404` — Faculty member not found
- `502` — Save failed (database error)

---

### DELETE /faculty/{faculty_id}

Permanently delete a faculty member and all their associated data (evidence, publications, awards, patents, package versions).

**Example:**
```
DELETE /faculty/VIT-FAC-0001
```

**Response:**
```json
{ "deleted": "VIT-FAC-0001", "name": "Jane Smith" }
```

**Errors:**
- `404` — Faculty member not found
- `502` — Delete failed (database error)

---

### POST /cv-upload

Upload a faculty CV PDF and generate a structured draft for review. This is a slow endpoint (30–90 seconds) while the LLM processes the CV.

**Form data:**
| Field | Type | Description |
|-------|------|-------------|
| `file` | file | PDF file |
| `mode` | string | `"new"` (new professor) or `"existing"` (update) |
| `faculty_id` | string | Required if `mode` is `"existing"` |

**Response:**
```json
{
  "draft_id": "d-abc123",
  "status": "pending",
  "name": "Jane Smith",
  "faculty_id": "VIT-FAC-0001",
  "mode": "new"
}
```

**Errors:**
- `422` — CV parsing failed (malformed PDF or missing required fields)
- `409` — Conflict (faculty already exists when mode is "new", or ID not found when mode is "existing")
- `502` — Backend/LLM error

---

### GET /reviews

List CV upload drafts.

**Query parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | `pending` (default), `approved`, `rejected`, or `all` |

**Response:**
```json
{
  "drafts": [
    { "draft_id": "d-abc123", "status": "pending", "name": "Jane Smith", "created_at": "2026-11-30T10:00:00Z" }
  ]
}
```

---

### GET /reviews/{draft_id}

Get the full detail of a draft, including the generated package, any conflicts with existing data, and extraction notes.

---

### GET /reviews/{draft_id}/cv

Stream the uploaded PDF for the given draft (for review comparison).

---

### POST /reviews/{draft_id}/approve

Approve a draft and load it into the Supabase database. Triggers USC profile scraping in the background.

**Response:** Updated draft summary with `"status": "approved"`.

---

### POST /reviews/{draft_id}/reject

Reject and discard a draft.

**Response:** Updated draft summary with `"status": "rejected"`.

---

## Faculty Package Schema

The canonical data structure for a faculty member. Stored as JSON in `faculty-json-outputs/` and in Supabase.

```json
{
  "faculty_id": "VIT-FAC-0001",
  "identity": {
    "canonical_name": "Jane Smith",
    "preferred_display_name": "Jane Smith",
    "usc_email": "jsmith@usc.edu",
    "appointments": [
      {
        "title": "Associate Professor",
        "unit": "Thomas Lord Department of Computer Science",
        "appointment_type": "Primary"
      }
    ]
  },
  "research": {
    "summary": "Current work develops...",
    "domains": ["Machine Learning", "Robotics"],
    "methods": ["Reinforcement Learning"],
    "applications": ["Autonomous Vehicles"]
  },
  "publications": [
    {
      "title": "Paper title",
      "authors": "Smith J., Doe J.",
      "venue": "NeurIPS",
      "publication_year": 2024,
      "doi": "10.1145/...",
      "publication_type": "conference"
    }
  ],
  "honors": [
    { "honor": "NSF CAREER Award", "year": 2022 }
  ],
  "patents_and_inventions": [
    { "title": "...", "jurisdiction_identifier": "US1234567", "status": "granted" }
  ],
  "links": [
    { "link_type": "official_profile", "url": "https://viterbi.usc.edu/directory/faculty/Smith/Jane" },
    { "link_type": "google_scholar", "url": "https://scholar.google.com/..." }
  ],
  "review_history": [
    { "review_date": "2026-11-30", "reviewer": "Profile review page", "decision": "Approved for database" }
  ]
}
```

**Link types:** `official_profile`, `lab`, `personal`, `google_scholar`, `github`, `linkedin`, `recent_publications`, `other`

---

## Database Schema (Supabase)

| Table | Key columns |
|-------|-------------|
| `faculty` | `faculty_id` (PK), `canonical_name`, `current_version`, `usc_profile`, `profile_picture`, `title`, `education`, `contact` |
| `package_versions` | `faculty_id` (FK), `version`, `package` (JSONB) |
| `evidence` | `faculty_id` (FK), `kind`, `text`, `embedding` (vector 384) |
| `publications` | `faculty_id` (FK), `title`, `authors`, `venue`, `year`, `doi` |
| `awards` | `faculty_id` (FK), `title`, `sponsor`, `grant_number`, `status`, `amount` |
| `patents` | `faculty_id` (FK), `title`, `jurisdiction_identifier`, `status` |

All related tables cascade-delete on `faculty` deletion.
