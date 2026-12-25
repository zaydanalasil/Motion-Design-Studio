# File Management Rules

## Storage architecture (authoritative homes)

| Location | Store | Never store |
|---|---|---|
| **GitHub repo** (this repo) | HTML/CSS/JS, SVG, reusable components, templates, technical docs (`00_SYSTEM/`), project frameworks, configuration, small reviewed text assets | Video/audio masters, large images, ZIP dumps, renders, secrets/keys, personal data |
| **Google Drive** — `Motion Design Studio` folder | Google Docs briefs/frameworks, Sheets trackers, Slides decks, schedules, review docs, asset inventories/links | Code source of truth, anything requiring Git history/diff, unverified large binaries as “masters” |
| **Arena workspace** | Temporary staging: files being processed/rendered/uploaded via `file_path` | Anything that must persist — it is **not** permanent storage |
| **Outside Git** (Drive web upload / local / object store) | MP4/WAV masters, large media, final exports > connector limits | — |

Verified connector facts (2026-12-25 audit,
[../GOOGLE_DRIVE_CONNECTOR_AUDIT_20261225.md](../GOOGLE_DRIVE_CONNECTOR_AUDIT_20261225.md)):
Drive search/list/get, Doc/Sheet/Slides create-read-edit, small `text/html`
file create-read-update-rename-move-copy, and download of a 69-byte PNG are
verified. **MP3/WAV/MP4/WebP/ZIP/large images are unverified**; connector
schemas state a 100 MB Arena upload limit. Reading back after every upload is
mandatory — a creation response alone is not proof.

Notes: native Docs/Sheets/Slides creators have no parent-folder parameter —
place files with Drive `create_file`/`update_file` parents. For source files
(HTML/CSS/JS/JSON/SVG) set `disable_conversion_to_google_type=true` so Drive
does not silently convert them into Google Docs.

## Naming & structure

- Descriptive `snake_case` filenames (`hibi_shotlist_v01.md`); versions as
  `v##`, never `final_final2`.
- One canonical file per purpose; update in place. No duplicate logs/docs.
- No empty folders: a folder exists when it contains a real file (README,
  template or asset). `.gitignore` excludes media masters/renders/caches —
  if Git ignores a file you expected to commit, that is the system working;
  move the master to its proper home and commit only a link/reference.
- Commit small, reviewed source + docs. Never commit API keys, credentials,
  or personal information. No base64-embedded media in source files.

## Continuity records (update in place)

- `PROJECT_INDEX.md` — status, deliverables, unresolved issues, next actions.
- `PRODUCTION_LOG.md` — dated entries per phase/decision.
- `00_SYSTEM/decision_record.md` — durable decisions and why.
- Drive `Project Index` Doc mirrors the index for human reading; GitHub remains canonical for code-linked records.

## Budget rule

$0. No subscriptions, credits, templates or stock purchases. If a task needs
payment, stop, state the cost and limitation, and wait for explicit approval.
