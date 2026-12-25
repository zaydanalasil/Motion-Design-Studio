# Decision Record

Durable decisions, newest last. Supersede — do not silently rewrite — old entries.

## 2026-12-25 — Storage split of responsibility
GitHub = authoritative for code/SVG/templates/technical docs. Google Drive
(`Motion Design Studio`) = project documentation source of truth. Arena
workspace = temporary staging only. Media masters outside Git. Rationale:
prior workspace-storage failure; Git history belongs to source, not binaries.

## 2026-12-25 — Drive connector trust level
Trust verified operations only (Docs/Sheets/Slides CRUD, small HTML, tiny PNG
download — see connector audit). MP3/WAV/MP4/large binaries unverified;
100 MB upload limit noted. Always read back after writes. Native Docs/Sheets/
Slides creators lack parent-folder params — place via Drive parents; disable
Google-type conversion for source files.

## 2026-12-25 — Lightweight repository
Few well-designed files over many empty folders; every folder contains a real
file; `.gitignore` excludes media masters/renders/caches; no generated media
in Phase 1; update existing index/log records instead of duplicating.

## 2026-12-25 — Tool-agnostic production
16-stage workflow independent of any AI service; per-tool capabilities recorded
in `tool_registry.md` as verified/unverified. Arena, Google Flow and OpenArt
are candidates to test in later phases, not foundations. $0 budget: no paid
access without explicit approval.

## 2026-12-25 — Critical typography never from AI generation
All important text, prices, logos and product labels are designed/composited
separately (SVG/HTML/editing) and proofed. Applies to every project incl. HIBI.

## 2026-12-25 — HIBI is a fictional spec project
Premium hibiscus sparkling beverage concept for learning/portfolio. No real
client, no health/medical/nutritional claims. Phase 1 = framework only;
audience, packaging, concept, visual style, ratios and technique remain open
decisions for Phase 2. No advertisement generated in Phase 1.
