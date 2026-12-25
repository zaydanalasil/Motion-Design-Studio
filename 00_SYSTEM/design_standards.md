# Design Standards

Reusable across all project types. Project-specific choices are recorded in
each project's framework doc; this file is the studio baseline.

## A. Creative direction (required for every project)

Record explicitly: brand personality · target audience · communication
objective (single main message) · visual concept · art direction · colour
system (with roles, not just hex values) · typography system · composition
rules · lighting/material direction where relevant · motion language · sound
direction · intended platform(s) and aspect ratio(s). If any item is
“undecided”, say so and name the stage by which it will be decided — never
let defaults decide silently.

## B. Animation principles

- **Timing & spacing** carry the meaning: acceleration/deceleration sell
  weight and intent; even spacing reads as mechanical.
- **Easing:** choose deliberately (ease-out for entrances/arrivals, ease-in
  for exits/departures, custom curves for hero moves). Random easing = random feel.
- **Anticipation, follow-through, overshoot:** small preparatory move before
  a main action; secondary elements settle after the primary lands; overshoot
  only where the brand personality allows playfulness.
- **Squash & stretch:** powerful in character/graphic 2D; restricted or
  absent in product realism (a can must not deform unless the concept owns it).
- **Hierarchy of movement:** one hero move per beat; background/secondary
  motion supports, never competes. **Motion restraint** is a quality: if
  everything moves, nothing is emphasised.
- **Camera:** moves need motivation (reveal, follow, emphasise); lock off
  when the product/type must be read.
- **Continuity:** objects keep identity, direction, scale and branding across
  cuts/transitions; transitions (cut, match, wipe, morph) chosen by rhythm.
- **Visual rhythm:** sync cuts and moves to a beat grid (and, later, to sound).
- **Frame composition:** check every held frame as a still — balance, safe
  areas, focal point, negative space.

2D/graphic work: principles above are the craft itself. Product-focused work:
the same principles apply, constrained by physical plausibility, brand
geometry and packshot legibility.

## C. Typography

Readability hierarchy: message → supporting line → legal/small print.
Standards: safe margins for platform UI (short-form video needs extra inset);
short line lengths; contrast verified on the actual background (including
moving backgrounds — add scrims/shadows if needed); mobile legibility tested
at small size; **exact brand spelling** proofed character-by-character; CTA
placement consistent and unobstructed. Font pairing: max two families unless
the concept demands more; record licence basis for every font.

Text animation must preserve readability while moving (stagger by word/line,
not letter-salad); kinetic type is choreography, not decoration.

> **Rule:** AI-generated video must not be trusted to reproduce important
> text, prices, logos or product labels accurately. All critical typography,
> logos and labels are designed and composited separately (SVG/HTML/editing),
> then checked in QA.

## D. Product animation

Consistent proportions and packaging geometry across shots; camera angles
planned per shot (hero 3/4, top, detail macro, final packshot); materials
read correctly (glass/metal/liquid/paper respond differently to light);
reflections and highlights controlled, not random; condensation droplets,
particles and liquid effects follow gravity/scale plausibility; reveals are
staged (occlusion → hero → detail → packshot) rather than arbitrary spins;
final packshot is a clean, approved composition held long enough to read.

## E. Sound design (approach; no audio generated in Phase 1)

Layers: music (mood + edit rhythm) · foley (product-handling realism) ·
impacts (accents aligned to beats) · whooshes (transitions, used sparingly) ·
transitions · environmental ambience (space/premium feel). Sync every accent
to picture events; keep loudness consistent across cuts and deliverables;
record **licensing/usage rights for every sound and track** before export.
AI-generated audio, if ever used, gets the same licence/quality scrutiny as
any other source — unverified by default.

## F. Quality assurance (summary — checklist in quality_control.md)

Evaluate: visual consistency · animation smoothness · timing · composition ·
typography · product accuracy · brand coherence · audio synchronisation ·
technical export quality · platform suitability. Score **Technical
correctness** and **Creative quality** separately (see quality_control.md);
neither score may mask the other.
