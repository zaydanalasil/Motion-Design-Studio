# Production Workflow — 16 Stages

Tool-agnostic pipeline for every project (2D, 2.5D, SVG, HTML/CSS/JS, kinetic
type, product/brand/logo/social work, AI-video hybrids). AI generation is one
option inside Stage 10 only — it does not replace design, code, vector work,
editing or compositing, which usually give better control of text, logos and
product accuracy.

**Gate rule:** do not move to the next stage until its completion criteria are
met and the “document before moving on” item is recorded (project framework /
production log in GitHub, brief/trackers in Drive).

| # | Stage | Objective → Completion criteria (all must hold) |
|---|---|---|
| 1 | Discovery | Understand the job, audience, constraints, budget ($0 unless approved). Done when: project type, platform/ratio and success definition are written down. Mistake: starting from a tool instead of a problem. Document: discovery notes. |
| 2 | Creative research | Gather references/competitors/techniques (links + notes, not downloaded media hoards). Done when: research summary exists and is separated from ideas. Mistake: copying a reference instead of learning from it. |
| 3 | Concept development | Generate 2–3 genuinely different routes. Done when: each route has a one-line idea, visual/motion language, risks and cost. Mistake: falling in love with the first concept. Document: concept comparison. |
| 4 | Creative brief | Freeze chosen route: objective, audience, message, deliverables, aspect ratios, timeline, approvals. Done when: brief is signed off in the project doc. Mistake: vague brief (“make it premium”). |
| 5 | Visual identity | Colour, typography, composition, lighting/material direction, motion language, sound direction. Done when: a small reusable visual system exists (tokens/fonts/palette recorded). Mistake: designing frames before the system. |
| 6 | Storyboarding | Panel-per-beat storyboard with timing, camera, text and sound cues. Done when: a viewer can “watch” the piece from panels alone. Mistake: pretty panels with no timing. Use template in `03_TEMPLATES/`. |
| 7 | Shot planning | Shot list: ID, purpose, duration, assets, technique, technique owner/tool, status. Done when: every storyboard beat maps to ≥1 planned shot. Mistake: unplanned shots discovered mid-production. |
| 8 | Asset preparation | Build/prepare vectors, type, packaging/product assets, images, audio (licensed). Done when: every asset is named per file rules, sourced/licensed, and stored in its authoritative home. Mistake: assets only in Arena staging. |
| 9 | Motion experimentation | Cheap code/SVG/AI tests of the riskiest movements (reveals, liquid, type). Done when: chosen motion tests pass QA previews. Mistake: testing everything at full quality. Only proven tests become reusable components. |
| 10 | Animation / AI generation | Produce shots by the planned technique per shot. Record tool+model+settings per generation in the tool registry/project log. Done when: shots exist at working quality with consistency checks passed. Mistake: one AI model for everything; trusting AI with critical text/logos/labels (prohibited — composite separately). |
| 11 | Editing & compositing | Assemble shots, composite text/logos/product fixes, transitions, colour. Done when: picture lock candidate plays start-to-finish. Mistake: polishing unapproved shots. |
| 12 | Sound design | Music/foley/impacts/whooshes/ambience synced to picture; loudness consistent; licences recorded. Done when: sound pass + licence log complete. (No audio is generated in Phase 1.) |
| 13 | Quality assurance | Run `quality_control.md` checklists; score Technical and Creative separately. Done when: no critical failures open. Mistake: QA by vibes. |
| 14 | Export preparation | Export per `04_EXPORT_DOCUMENTATION/export_specs.md` (ratios, naming, masters outside Git, delivery copies). Done when: exports verified by playback/inspection. |
| 15 | Portfolio documentation | Case-study notes: brief, concept, process, tools, before/after, lessons, links to finals. Done when: another person could understand the piece from the record. |
| 16 | Retrospective | What worked/failed, promote proven pieces to reusable components, update standards/registry/index. Done when: log entry + updated index exist. Mistake: skipping this — it is where the studio compounds. |

**Tools column (per stage):** record the *actual* tool used for that stage in
the project log (codec/editor/browser/AI service). “Recommended tools” are
suggestions only; capabilities in [tool_registry.md](tool_registry.md) are
labelled verified/unverified and must never be assumed.
