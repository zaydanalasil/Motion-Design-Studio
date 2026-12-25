# Motion-Design-Studio

A lightweight, tool-agnostic studio for learning and portfolio motion design —
2D/2.5D animation, SVG and HTML/CSS/JavaScript animation, kinetic typography,
product and brand animation, logo reveals, social ads, and carefully controlled
AI-video experiments. **Zero-budget project:** no paid tools, subscriptions,
credits or stock assets without explicit approval.

**Status (2026-12-25): Phase 1 — foundation.** Standards, workflow and the
HIBI project framework are established. No advertisement, video, audio or
generated media has been produced yet. Start with
[PROJECT_INDEX.md](PROJECT_INDEX.md) for current status and next actions.

## Storage architecture (source of truth by type)

| Location | Authoritative for |
|---|---|
| **GitHub (this repo)** | Code (HTML/CSS/JS), SVG, templates, technical docs, configuration, version history |
| **Google Drive** — folder `Motion Design Studio` | Project briefs, trackers, decks, storyboards-as-documents, schedules, reviews |
| **Arena workspace** | Temporary staging/rendering only — never permanent storage |
| **Outside Git** | Large audio/video masters and any large binary media |

See [00_SYSTEM/file_management_rules.md](00_SYSTEM/file_management_rules.md).
Connector limits are recorded honestly there: small text/HTML and a tiny PNG
passed controlled Drive tests; MP3/WAV/MP4 and large binaries are **unverified**
via this connector (100 MB upload limit in the connector schema).

## Structure

```text
Motion-Design-Studio/
├── README.md                  ← this file
├── PROJECT_INDEX.md           ← status, deliverables, issues, next actions
├── PRODUCTION_LOG.md          ← dated production/decision entries (updated in place)
├── GOOGLE_DRIVE_CONNECTOR_AUDIT_20261225.md  ← connector capability audit
├── 00_SYSTEM/                 ← workflow, standards, file rules, QA, tool registry, decisions
├── 01_BRAND_PROJECTS/HIBI/    ← fictional spec beverage project (framework only)
├── 02_REUSABLE_COMPONENTS/    ← proven reusable components (none yet — see README there)
├── 03_TEMPLATES/              ← reusable project templates
├── 04_EXPORT_DOCUMENTATION/   ← export specs and delivery checklists
└── 99_ARCHIVE/                ← retired material (policy in its README)
```

## Key documents

- [Project Index](PROJECT_INDEX.md) — where things stand and what to do next
- [Production Log](PRODUCTION_LOG.md) — continuity record across sessions
- [Workflow](00_SYSTEM/workflow.md) — the 16-stage reusable pipeline
- [Design Standards](00_SYSTEM/design_standards.md) — creative, animation,
  typography, product and sound standards
- [File Management Rules](00_SYSTEM/file_management_rules.md) — storage, naming, media rules
- [Quality Control](00_SYSTEM/quality_control.md) — checklists and scoring
- [Tool Registry](00_SYSTEM/tool_registry.md) — verified vs unverified tool capabilities
- [Decision Record](00_SYSTEM/decision_record.md)
- [HIBI Project Framework](01_BRAND_PROJECTS/HIBI/hibi_project_framework.md) —
  fictional spec project; framework only, no ad generated
- [Export Specs](04_EXPORT_DOCUMENTATION/export_specs.md)

## Drive documentation

Folder **Motion Design Studio**:
https://drive.google.com/drive/folders/1-eeJ4QHt2nYLaazoHRYQNDIpP4scpmMd

- Studio Operations and Workflow ·
  https://docs.google.com/document/d/1yInBBM_bBCFEbX2JznG4U-yke3_nrO2fVXrtNGEC9WY/edit
- Motion Design Quality Standards ·
  https://docs.google.com/document/d/1EmpUeYavY9qFMhuBWZX2AEVArnb8nJ4mwAAwgEFWaZg/edit
- HIBI Project Framework ·
  https://docs.google.com/document/d/1FKzH__VvIoKVBAEc7lY4sbSU36RSv3IO1goF9tyorjI/edit
- Project Index ·
  https://docs.google.com/document/d/1M88YT5Yed0Ke-hjEkU7a53Bn-xgU-Q0P4_rM-xox-zc/edit

(The separate folder `MOTION_DESIGN_CONNECTOR_TEST_20261225` holds the earlier
connector-test artifacts and is left untouched.)

## Principles

Inspect before modifying · prefer few, well-designed reusable files · never
commit generated media or secrets · verify by reading back, never claim an
unverified operation succeeded · update existing records instead of creating
duplicates.
