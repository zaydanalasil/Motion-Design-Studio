# HIBI — Project Framework (Phase 1 → Phase 2 findings appended)

**HIBI is a fictional brand.** A premium hibiscus-inspired sparkling beverage
created purely as a learning and portfolio-development spec project. It is not
a real company, client or product. **No health, medical or nutritional claims**
may be made about it, in any frame, caption or portfolio text.

**Status: Phase 2 research complete (2026-12-25) — see §8–17. Primary
direction recommended: Route 2 “Many Names, One Ruby” with a clear glass
bottle hero pack (§15). The advertisement has not been generated, no
storyboard exists and all creative direction remains subject to the brief
freeze in §17.**

## 1. Creative brief — open decisions (Phase 2 to resolve)

| Decision | Options to investigate | Phase 1 position |
|---|---|---|
| Communication objective | Brand launch / product hero / social short / loopable web piece | Undecided |
| Target audience | e.g. premium RTD drinkers, design-led younger adults, gifting/occasion market — to be researched, not assumed | Undecided |
| Packaging format | Slim can / glass bottle / both with a hero SKU | Undecided — affects all product animation |
| Advertising concept | Product reveal / ingredient ritual / typographic / lifestyle-consumption (no people needed?) | Undecided — Phase 2 develops 2–3 routes |
| Visual style | Photoreal product film / stylised 2.5D / flat graphic SVG-HTML / hybrid | Undecided |
| Production technique | 2D · 2.5D · SVG · HTML/CSS/JS · AI video · hybrid per shot | Undecided — code/SVG experiments first (Stage 9) |
| Aspect ratios/platforms | 16:9 hero + 9:16 & 1:1 social crops, safe areas per platform | To confirm at brief freeze |
| Typography | Display + supporting fonts, licence basis, exact “HIBI” wordmark treatment | Undecided — wordmark/labels composited separately, never AI-generated |
| Sound direction | Music character, foley (can-open, pour, bubbles), impacts/whooshes, licence log | Direction only; no audio in Phase 1 |

## 2. Candidate creative elements (hypotheses to test, not decisions)

Ruby-red liquid and hibiscus petals; carbonation bubbles; condensation on
pack; premium packaging with rich product lighting; liquid movement; elegant
product reveal; dynamic typography; carefully synchronised sound design.
Each must earn its place in a concept route and survive QA (physically
plausible liquid/bubbles/condensation, consistent pack geometry).

## 3. Storyboard — status: not started (template ready)

Phase 2 storyboard will use `03_TEMPLATES/project_templates.md`: one panel per
beat with duration, camera, on-screen text (exact copy), motion, transition
and sound cue. No panels are drawn in Phase 1; drawing them now would
pretend decisions exist.

## 4. Shot list — status: not started (template ready)

Planned columns: Shot ID · purpose · duration · technique (code/SVG/AI/edit)
· assets needed · text/logo elements composited · status. Every storyboard
beat must map to ≥1 shot before Stage 10 begins.

## 5. Motion system (provisional — to be validated in experiments)

- **Language:** smooth, premium, restrained; hero moves slow and confident,
  secondary motion (bubbles, petals, condensation) delicate.
- **Easing:** ease-out arrivals, long decelerations for reveals; overshoot
  minimal; no squash/stretch on packaging.
- **Rhythm:** cuts and accents aligned to a beat grid; sound sync planned
  from storyboard stage.
- **Reusable-system candidates** (only promote after proof): bubble field,
  condensation highlights, petal drift, reveal transition, kinetic-type
  staggers → `02_REUSABLE_COMPONENTS/` in Phase 2 if proven.

## 6. Non-negotiables

Exact “HIBI” spelling everywhere; all critical text/logos/labels designed and
composited separately — never trusted to AI video generation. Product
proportions/packaging checked in QA. Sound licences recorded. Masters outside
Git; finals delivered per `04_EXPORT_DOCUMENTATION/export_specs.md`. $0 spend.

## 7. Phase 2 entry sequence

Discovery/research → 2–3 concept routes → brief freeze → visual identity →
storyboard → shot list → asset prep → code/SVG motion experiments → per-shot
animation/AI tests (tools recorded in registry) → edit/composite → sound →
QA → export → portfolio documentation → retrospective.

---

# Phase 2 Findings (2026-12-25) — Discovery, Research & Concepts

*Research and concept development only. No images, video or audio generated,
no storyboard finalised, nothing spent. “Reported” = creator/source says it;
“Observed” = present on the page itself. No credits, metrics or techniques
have been invented.*

## 8. Research findings

**Method:** searches of Behance/Vimeo/studio and campaign coverage, then
direct fetches of the key project pages (below). Informal creative research —
this does **not** establish market demand for any product.

**Recurring professional techniques identified:**
1. **Transformation as the idea** — droplets/splashes metamorphosing into
   ingredients, fruit or swirls (Poppi/CGI) rather than decorative splashes.
2. **Macro product detail** — close-ups, condensation texture, shallow depth
   of field (3EP/Fanta) to sell tactility and refreshment without dialogue.
3. **Colour-world per brand/flavour** — nostalgic saturated colour (Poppi)
   vs painterly, moody still-life (Ghia) as opposite premium poles.
4. **Type as motion system** — kinetic text + transitions explicitly used to
   *set* a reusable brand motion style (Fresco/Buff Motion; MyAqua).
5. **Simple-shapes 2D** — smooth transitions + short text beats can carry a
   complete promotional spot without simulation (MyAqua/Fromsquare).
6. **Sound as a credited discipline** — Poppi's page credits a dedicated
   sound designer alongside 3D artists; rhythm/sync is planned, not added last.
7. **Differentiation devices in crowded sparkling-water** — AHA: surprise
   flavour pairings + a repeatable verbal hook (“Can I Get an AHA?”) aimed
   psychographically at “people open to new experiences” and at a usage
   occasion (*reported*, Chief Marketer 2021). Spindrift: subtraction —
   strip the set to fruit + cans and one plain claim (*reported*, Marketing
   Dive 2018). Lesson for HIBI: one memorable device beats generic splash.

**Impractical for us at $0:** Houdini/Cinema4D liquid simulation teams,
photoreal CGI render pipelines, celebrity live-action, broadcast shoots.
**Learnable at $0:** composition, colour scripting, transformation logic,
kinetic-type timing, simple-shapes 2D, and designed (vector) product masters.

## 9. Reference advertisements / projects

### R1 — Poppi Cans (CGI Project) — PrePost 3D, Behance 2023
https://www.behance.net/gallery/176060095/Poppi-Cans-CGI-Project
- *Reported:* deformation, geometry nodes and liquid simulations; cans and
  droplets turn into fruit; splashes become gravity-defying swirls.
  Credits incl. creative directors/3D artists Britta McPherson & Ben Webber,
  Houdini artist, 2D motion artist Haseeb Khan, sound designer Jonathan Waller.
- *Effective because:* transformation is tied to flavour, with a credited
  sound pass. *Learn/reproduce:* the droplet→ingredient metamorphosis idea in
  2D/SVG. *Impractical:* the simulation pipeline and team.

### R2 — OSHEE Sparkling (Times Square 3D Product Animation) — Jake Pawlowski, Behance 2024
https://www.behance.net/gallery/204957741/OSHEE-Sparkling-Water
- *Reported:* 3D product animation as the primary launch asset for a sparkling
  bottled water launch, shown in Times Square; tools listed include Blender,
  After Effects, Photoshop, Illustrator.
- *Learn:* a single product hero + launch context can carry a spot.
  *Impractical:* full 3D product animation pipeline (Phase 3 may test a
  minimal browser/2.5D equivalent instead).

### R3 — Ghia (CGI Animation & Stills) — PrePost 3D et al., Behance 2026 (independent spec exploration)
https://www.behance.net/gallery/248485713/Ghia-(CGI-Animation-Stills)
- *Reported:* inspired by Ghia's painterly, vintage world — rich colour,
  surreal balance; gravity-defying still life of cocktail/ingredient
  vignettes; photographic, moody lighting, layered compositions, small
  animated moments between reality and the slightly impossible.
- *Learn:* still-life vignette composition + moody lighting can be adapted
  in 2.5D collage. *Impractical:* photoreal simulation. Note: like HIBI,
  this is a spec exploration — a useful precedent for portfolio framing.

### R4 — FANTA “Be More” promo — 3EP Studios, Vimeo 2020
https://vimeo.com/435120493
- *Reported:* 3D CGI product rendering + liquid simulation; bright, upbeat,
  close-ups, shallow depth of field, vibrant palette; studio works from
  supplied CAD or models from scratch.
- *Learn:* macro close-ups and ingredient energy. *Impractical:* liquid sim.

### R5 — MyAqua Promotional Animation — Fromsquare Studio, Behance 2025
https://www.behance.net/gallery/227821167/MyAqua-Promotional-Animation
- *Reported:* colourful, light spot built on simple shapes, smooth
  transitions and short texts complementing visuals; some scenes frame-by-frame
  for an organic feel.
- *Learn:* this is our feasible lane — simple shapes + short kinetic text,
  achievable in SVG/HTML. Typography stays exact because it is designed.

### R6 — Fresco Brand Animation — Buff Motion, Behance 2022
https://www.behance.net/gallery/146665827/Fresco-Brand-Animation
- *Reported:* kinetic text, photography and playful transitions, produced
  through storyboard/design/animation/sound, explicitly “setting the brand
  motion style for future projects.”
- *Learn:* kinetic type as a *system*, not a one-off effect — directly
  transferable to a HIBI type-led route.

### R7 — AHA Sparkling Water, “Can I Get an AHA?” — Coca-Cola / agency Preacher (reported 2021)
https://www.chiefmarketer.com/coca-cola-launches-first-marketing-campaign-for-aha-sparkling-water/
- *Reported:* 15/30-second spots built on a repeatable verbal device;
  surprise flavour pairings; psychographic (“open to new experiences”) and
  occasion-based targeting rather than demographics.
- *Learn:* one memorable hook + a clear occasion. *Not applicable:* celebrity
  casting, TV/radio buy. No health claims are implied for HIBI.

### R8 — Spindrift first national campaign (reported 2018)
https://www.marketingdive.com/news/spindrift-sparkling-water-taps-superfan-kristen-bell-for-first-national-c/527591/
- *Reported:* differentiation by simplicity — clearing the set to fruit and
  cans with one plain line; 15–60s digital video.
- *Learn:* subtraction and a single proof visual. HIBI must not copy its
  ingredient claims; the *craft* lesson is clarity.

### R9 — Hibiscus-drink cultural grounding (reference only)
https://en.wikipedia.org/wiki/Hibiscus_tea and
https://www.alexandraantoine.com/shop/hibiscus-screenprint
- *Observed/reported:* the ruby roselle drink has many names and homes —
  bissap (Senegal/Burkina Faso etc.), zobo (Nigeria), sobolo (Ghana),
  karkadé (Egypt/Sudan), sorrel (Caribbean/Jamaica), agua de Jamaica (Mexico).
- *Use with care:* accurate names/contexts, credited sources, no invented
  “tribal” patterns or borrowed heritage claims for a fictional brand.
  HIBI may be *inspired by* these global traditions; it must not pretend to
  originate from or represent them.

## 10. Product-positioning hypotheses (creative exercise, not market validation)

| Hypothesis | Audience / personality | Emotional appeal & differentiation | Packaging & motion implications | Weakness / generic risk |
|---|---|---|---|---|
| **P1 Premium botanical refreshment** | Design-conscious adults; refined, sensory | Quiet luxury; ruby ritual; stands apart from soda codes | Glass bottle; slow petal/liquid motion, still-life | Pastel “wellness” cliché; risk of implying health benefits (prohibited); can feel slow/generic |
| **P2 Global hibiscus heritage, contemporary** | Culturally curious, younger adults; warm, proud, contemporary | Belonging/discovery: “many names, one ruby drink”; strongest story asset | Bottle anchor + kinetic names; rhythmic type/sound | Tokenism/accuracy risk if researched superficially; needs credited sources |
| **P3 Youthful pop refreshment** | 18–34 short-form viewers; playful, bold, internet-first | Instant fun, shareability, loops | Can; fast morphs/splashes (Poppi lane) | Most crowded/generic; splash cliché; AI consistency hardest |
| **P4 Bold fruit-floral energy** | Creators/energetic occasions; confident, rhythmic | Punchy type + fizz; high thumb-stop | Can/bottle; beat-cut kinetic type | Slides into energy-drink codes; still needs P2's story to differ |

**Strongest motion potential:** P2 (kinetic typography + rhythm + a ruby
colour-wipe system) fused with P1's premium final packshot restraint —
without adopting P1's wellness clichés or P3's splash dependence.

## 11. Packaging comparison

| Criterion | Slim aluminium can | Clear glass bottle | Premium plastic bottle |
|---|---|---|---|
| Visual appeal / recognisability | Familiar, shelf-standard, colour-wrap | Distinctive silhouette; **ruby liquid visible** — a real HIBI asset | Generic; signals economy |
| Animation suitability | Excellent (simple cylinder/profile, easy master) | Very good as a *designed vector master* reused every shot | Good shape, poor material read |
| Reflections / materials | Clean gradients, easy condensation graphics | Glass highlights sell premium; stylised 2.5D keeps it controllable | Muddy highlights, cheap-looking |
| Condensation | Easy droplet graphics on metal | Droplets + glass highlights = hero tactility (R2/R4 lesson) | Possible but less premium |
| Label / typography | Wrap distorts type; small print wraps | Flat label area; wordmark stays legible — critical (type rule) | Label area fine, material undermines it |
| Camera / lighting | Easy hero angles | Macro glass/liquid shots available; backlight through ruby liquid | Limited premium angles |
| AI consistency ease | Easiest for AI (opaque, uniform) | Hardest for AI (transparency distortion) — solved by *not* using AI for the pack: one designed master asset | Medium |
| Production difficulty | Low | Medium (master design effort up front, then reused) | Low |

**Recommendation: clear glass bottle as the hero pack.** Not because cans are
bad — cans win on ease — but because visible ruby liquid, a legible flat
wordmark label and a premium silhouette give HIBI a recognisable identity
that cans (Poppi/OSHEE lane) don't. The consistency problem is solved by
designing the bottle once as a vector master and compositing it (studio rule:
critical product geometry is never left to AI). Plastic is rejected.

## 12. Three creative routes

### Route 1 — “Ruby Ritual” (premium botanical still-life)
- **Idea:** a single ruby droplet becomes a petal, a bloom, then the bottle — a quiet ritual of colour. *Message:* HIBI is a considered, sensory refreshment moment. *Audience:* design-conscious premium buyers. *Emotion:* calm anticipation → satisfaction. *Personality:* elegant, assured.
- **Visual:** deep ruby/burgundy, cream, glass; painterly still-life vignettes (R3); elegant high-contrast type (font TBD, licensed); petal motifs; generous negative space.
- **Motion:** slow ease-out; macro droplet → petal unfurl (SVG morph) → liquid-ribbon path transition → bottle rise through the ribbon; condensation sparkles; letters settle into place. Liquid is drawn paths, not simulation.
- **Beats (not a storyboard):** hook droplet/petal shadow → colour spreads → bottle introduced in ribbon → pour payoff → slow packshot hold → wordmark reveal, closing line TBD (no claims).
- **Sound:** sparse plucked notes/piano, droplet “plink” signature, glass + pour foley synced to picture.
- **Feasibility:** high in 2.5D SVG/HTML collage + bottle master; AI optional for textures only. *Risks:* wellness cliché, too slow for short-form, crude petal shapes, glass looking fake if pushed photoreal.
- **Portfolio value:** art direction, 2.5D compositing, SVG morph/path animation, premium type and sound sync.

### Route 2 — “Many Names, One Ruby” (global heritage kinetic typography) ★ recommended
- **Idea:** the same ruby drink answers to many names — bissap, zobo, sorrel, karkadé… — words land in rhythm, then converge into HIBI. *Message:* one ruby drink, many cultures, one contemporary brand. *Audience:* culturally curious younger adults. *Emotion:* recognition, rhythm, prideful discovery. *Personality:* warm, confident, contemporary.
- **Visual:** warm cream, rich ruby, deep charcoal; bold display type as the hero graphic; flat shapes; glass bottle anchored centre-frame; names visually distinct but systemised (one type family, colour-wipe transitions).
- **Motion:** percussive kinetic type (R5/R6 lane): words pop/stack/slide on a beat grid; ruby colour-wipe between names; bottle lands and stops the rhythm; names swirl into a petal/ring around the pack; final letters lock up. Camera mostly locked — type is the camera.
- **Beats:** hook — rapid name-stack with a beat → development — names accumulate, colour wipes → product — bottle lands centre, rhythm resolves → payoff — names converge into the ring/wordmark → closing packshot hold, line TBD.
- **Sound:** rhythm-led contemporary track (licensed), type-impact pops, colour-wipe whoosh, signature droplet plink on convergence; foley kept light.
- **Feasibility:** very high — HTML/SVG kinetic type is precisely controllable, bottle is one master, no liquid simulation needed; every letter exact by design. *Risks:* cultural accuracy (mitigated by R9 sourcing + credits), typographic clutter, sloppy rhythm, mobile legibility.
- **Portfolio value:** kinetic typography systems, brand identity design, culturally researched storytelling, rhythm/sound sync — the most client-transferable skill set of the three.

### Route 3 — “Pop! Metamorphosis” (playful transformation loops)
- **Idea:** a droplet bursts into petals, fruit shapes and letters in a fast, loopable metamorphosis ending on the pack. *Message:* HIBI = pure fun fizz. *Audience:* 18–34 short-form. *Emotion:* surprise/delight. *Personality:* bold, playful.
- **Visual:** saturated ruby/magenta/cream, rounded bold type, floating ingredient graphics; can or bottle.
- **Motion:** fast morphs, splash swirls, smear transitions, loop point; camera pushes/spins.
- **Beats:** hook burst → transformations → spinning hero → loop back to droplet → CTA burst.
- **Sound:** pop/fizz risers, beat drop, whooshes.
- **Feasibility:** medium-low at $0 — asset/timing volume is high, AI morphs melt labels/type, free-tier limits unverified. *Risks:* splash cliché (the exact thing R1 does with a full pro team), generic soda codes, QA at speed.
- **Portfolio value:** short-form loop craft — real but narrower than Routes 1–2 for premium client work.

## 13. Production feasibility model

Ratings: ● strong ◐ workable ○ weak (for *our* $0/Arena constraints, informed by §8–9).

| Method | Control | Product consistency | Type accuracy | Precision | Quality potential | Learning | Free-tier fit | Complexity/time | Reusability |
|---|---|---|---|---|---|---|---|---|---|
| 1 Pure AI video | ○ | ○ | ○ | ○ | ◐ (unpredictable) | ◐ | ○ unverified credits | Deceptively high (retakes) | ○ |
| 2 AI video + separate type | ◐ | ○ | ● (composited) | ◐ | ◐ | ◐ | ○ unverified | High | ◐ |
| 3 AI image → animate | ◐ | ◐ if master is ours | ● if composited | ◐ | ◐ | ● | ○ unverified | Medium | ◐ — Phase 3 *test only*, non-product shots |
| 4 HTML/CSS/JS 2D | ● | ● (master asset) | ● | ● | ◐–● stylised | ● | ● | Medium, learnable | ● |
| 5 SVG animation | ● | ● | ● | ● | ◐–● stylised | ● | ● | Medium | ● |
| 6 Hybrid 2.5D (SVG/HTML + compositing) | ● | ● | ● | ● | ● | ● | ● | Medium | ● |
| 7 Conventional edit/composite | ● | ● | ● | ● | ● | ● | ◐ tool to choose/test | Medium | ● |
| 8 AI backgrounds + manual product graphics | ◐ | ● (manual pack) | ● | ◐ | ◐–● | ● | ◐ unverified | Medium | ◐ |

**Best balance: Methods 4+5+6+7** — designed bottle/wordmark masters in
SVG/HTML, kinetic type and petal/liquid-ribbon animation in code, assembled
in an editor/compositor (tool to be selected and tested in Phase 3; none is
installed or verified yet). Method 8 may be *tested* for non-critical
backgrounds only if a genuinely free tier is confirmed. Methods 1–3 are
rejected as the primary route: against R1/R2/R4, the pro versions need
simulation teams — at free tier we would inherit the failure modes
(melting labels, wrong text) without the control.

## 14. Creative scoring (transparent; weights sum to 100%)

Score = Σ(score × weight) ÷ 10 → /10. Reasoning is per-criterion in §12.

| Criterion (weight) | R1 Ruby Ritual | R2 Many Names ★ | R3 Pop Metamorphosis |
|---|---|---|---|
| Originality (15%) | 7 | 9 | 5 |
| Advertising effectiveness (15%) | 7 | 8 | 7 |
| Visual appeal (15%) | 9 | 8 | 8 |
| Motion opportunities (15%) | 8 | 9 | 9 |
| Production feasibility (15%) | 8 | 9 | 5 |
| Product consistency (10%) | 8 | 9 | 4 |
| Typography/branding (5%) | 6 | 10 | 6 |
| Portfolio value (10%) | 9 | 9 | 7 |
| **Weighted total** | **7.85/10** | **8.75/10** | **6.50/10** |

Key reasoning: R1 wins visual appeal but risks wellness genericness and
short-form passivity. R2's name-convergence device is the most ownable,
its motion *is* typography (exact, codeable, reusable), and its feasibility
is highest — hence the lead despite R3's equal motion opportunity (scored
down on feasibility/consistency: morphs at free tier melt the product, per
§13). R3 is not a bad concept; it is the most expensive-looking and the
most cliché-exposed. Scores were assigned from §12's risk/feasibility
analysis, not retro-fitted to a preferred winner.

## 15. Recommended direction

**Primary: Route 2 — “Many Names, One Ruby”**, with the clear glass bottle
(§11) as hero pack.
- *Does best:* ownable idea, exact typography, rhythmic kinetic motion,
  highest feasibility, strong portfolio transfer (identity + type systems).
- *Strongest alternative:* Route 1 “Ruby Ritual” — better photographic
  richness and premium calm; weaker hook speed and closer to wellness cliché.
- *Borrow (sparingly, without incoherence):* from R1 — the droplet→petal
  signature as the single opening/convergence transition and a slow,
  premium final packshot hold; from R3 — exactly one pop-metamorphosis
  beat (a name becomes a droplet), not a splash system.
- *Why first:* it demonstrates the rarest junior-portfolio skills —
  researching a real cultural story accurately, building a kinetic-type
  brand system in code, and syncing motion to sound — at $0 with full
  control. That is a stronger client signal than an AI splash imitation.

## 16. Outstanding decisions

- Exact names/spellings/contexts to use (verify each against R9-grade
  sources; credit them in portfolio notes) and final closing line (no claims).
- Fonts: display + supporting families with documented open/licence basis.
- Music/sound source and licences; signature sting design.
- Bottle label/wordmark design (vector master) and palette final values.
- Primary duration/ratio (proposal: ~15–20s, 9:16-first with 16:9 hero cut —
  to confirm at brief freeze).
- Editor/compositor + render-capture route: select and *test* in Phase 3.

## 17. Phase 3 requirements (production planning — not started)

1. Freeze brief for Route 2 (objective, audience, ratios, approvals, $0).
2. Visual identity v1: palette, type system, bottle/wordmark masters (SVG).
3. Storyboard (template in `03_TEMPLATES/`) → shot list mapped beat-by-beat.
4. Motion experiments: kinetic-type timing prototype + droplet→petal test.
5. Tool tests only where genuinely free: editor/render route; optional
   AI background test (non-product elements); record everything in the
   tool registry. No other generation until shot list exists.
6. Sound plan + licence log skeleton; QA per `00_SYSTEM/quality_control.md`.
