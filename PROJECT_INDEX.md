# Project Index — Motion Design Studio

Single continuity record. Update this file in place; do not create duplicates.
Last updated: **2026-12-25 (Phase 2 complete — HIBI research & concepts)**.

## Current status

| Item | Status |
|---|---|
| Phase | 2 — HIBI discovery, research & concept development ✅ complete (research/concept only — no media generated) |
| Repository | GitHub `zaydanalasil/Motion-Design-Studio`, branch `arena/07115aa9-motion-design-studio` |
| Code/assets | None yet (Phase 1–2 are documentation/research only; no media generated) |
| Generated media | None (no video, audio or images generated in Phase 1 or Phase 2) |
| Spending | $0 — no subscriptions, credits or purchases |
| Drive production folder | `Motion Design Studio` — https://drive.google.com/drive/folders/1-eeJ4QHt2nYLaazoHRYQNDIpP4scpmMd |
| Next phase | Phase 3 — HIBI brief freeze → visual identity v1 → storyboard → shot list → motion experiments (see framework §17) |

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
| HIBI | Fictional spec premium hibiscus sparkling beverage | Phase 2 complete — research, positioning, packaging, 3 routes, feasibility, scoring, recommendation in framework §8–17 | Recommended primary: Route 2 “Many Names, One Ruby” (kinetic typography), clear glass bottle hero pack; Route 1 “Ruby Ritual” strongest alternative. Not a real client; no health/medical/nutritional claims. |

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

## Next recommended actions (Phase 3 entry)

1. Freeze the HIBI brief for Route 2 (objective, audience, ratios, closing
   line, approvals) — framework §16–17.
2. Visual identity v1: palette values, licensed font choices, bottle/wordmark
   vector masters.
3. Storyboard (template ready) → shot list; then code/SVG motion experiments
   (kinetic-type timing prototype + droplet→petal transition test).
4. Select and *test* the editor/compositor + render-capture route; optional
   AI-background test for non-product elements only, if a genuinely free
   tier is confirmed. Record results in the tool registry.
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

## Decision summary

Full record: [00_SYSTEM/decision_record.md](00_SYSTEM/decision_record.md).
Headlines: GitHub = code source of truth · Drive = documentation source of
truth · Arena = staging only · masters outside Git · tool-agnostic workflow ·
HIBI strictly fictional · $0 budget.
