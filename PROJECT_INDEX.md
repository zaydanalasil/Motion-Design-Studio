# Project Index — Motion Design Studio

Single continuity record. Update this file in place; do not create duplicates.
Last updated: **2026-12-25 (Phase 1 complete)**.

## Current status

| Item | Status |
|---|---|
| Phase | 1 — Studio foundation ✅ complete |
| Repository | GitHub `zaydanalasil/Motion-Design-Studio`, branch `arena/07115aa9-motion-design-studio` |
| Code/assets | None yet (by design — Phase 1 is documentation/standards only) |
| Generated media | None (no video, audio or images generated in Phase 1) |
| Spending | $0 — no subscriptions, credits or purchases |
| Drive production folder | `Motion Design Studio` — https://drive.google.com/drive/folders/1-eeJ4QHt2nYLaazoHRYQNDIpP4scpmMd |
| Next phase | Phase 2 — HIBI discovery & concept exploration (not started) |

## Deliverables — Phase 1

- [x] Repository audit (see [PRODUCTION_LOG.md](PRODUCTION_LOG.md), entry 2026-12-25)
- [x] Studio architecture + [file management rules](00_SYSTEM/file_management_rules.md)
- [x] [Workflow](00_SYSTEM/workflow.md) — 16-stage pipeline
- [x] [Design standards](00_SYSTEM/design_standards.md) — creative/animation/type/product/sound
- [x] [Quality control](00_SYSTEM/quality_control.md) — checklists + dual scoring
- [x] [Tool registry](00_SYSTEM/tool_registry.md) — verified vs unverified, zero-budget
- [x] [Decision record](00_SYSTEM/decision_record.md)
- [x] HIBI framework ([GitHub](01_BRAND_PROJECTS/HIBI/hibi_project_framework.md) + Drive Doc)
- [x] Templates ([03_TEMPLATES/project_templates.md](03_TEMPLATES/project_templates.md))
- [x] Export specs ([04_EXPORT_DOCUMENTATION/export_specs.md](04_EXPORT_DOCUMENTATION/export_specs.md))
- [x] Drive docs created & read-back verified (4 docs, links in README)
- [x] Connector audit preserved: [GOOGLE_DRIVE_CONNECTOR_AUDIT_20261225.md](GOOGLE_DRIVE_CONNECTOR_AUDIT_20261225.md)

## Projects

| Project | Type | Phase | Notes |
|---|---|---|---|
| HIBI | Fictional spec premium hibiscus sparkling beverage | Framework only | Not a real client. No health/medical/nutritional claims. Concept, audience, packaging, format, technique all open. See framework doc. |

## Reusable components

None yet. Criteria for promoting work into `02_REUSABLE_COMPONENTS/` are in
that folder's README. First candidates will come from HIBI motion experiments
in Phase 2 (e.g. bubble/condensation systems, reveal transitions) — only after
they are proven in a real project.

## Unresolved issues / unverified capabilities

1. **Drive binary uploads unverified** beyond a 69-byte PNG: MP3/WAV/MP4/WebP/ZIP
   and production-size images not tested. Connector schema states a 100 MB
   Arena upload limit; resumable-upload streaming path untested.
2. **CSS/JS/JSON/SVG Drive uploads** use the same text path as the verified
   HTML test but were not individually tested.
3. **Google Flow / OpenArt**: account access level, free-tier limits, credit
   costs, watermarks and commercial terms are **unverified** — no paid access,
   nothing tested. Registry entries must be filled from actual tests only.
4. **Fonts**: no font licences/files selected yet; pick documented, legally
   usable fonts in Phase 2 (see typography standards).
5. **Audio library/licensing**: no tracks selected; licensing must be recorded
   per track before use in any export.
6. **Render/export tooling**: not chosen or tested yet (Phase 2 experiments).

## Next recommended actions (Phase 2 entry)

1. HIBI discovery: audience options, packaging formats, 2–3 concept routes
   (documented in the HIBI framework — no ad generation yet).
2. Choose fonts + colour-system candidates; record licence basis.
3. Code/SVG motion experiments (text-safe: all critical type composited
   separately) before any AI-video generation.
4. Spot-test one representative production-size image upload to Drive before
   relying on Drive for image masters.

## Decision summary

Full record: [00_SYSTEM/decision_record.md](00_SYSTEM/decision_record.md).
Headlines: GitHub = code source of truth · Drive = documentation source of
truth · Arena = staging only · masters outside Git · tool-agnostic workflow ·
HIBI strictly fictional · $0 budget.
