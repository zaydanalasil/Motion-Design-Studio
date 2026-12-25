# HIBI — Project Framework (Phase 1 → Phase 2 findings appended)

**HIBI is a fictional brand.** A premium hibiscus-inspired sparkling beverage
created purely as a learning and portfolio-development spec project. It is not
a real company, client or product. **No health, medical or nutritional claims**
may be made about it, in any frame, caption or portfolio text.

**Status: Phase 3 complete (2026-12-25) — brief frozen & identity V1 in
§18–28, STOPPED for approval (§28). Direction confirmed: Route 2 “Many
Names, One Ruby”, clear glass bottle. The advertisement has not been
generated, no storyboard or shot list exists, and no media was produced
in Phase 3 (SVG identity masters only).**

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

---

# Phase 3 Findings (2026-12-25) — Brief Freeze & Visual Identity V1

*Brief freeze + identity development only. No advertisement, storyboard,
shot list, video or audio produced; nothing spent. Files this phase:
`identity/` (§24–25). Status at end of phase: **STOP for approval (§28)** —
storyboarding has not started, per instruction.*

## 18. Frozen creative brief — “Many Names, One Ruby”

### A. Brand & product definition
- **HIBI** is a *fictional* premium sparkling hibiscus drink, created purely
  as a learning/portfolio spec project. No real company, product or sale.
- **Product character (design fiction, not claims):** a ruby-red sparkling
  drink in a clear glass bottle; tart/floral taste *imagined* for the story
  only — the advertisement makes **no** taste, ingredient, sugar, health,
  “natural” or performance claims.
- **Personality:** warm, confident, contemporary, quietly premium.
- **Intended audience (creative definition, not market research):**
  culturally curious younger adults who notice design and enjoy discovering
  food/drink stories — the Phase 2 psychographic (“open to new experiences”).
- **Positioning:** a contemporary brand *inspired by* the world's hibiscus
  drinks; it borrows no heritage and represents no culture (§19 rules).
- **Distinguishing qualities:** the many-names story, the single ruby colour,
  kinetic typography as the hero motion, and a restrained botanical system.

### B. Advertising objective
- **Single objective:** make the viewer remember **HIBI + ruby colour**
  together after one short viewing.
- **Key takeaway:** “HIBI is the contemporary sparkling drink inspired by the
  hibiscus drinks the world names so many ways.”
- **Emotional response:** curiosity → rhythm/recognition → warm confidence.
- **Communicated attributes (visual only):** ruby liquid, glass quality,
  condensation/tactility, names + regions, one wordmark. No verbal claims.
- **Desired action (fictional context):** brand recall and recognition —
  “the ruby one called HIBI” — not purchase (there is no product).

### C. Core message & closing lines
- **Recommended central message:** *One flower, many names — one ruby drink:
  HIBI.* (`Many names, one ruby.` as the closing line.)
- Alternatives considered:
  1. **“Many names, one ruby.” ★ recommended** — mirrors the name-convergence
     climax exactly; short, ownable, works silent, claims nothing.
  2. “One flower. Many names. HIBI.” — clearer, but longer and lists the
     resolution before the convergence visual lands.
  3. “Taste the colour.” — memorable but generic (usable by any drink);
     rejected as the closer, kept only as a rejected option.
- **Decision needed:** approval of line 1 (§28). Until approved it is a
  recommendation, not a freeze-violating change.

### Formats (working freeze, approval in §28)
~15 s primary piece; **9:16 first** (social), 16:9 hero cut from the same
masters. No people, no locations, no AI-generated packshots.

## 19. Cultural naming verification

Sources: *Hibiscus tea / Roselle juice* (Wikipedia) and *Serious Eats*,
“The History of Hibiscus Drinks in the African Diaspora” (2023); diaspora
names corroborated by the Alexandra Antoine hibiscus screenprint (Phase 2
R9). Checked 2026-12-25. **The drinks are not identical**: recipes vary with
spices, sweetness, serving temperature and occasion by place — the
advertisement must never imply otherwise.

| Display name | Language / context (verified) | Notes for use |
|---|---|---|
| **BISSAP** | Senegal (described as its national drink), Burkina Faso, Côte d'Ivoire, Guinea — West Africa | Usually served cold, sweetened; may take mint/ginger/pineapple |
| **ZOBO** | Nigeria | Local preparations vary (ginger, cloves, nutmeg etc. reported) |
| **SOBOLO** | Ghana (variant spelling “zobolo” also reported) | Chosen spelling: **SOBOLO** (most widely used form in sources) |
| **KARKADÉ** | Egypt & Sudan (Arabic *karkadīh*); also Levant/Italy | Served hot or chilled; wedding/Ramadan contexts reported — do not stage rituals |
| **SORREL** | Jamaica & wider Caribbean | Spiced versions common; Christmas tradition reported — no seasonal claims |
| **AGUA DE JAMAICA** | Mexico (full form *agua de flor de Jamaica*) | One of the *aguas frescas*; chilled |

**Presentation rules (binding for Phase 4):** (1) every name appears with its
region descriptor; (2) copy never says the drinks are “the same” — framing is
“one flower, many names, many recipes”; (3) HIBI is presented as a fictional
contemporary brand *inspired by* these traditions, never as traditional or
representative of any of them; (4) sources credited in portfolio notes;
(5) no staged ceremonies, costumes, invented patterns or “tribal” decoration.
All six names pass verification and are approved *for the brief* — final
copy still requires user approval (§28) and, ideally, review by a
knowledgeable speaker from the relevant cultures before any public portfolio
release (not done in Phase 3; recorded honestly in §27).

## 20. Colour system

**Alternative explored — “Soda Pop”:** coral `#E4572E`, teal `#0F766E`, sunny
cream `#FFE8B6`, navy ink `#14213D`. Rejected: teal fights ruby, reads as
generic soda/energy codes, undermines premium restraint.
**Chosen — Alternative A “Ruby & Botanical Dusk”** (below): ruby leads,
deep botanical green supports, warm cream neutrals, one restrained gold accent.

| Colour | HEX | RGB | Role | Why it belongs |
|---|---|---|---|---|
| HIBI Ruby | `#9E1B32` | 158, 27, 50 | **Primary** — wordmark, liquid mid, fields | The hibiscus-drink colour itself; deep, adult ruby |
| Ruby Bright | `#C12740` | 193, 39, 64 | Liquid highlight, flat bottle | Reads as lit liquid in flat design |
| Ruby Deep | `#6E1224` | 110, 18, 36 | Dark ruby grounds, liquid shadow | Premium depth without black muddiness |
| Botanical | `#22392B` | 34, 57, 43 | **Secondary** — hero/title grounds, cap | Leaf-shadow counterweight to red; avoids “all red” |
| Botanical Mid | `#556B4F` | 85, 107, 79 | Supporting shapes only | Softens green system at small usage |
| Cream | `#F6F0E4` | 246, 240, 228 | **Light background**, label, type on dark | Warm paper neutral; makes ruby glow |
| Ink | `#221C1A` | 34, 28, 26 | **Typography on light**, outlines | Warm black; softer than pure black |
| Taupe (support text) | `#5C554E` | 92, 85, 78 | Secondary copy on cream | Warm grey keeps hierarchy calm |
| Gold | `#C0862B` | 192, 134, 43 | **Accent only** — rules, droplet sparkle, cap band | Precious-metal hint; never text (see contrast) |

**Contrast (computed WCAG ratios, Phase 3):** Ink/Cream **14.81** ·
Ruby/Cream **6.96** · Cream/Ruby **6.96** · Cream/Botanical **10.96** ·
Cream/Ruby Deep **10.42** · Taupe/Cream **6.46** — all pass AA for text.
**Prohibited pairings:** Ruby on Botanical (1.57 — illegible); Gold as text
on Cream (2.77) or Botanical (3.96) — gold is graphic-only.

## 21. Typography system

| | Primary display | Secondary/supporting |
|---|---|---|
| Typeface | **Fraunces** | **Inter** |
| Foundry/designers | Undercase Type (with Phaedra Charles, Flavia Zimbardi) | Rasmus Andersson |
| Official source | https://fonts.google.com/specimen/Fraunces | https://fonts.google.com/specimen/Inter |
| Weights/styles (verified on specimen pages) | 100–900 × roman/italic; variable axes: optical size, wonk, softness, weight | 100–900 × roman/italic; variable optical size/weight |
| Licence (verified from licence files) | **SIL Open Font License 1.1** — https://raw.githubusercontent.com/google/fonts/main/ofl/fraunces/OFL.txt (“Copyright 2018 The Fraunces Project Authors”) | **SIL OFL 1.1** — https://raw.githubusercontent.com/google/fonts/main/ofl/inter/OFL.txt (“Copyright 2020 The Inter Project Authors”) |
| Permissions/restrictions | OFL: use, embed, redistribute, modify freely; must not sell font by itself; keep copyright+licence notices; no Reserved Font Names listed in the fetched licence header; documents made with it are not under OFL. | Same OFL terms. |
| Role | Wordmark, display names, headlines (SemiBold 600 default; Italic for soft accents) | Labels, region descriptors, supporting/micro copy (400–800) |

Rejected: Playfair Display (generic luxury cliché), Space Grotesk (tech
voice, wrong register). **Hierarchy (at 1080-wide reference):** Wordmark
Fraunces 600 (lockup size per layout) · Display names Fraunces 600,
64–96 px, leading 1.05 · Support Inter 400/500, 18–22 px, tracking +2% ·
Micro/labels Inter 500/600, 11–17 px, tracking +18–30% uppercase.
**Status:** licences verified from primary files; font *files* not downloaded
in Phase 3 (no binaries in Git) and local rendering is **UNVERIFIED** (fonts
not installed in the sandbox — SVGs fall back to system serif/sans until
production). Phase 4 step: obtain from Google Fonts officially, keep OFL
notices, convert wordmark to outlines.

## 22. Wordmark explorations → [identity/hibi_wordmarks.svg](identity/hibi_wordmarks.svg)

| Direction | Construction | Strengths | Weaknesses |
|---|---|---|---|
| **A Heritage Serif ★ selected** | Fraunces SemiBold caps, tracking +2%, HIBI | Premium editorial character; distinctive at label size; fits the heritage story; works cream-on-dark and ruby-on-cream | Serif detail needs ≥ ~24 px; not custom-drawn (yet) |
| B Modern Grotesque | Inter ExtraBold caps, tracking +14% | Safest small-size legibility; neutral | Generic; could belong to any tech/drink brand |
| C Soft Lowercase | Fraunces Italic lowercase + gold droplet | Friendly, ownable droplet pairing | Italic lowercase weakens premium/archival tone; droplet alignment renderer-dependent |

**Selected: A**, paired on the label with the ruby droplet above the
wordmark (never replacing letters). Small-size tests are on the sheet.
Production note: convert A to outlined paths once fonts are obtained;
review optical size/wonk afterwards.

## 23. Graphic language → [identity/hibi_graphic_language.svg](identity/hibi_graphic_language.svg)

Four motifs only, reused everywhere: **Ruby Droplet** (signature +
convergence point), **Petal Ring** (five-petal geometry; orbit behind hero
product), **Orbit** (settled names ring the pack, one dot per name), **Ruby
Wipe** (hard-edged, slightly curved field transition with deep-ruby shadow
edge). Supporting devices: gold hairline rules, cream/botanical grounds.
Prohibited: generic botanical clip-art, splash/particle systems, stacked
gradients (single restrained liquid gradient only, in the bottle master),
decorative patterns implying a specific culture.

## 24. Bottle master (profile & files)

Clear glass bottle, 400×720 master space: straight body (x 104–296),
sloped shoulder to a 56-unit neck, short ruby neck band, botanical-green
fluted cap with gold band. Liquid fills body+shoulder (ruby gradient in
master; solid Ruby Bright in flat). Front label 160×216 units at
y 372–588: droplet, “HIBISCUS”, gold rule, **HIBI** wordmark (Direction A,
ruby), “SPARKLING DRINK”, gold rule, and the explicit fictional marker
“FICTIONAL CONCEPT / NOT A REAL PRODUCT”. No volume, barcode, nutrition or
regulatory copy invented — the marker distinguishes design fiction from any
real label language. Files: [master](identity/hibi_bottle_master.svg)
(groups: liquid, glass, highlights, condensation, neckband, cap, label,
wordmark, decor) · [flat](identity/hibi_bottle_flat.svg) (motion experiments)
· [label front](identity/hibi_label_front.svg).

## 25. Identity applications (explorations, not ad scenes)

[Hero composition](identity/hibi_hero_composition.svg) (flat bottle + petal
ring + lockup on Botanical) · [Title card](identity/hibi_title_card.svg)
(Deep Ruby ground, cream lockup) · [Type composition](identity/hibi_type_composition.svg)
(names + regions converging to HIBI; demonstrates the Route 2 type system) ·
[Label front](identity/hibi_label_front.svg) · wordmark & graphic sheets
(§22–23). All editable SVG text/shapes; rendered-preview checking in this
sandbox was **not possible** (no SVG renderer installed — files are
XML-validated; visual QA is a Phase 4 experiment task).

## 26. Motion identity principles (no storyboard yet)

| Principle | Behaviour | Timing / easing | Implementation | Difficulty | Risk |
|---|---|---|---|---|---|
| Name entry | Rise 12 px + fade, one at a time | 320 ms, stagger 70 ms; ease-out `cubic-bezier(.16,1,.3,1)` | CSS/JS transforms on text layers | Easy | Clutter if tempo rushed — enforce beat grid |
| Name beats | Small scale pop 0.97→1.015→1 on accent words | ~180 ms; follows music grid (Phase 4 sound) | JS rAF / CSS keyframes | Easy–Med | Mechanical feel; vary by word length |
| Ruby wipe | Curved ruby field sweeps frame; deep edge trails | 450 ms; ease-in-out `(.65,0,.35,1)` | SVG path translate / HTML clip-path | Medium | Edge aliasing at export — render supersampled |
| Droplet signature | Droplet drops 24 px, lands with 0.92 squash, settles | 260 ms; ease-in fall, soft settle | SVG/JS transform (graphic only) | Easy | Cartoonish if squash grows — cap it |
| Petal unfurl | Ring petals rotate −10°→0 into place, clockwise stagger | 700 ms, stagger 40 ms; ease-out | SVG `<use>` rotate via JS | Medium | Muddy at small sizes; keep ring large/sparse |
| Convergence | Names travel shallow arcs to orbit dots; droplet pulses at centre | 600 ms; ease-in-out | JS interpolation on transform | Medium–Hard | Paths crossing text — test in prototype |
| Product reveal | Bottle rises 40 px as wipe edge passes; one highlight sweep | 800 ms; ease-out | Layered composite (masters) | Medium | Fake-looking highlight — single pass, low opacity |
| Final hold | Lockup fully static ≥1.5 s; no secondary motion | — (sound carries rhythm) | Any | Easy | Dead frame without sound — resolve in Phase 4 sound plan |

## 27. Quality & feasibility review (honest scores)

| Criterion | Score | Honest note |
|---|---|---|
| Brand recognisability | 7 | Colour+droplet+names system is distinctive; wordmark is type-set, not custom-drawn |
| Originality | 8 | Name-convergence device is ownable; droplet/petal motifs kept disciplined |
| Typography quality | 8 | Fraunces/Inter pairing is strong; outline conversion pending |
| Colour harmony | 8 | Contrast computed & passed; gold restraint rule must be enforced |
| Product consistency | 8 | Fixed proportions in two masters; condensate/highlight differences managed by spec |
| Scalability | 7 | Fully vector; microcopy must enforce minimum sizes (fictional marker first to drop at tiny renders) |
| Motion potential | 9 | Type-led system is built for precise code motion (§26) |
| Technical feasibility | 8 | SVG/HTML route sound; *local* font/render verification still UNVERIFIED |
| Cultural accuracy | 7 | Names/sources checked and presentation rules set; **no knowledgeable-speaker review yet** — required before public release |
| Portfolio suitability | 8 | Shows research, identity systems and restraint — the brief for Phase 4 |

**Before identity approval:** user decisions (§28); Phase 4 must (a) obtain
fonts officially + convert wordmark to outlines, (b) render-test all SVGs
with correct fonts, (c) run the §26 motion prototype experiments, (d) seek
cultural review of final copy if a knowledgeable reviewer is available.

## 28. Outstanding decisions — APPROVAL REQUIRED (Phase 3 stops here)

1. **Closing line:** approve “Many names, one ruby.” (recommended) or choose alt 2.
2. **Cultural names & presentation:** approve the six names + region framing (§19 rules).
3. **Colour palette:** approve Alternative A (§20) or redirect.
4. **Typography:** approve Fraunces + Inter (§21).
5. **Wordmark:** approve Direction A (§22) as the working wordmark.
6. **Bottle design:** approve silhouette/cap/label copy incl. fictional marker (§24).
7. **Graphic language:** approve the four-motif system (§23).
8. **Motion identity:** approve §26 principles/timings as Phase 4 prototype targets.

*Deliberately not done: storyboard, shot list, advertisement scenes, video,
audio, compositing. Next step is Phase 4 (motion experiments + sound plan)
only after the above approvals.*
