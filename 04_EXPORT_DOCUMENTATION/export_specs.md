# Export Documentation & Specs

Applies at Workflow Stage 14. Confirm platform specs at export time —
platforms change them; record the spec actually used per deliverable.

## Aspect ratios (plan from Stage 4, deliver as needed)

| Use | Ratio | Notes |
|---|---|---|
| Hero / portfolio / YouTube | 16:9 (1920×1080 working target) | Master composition reference |
| Vertical short-form | 9:16 (1080×1920) | Extra safe margins for UI overlays; legibility at small size is critical |
| Square feed | 1:1 (1080×1080) | Recompose, do not blind-crop; keep packshot/text inside safe area |

Design every composition so the hero product and critical text survive all
planned crops. Exact brand spelling and CTA placement are re-proofed per ratio.

## Naming & storage

`project_deliverable_ratio_v##.ext` (e.g. `hibi_hero_16x9_v01.mp4`).
Masters and final exports live **outside Git**; delivery copies are linked
from the Drive project folder. Note the connector limit: Drive uploads via
this connector are stated ≤100 MB and MP4 upload is **unverified** — use
Drive web/manual upload or another verified route for finals, and record
which route was used. Git commits only export *documentation* (this file,
per-project export notes), never the media.

## Pre-export checklist

- [ ] Picture lock after QA (no open criticals); Technical + Creative scores recorded
- [ ] All critical text/logos/labels composited separately and proofed (never AI-generated)
- [ ] Audio: sync checked, loudness consistent, every licence recorded
- [ ] Correct ratio/resolution/codec/container for the platform spec recorded
- [ ] Playback verified full-length on a real player at device size
- [ ] File named per rules; master + delivery copy locations recorded in project log/Drive index
- [ ] Portfolio documentation (Stage 15) drafted from actual settings/files used
