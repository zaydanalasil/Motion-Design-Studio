# Quality Control

Run at Stage 13 (and informally at every stage gate). A piece may not ship
with an open **critical** failure.

## Checklists

**Visual / animation:** consistency with the visual system · smoothness (no
dropped/janky motion) · timing & easing intent readable · composition of held
frames · hierarchy of movement (one hero per beat) · continuity across cuts ·
camera moves motivated.

**Typography:** exact spelling proofed · hierarchy clear · safe margins for
platform UI · contrast on real (moving) backgrounds · mobile/small-size
legibility · CTA placement consistent · **no critical text/logo/label sourced
from AI generation** — all composited separately and proofed.

**Product:** proportions/packaging consistent · angles as planned · materials,
reflections, highlights plausible · condensation/particles/liquid physical ·
hero shot strong · final packshot clean and held to read.

**Audio:** sync to picture · loudness consistent · no clipping/distortion ·
licence recorded for every element · foley/ambience support, not distract.

**Technical / platform:** correct aspect ratio & resolution per
[export specs](../04_EXPORT_DOCUMENTATION/export_specs.md) · codec/container
as specified · playback verified on a real player/device size · file naming
per rules · masters stored outside Git, delivery copies linked from Drive
project docs · no secrets/personal data in outputs or repo.

## Scoring — two separate scores, each /5

| Score | Measures |
|---|---|
| **Technical correctness** | Smoothness, timing precision, typography accuracy, product accuracy, audio sync, export/platform correctness, continuity |
| **Creative quality** | Concept strength, visual/motion language coherence, brand personality, composition, rhythm/restraint, memorability |

Report both scores with evidence (timestamps/frames checked). Guidance:
5 = release-ready; 4 = minor polish only; 3 = fixable weaknesses — document
and decide; ≤2 or any critical failure = do not ship. A high Technical score
must never mask weak Creative quality, or vice versa.

## QA record

For each project keep in its framework/log: reviewer, date, version checked,
checklist result, both scores, critical/major/minor issues, and disposition
(fixed / accepted-risk / deferred with reason).
