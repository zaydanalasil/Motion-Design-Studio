# Project Index — Motion Design Studio

Single continuity record. Update this file in place; do not create duplicates.
Last updated: **2026-12-25 (Phase 3 complete — brief freeze & identity V1; awaiting §28 approvals)**.

## Current status

| Item | Status |
|---|---|
| Phase | 3 — HIBI brief freeze & visual identity V1 ✅ complete (awaiting user approvals; no media generated, no storyboard) |
| Repository | GitHub `zaydanalasil/Motion-Design-Studio`, branch `arena/07115aa9-motion-design-studio` |
| Code/assets | SVG identity masters in `01_BRAND_PROJECTS/HIBI/identity/` (8 editable files); no media generated |
| Generated media | None (no video, audio or images generated in Phases 1–3) |
| Spending | $0 — no subscriptions, credits or purchases |
| Drive production folder | `Motion Design Studio` — https://drive.google.com/drive/folders/1-eeJ4QHt2nYLaazoHRYQNDIpP4scpmMd |
| Next phase | Phase 4 — motion experiments + sound plan (only after framework §28 approvals) |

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
| HIBI | Fictional spec premium hibiscus sparkling beverage | Phase 3 complete — frozen brief, identity V1 (§18–28); STOPPED for approval | Route 2 “Many Names, One Ruby”; Fraunces+Inter (OFL); glass bottle SVG masters in `identity/`. Not a real client; no health/medical/nutritional claims. |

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
4. **Fonts**: Fraunces + Inter selected; SIL OFL 1.1 licences verified from primary files (framework §21). Font *files* not yet obtained (production step in Phase 4); local rendering UNVERIFIED (not installed in sandbox).
5. **Audio library/licensing**: no tracks selected; licensing must be recorded
   per track before use in any export.
6. **Render/export tooling**: not chosen or tested yet. Phase 3 SVGs are XML-validated but could not be rendered in the sandbox (no SVG renderer installed) — render test is a Phase 4 task.

## Next recommended actions (Phase 4 entry — after §28 approvals)

1. **User approvals first:** closing line, cultural names/framing, palette,
   typography, wordmark A, bottle, graphic language, motion principles
   (framework §28).
2. Motion experiments per §26 (kinetic-type timing + droplet/petal tests)
   using the identity SVG masters; obtain Fraunces/Inter files officially,
   convert wordmark to outlines, render-test all SVGs with correct fonts.
3. Sound plan + licence log skeleton; select/test editor & render-capture route.
4. Only then: storyboard → shot list (Phase 5). No production before that.
5. Spot-test one representative production-size image upload to Drive before
   relying on Drive for image masters.

## Deliverables — Phase 2

- [x] PR #1 merged to `main` (`fdc82da`, 2026-12-25)
- [x] Web research: 9 references recorded with links/credits/technique notes (framework §9)
- [x] Positioning hypotheses P1–P4 compared (framework §10) — creative exercise, not market validation
- [x] Packaging comparison → clear glass bottle hero pack recommended (framework §11)
- [x] Three concept routes: Ruby Ritual / Many Names, One Ruby / Pop! Metamorphosis (framework §12)
- [x] Production feasibility model for 8 methods → hybrid 2.5D code/SVG + compositing (framework §13)
- [x] Weighted scoring: Route 2 — 8.75/10 · Route 1 — 7.85/10 · Route 3 — 6.50/10 (framework §14)
- [x] Recommendation + borrows + Phase 3 requirements (framework §15–17)
- [x] No advertisement, storyboard, images, video or audio generated; $0 spent

## Deliverables — Phase 3

- [x] PR #2 merged to `main` (`7f7e940`, 2026-12-25)
- [x] Frozen creative brief — “Many Names, One Ruby” (framework §18)
- [x] Cultural naming verification + presentation rules (framework §19)
- [x] Colour palette (2 alternatives explored; 9-colour final, contrast computed) (§20)
- [x] Typography: Fraunces + Inter, SIL OFL 1.1 verified from licence files (§21)
- [x] Wordmark: 3 directions explored, Direction A selected (§22)
- [x] Graphic language: droplet / petal ring / orbit / ruby wipe (§23)
- [x] SVG bottle master + flat bottle + label front (`identity/`, 8 files) (§24–25)
- [x] Motion identity principles + honest quality review (§26–27)
- [x] STOPPED at §28 approvals — no storyboard, shot list or media; $0 spent

## Decision summary

Full record: [00_SYSTEM/decision_record.md](00_SYSTEM/decision_record.md).
Headlines: GitHub = code source of truth · Drive = documentation source of
truth · Arena = staging only · masters outside Git · tool-agnostic workflow ·
HIBI strictly fictional · $0 budget.
