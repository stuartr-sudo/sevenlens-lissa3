# Brand Foundation — Full Templates

## 1. Naming fan-out prompt (Phase 2 — adapted from 01-K65vd9EYbDU)

```
We're launching a new business. Positioning statement: [paste approved statement from
Phase 1]. Avatar: [avatar]. Category: [category]. Unique mechanism: [mechanism].

Spawn 8 parallel sub-agents. Each proposes 15 distinct brand name candidates under its
ONE assigned constraint:
1. Descriptive — says what the business does (plain or lightly styled)
2. Invented / coined — words that don't exist yet, built for sound
3. Founder / personal — founder names, initials, personas
4. Metaphor / symbol — objects, animals, myths, places that embody the mechanism
5. Compound — two real words fused
6. Foreign-language / Latin-Greek roots relevant to the category
7. Altered spellings / truncations of real words
8. Evocative real words borrowed from adjacent domains

Diverge wildly inside each constraint. Don't self-censor for domain availability,
trademark, or feasibility — I'm going to screen all that later. For each candidate give:
the name, a one-line rationale tied to the positioning, and how it sounds said aloud.
```

Then: aggregate, dedupe (exact + near-duplicates), group by constraint, present the
grouped list. The human shortlists; the agent never picks the winner.

## 2. Screening gate checklists (Phase 2)

**Gate 1 — pronunciation/spelling (radio test)**
- Read each name aloud once to someone (or simulate): can they spell it correctly?
- Say "I work at ___" and "go to ___.com" out loud — any stumble or ambiguity kills it.
- Reject names with two plausible spellings unless both domains will be bought.

**Gate 2 — target-language meaning check**
```
For each shortlisted name, check meaning, slang, connotation, and pronunciation problems
in these languages/markets: [list every market the brand will sell into]. Flag anything
negative, absurd, profane, or unpronounceable, with the specific issue.
```

**Gate 3 — domain availability [HUMAN]**
- Check the exact .com first; acceptable fallbacks only if the positioning survives them
  (e.g. get-name.com, name.co, name + category word).
- Claude may pre-screen (registrar search / availability tooling); the human confirms
  price and purchases. Buy the common misspelling too if Gate 1 flagged one.

**Gate 4 — trademark knock-out (automatable) + formal clearance [HUMAN]**
- Search exact matches AND phonetic equivalents in the classes the business trades in:
  USPTO (US), EUIPO eSearch (EU), WIPO Global Brand Database (international).
- Also search: plain Google ("[name] + [category]"), both app stores, and the company
  registry for the home jurisdiction (e.g. Companies House, state registries).
- A clean knock-out only means "not obviously blocked." Before major spend (signage,
  packaging, ad budgets), **[HUMAN]** commissions formal clearance from a trademark lawyer.
<!-- GAP: database list is general knowledge, not source-derived — verify URLs/coverage at execution time. -->

**Gate 5 — social handles**
- Check the exact handle on every channel the brand will actually use (from the Phase 1
  avatar: where does this avatar live?). Consistent-with-suffix (e.g. @name_hq) is
  acceptable if consistent everywhere. **[HUMAN]** registers survivors immediately.

## 3. Tagline modes (Phase 3)

Generate 20–30 candidates spread across these five modes, all derived from the
positioning statement:

1. **Benefit** — the outcome, compressed ("Meetings that end on time")
2. **Imperative** — command the avatar ("Stop guessing your margins")
3. **Contrast** — against the alternative ("Accounting without the accountant")
4. **Avatar callout** — names who it's for ("Built for solo contractors")
5. **Mechanism** — the unique HOW as hook ("Priced by the job, not the hour")

Rules: under 7 words each; no word the avatar wouldn't say; must make a claim the
positioning can back. Human picks one winner + 2 backups for later ad testing
(`ad-creative` can A/B them as headline variants).

## 4. Logo brief template (Phase 4)

```markdown
# Logo Brief — [Brand]
- Type: mark / wordmark / combination (choose; combination needs both to work alone)
- Usage contexts: 16px favicon, circle-crop social avatar, site header (~32px tall),
  print/invoice (mono), merch/large format
- Hard constraints: works in ONE color; legible at 16px; survives light AND dark
  backgrounds; no fine detail or thin strokes that vanish small; no gradient-dependence
- Personality words (3–5): [from positioning — e.g. precise, warm, unhurried]
- References liked: [links/files + one line why]
- References disliked / never: [e.g. generic swoosh, purple-blue gradient, mascots]
```

## 5. SVG-code logo prompts (Phase 4, Route B — preferred for final marks)

**Geometric mark:**
```
Write an original SVG logo mark for [brand]: [concept from the chosen direction, e.g.
"two interlocking arcs forming a lens aperture"]. Requirements:
- Pure vector primitives (path/circle/rect); no embedded raster, no filters, no text
  elements dependent on installed fonts
- Single <svg> with a square viewBox; mono variant uses currentColor only
- Simplify a favicon variant: the mark reduced to what survives 16px
Deliver: logo-primary.svg, logo-mono.svg, favicon.svg
```

**Wordmark:** audition typefaces first (`website-design` Phase 2C: type the brand name at
display sizes; Fontshare for free faces; reject Inter), then convert the set name to
outlines (opentype.js, or Inkscape `object-to-path`) so the SVG carries no font dependency.
Adjust letter-spacing/terminals in the path data for distinctiveness.

**Preview harness (run before any approval):**
```
Build preview.html showing each SVG at 16, 32, 64, and 400px, each on a white and a
near-black background, plus the favicon inside a mock browser tab. Open it for review.
```

**Favicon rasterization:** `rsvg-convert -w 32` / `-w 16` → PNGs → `.ico` (ImageMagick
`convert`), or any equivalent local tool.

## 6. fal.ai concept-exploration notes (Phase 4, Route A)

- Setup identical to `video-production` Phase 2: fal.ai key in `.env`; paste the target
  image model's "copy content for LLMs" docs into the project.
- Always propose **three distinct directions** (name, vibe, visual device) before
  generating; **[HUMAN]** picks — never one-shot paid generations.
- Cost checkpoint before firing: model, image count, size, estimated cost — wait for
  approval (same gate pattern as `ad-creative` Phase 3).
- Prompt for concepts, not finals: "logo concept sketches, flat vector style, single
  mark centered on plain background, no text" — text render and fine geometry will be
  redrawn in SVG anyway.
- Licensing/uniqueness caveat (from SKILL.md Phase 4.5) applies to every raster output.

## 7. brand-guidelines.md template (Phase 5)

```markdown
# Brand Guidelines — [Name]

## Name
[Name] — rationale: [one line]. Pronounced: [phonetic]. Never spelled: [common errors].
Domain: [domain]. Handles: [@handle — platforms].

## Positioning
For [avatar] who [problem], [Name] is the [category] that [benefit via mechanism],
unlike [alternative].

## Tagline
"[Winner]"  (backups for ad testing: "[B1]", "[B2]")

## Messaging pillars
1. [Claim] — proof: [proof]   (answers avatar problem: [problem])
2. ...
3. ...

## Colors
Primary: #___ (CMYK ___ / RGB ___ / Pantone ___)  Secondary: #___ (…)  Background: #___
Accent strategy: [monochrome / mono + one signal color / restrained accent — per
website-design Phase 2C]. Approved pairings: [list]. Banned mismatches: [list].
Gradient rule: [none / these only]. Pantone for print — [HUMAN] confirms with the
printer if no Pantone book, then append here (video 97).

## Typography
Display: [face] (used rarely — pull quotes) — Headers: [face] — Body: [face].
Download links: [urls]. Never: Inter, default system stacks.
Line heights: body ~140%; headlines 90–110% (scale line height UP as size goes down).
Size cascade: subhead = headline ÷ 2; body = subhead ÷ 2 (video 94).
Don'ts: no bolding random words, no all caps, no extreme tracking or line heights.

## Logo
Files: logo-primary.svg, logo-mono.svg, favicon.svg + 32/16 PNG + .ico
Lockups: primary / secondary / tertiary; horizontal + vertical; responsive versions.
Clear space: [X] × mark height (build the exclusion box from a wordmark element).
Minimum size: 16px (+ mobile minimum). Mono on photos/busy backgrounds.
Don'ts: no stretching, no recoloring outside palette, no drop shadows, no gradients,
no stroke, no placing over images, no scaling/repositioning/modifying, no illegible
color combinations.

## Imagery
Photography style: [rules tied to brand personality]. Illustrations: [each with its
stated purpose — never decoration]. Iconography: [set + usage].

## Layout system
Row margin = longest artboard side ÷ 25. Side margins = ÷ 10. Logo width = 2 × side
margin. Headline sizes in multiples of 8. Full constants: §11.

## Communication style
Voice pillars: [3]. Tone trio: [e.g. bold / energetic / unapologetic].
Voice in action — do: [examples]. Don't: [examples].

## Application templates
[Per scoped deliverables: e.g. 3 social carousel styles, web-page look, poster,
presentation deck.] "The logo is only as good as the system it's built in."

## Voice seeds (→ brand-voice-training)
business-context.md seed: [who we are, what we sell, for whom — from positioning]
beliefs.md seed: [the founding takes behind the mechanism and pillars]
```

Consumers: `website-design` (brand reference + design-system seed — guideline colors/
fonts/logo are binding), `brand-voice-training` (voice seeds), `ad-creative` /
`social-content` (avatar, pillars, tagline).

## 8. Brand strategy document contents (Phase 1 — from 95-y_2P5o_msuo)

The ~40-page strategy document every design decision ties back to (also the hand-off
brief when other designers join — send this instead of re-briefing):

1. Welcome → Introduction → History
2. **Mission & Vision** — curate and propose drafts if the client has none; expect tweaks
   (you don't know why they founded it)
3. **Unspoken truth** — the real motive behind the category (For Hair example: hair care
   isn't aesthetics, it's preserving our youth). Leads the messaging.
4. **Brand values — max three** ("the more values you have, the harder it is to directly
   tie decisions to")
5. **Brand story** — why the client created the brand
6. **Audience persona** — likes, motivations, interests, habits, backgrounds + THREE
   named specific people; write all messaging as if speaking to one of them
7. **Competition** — per competitor: what's good, weaknesses, how we get the edge
8. **Brand messaging** — tone chosen case-by-case from the audience audit
9. **The problem** the business solves
10. **Tone of voice** — pick three styles; do/don't messaging examples land in the brand
    guidelines later

Mood-board gate that follows: exactly TWO boards, each prioritizing different strategy
parts but telling the SAME story; Pinterest first (looser prompts), then Behance; 5–6
saves per category; present as Direction 1/2 with written overviews; [HUMAN] signs off
before any design. Then: brand presentation (the WHY, for approval) precedes brand
guidelines (the HOW, for everyone else).

## 9. Seven must-haves checklist (Phase 5 — from 97-KCMv6HYzvLE)

Every `brand-guidelines.md` must contain:

1. **Brief brand overview** — story, mission, vision, purpose ("brand heart"), positioning
   summary, audience, personality; written from the discovery/strategy learnings; doubles
   as the client's internal north star.
2. **Logo + usage variations** — icon, horizontal + vertical lockups, variations,
   responsive elements, safe zones, colour options, how to use AND how not to use,
   primary/secondary/tertiary lockups.
3. **Type pairing** — 2–3 aligned fonts beyond the logotype (header / copy / display for
   pull quotes) with download links embedded in the doc.
4. **Colour options** — hex + CMYK + RGB + Pantone per colour (Pantone matters for print;
   no book → client confirms with their printer, append after).
5. **Associated imagery** — photography style, illustrative assets, iconography, all tied
   to brand personality. "Forgotten a lot but brings so much power, especially the
   photography part."
6. **Communication style** — voice, voice pillars, voice-in-action examples, tone of
   voice, messaging examples.
7. **Application templates** — scoped to deliverables and budget (e.g. 3 social carousel
   styles, a web-page look, a poster, a presentation deck). Clients "misuse the logo"
   when the designer never gave them the system to use it in.

Scope rules: no correct page count — depth follows deliverables executed. [HUMAN]
kickoff interview verbatim: "I usually put together a 30-page guidelines doc with X, Y,
Z — would you use it? Would you open it? Will you ever read it? What are the most
important things to you?" (4 of 5 clients never read the whole doc; of 400 logo files
they use 1–2.) Big doc → interactive clickable contents page; always consider a short
companion version: colour codes, logo variations, type choices.

## 10. Rule-book dos & don'ts (Phase 5 — from 94-DJg4Pl_61B4)

Write every section for the stranger who could wreck the brand (the video editor who's
never seen it). Concrete don'ts from real client docs:

**Logo don'ts:** no stroke; no different colors in the logotype; don't stretch; don't
place over images; do not scale, reposition, or modify in any way; respect the
corner-rounding rule; no color combinations that make the logo illegible.
Plus: minimum size (desktop AND mobile), clear-space box built from an element of the
wordmark itself ("nothing else can enter this box").

**Typography don'ts:** line heights too wide or too small; no bolding random words; no
all-capitals; tracking not too wide. Rules of thumb: 140% line height for body copy,
90–110% for headlines; larger text → lower line height; subhead = 50% of headline,
body = 50% of subhead.

**Color rules:** primary palette + secondary palette + approved pairings (stop
low-contrast combos) + explicit mismatches-to-never-use + gradient rules (allowed or
not; which ones if allowed).

**Assets/photography:** every illustration has a stated purpose (Ramono: "make your
finances more human"); photography rules (e.g. half-frame with layout guides, flash
style) keep shoots on-brand.

**Delivery option:** interactive guidelines website (his Framer template's sections:
strategy — values, "what makes us dangerous", why we exist, values we fight for → logo
usage with downloadable assets, clear space, co-branding, alternate logos → typography →
color palette → photography → brand assets → tone of voice → social media layout).

## 11. Layout calculation system (Phase 5 — from 94-DJg4Pl_61B4)

The arithmetic that replaces guessing (Whop before/after: uncalculated ads had button
text at 39.39 vs 32 vs 75.15px, wild tracking, random logo sizes):

**Center-aligned layouts (Whop method):**
- Row margin = longest artboard side ÷ 25 (846px → 30; 682px → 27)
- Left/right margins = longest side ÷ 10 (→ ~85; ~68) — keeps headlines off the edge
- Logo width = 2 × side margin (170; 136), logo sits at the top of the margin
- Logo → first text gap = one row margin
- Headline font size in multiples of 8 (40, 48)
- Headline → subhead gap = half a row margin (rounded up); subhead = headline ÷ 2
- Body copy = subhead ÷ 2 max, aligned to the bottom
- Button = text bounding box + side padding of half the row margin, touching the row
  margin; font size = subhead size at regular weight; corner radius = button height ÷ 4
- All assets sit within the left/right column width

**Left-aligned layouts (Ramono method):**
- Row AND column margins = longest side ÷ 25 (all 27; all 33)
- Headline size picked freely, larger (100/120/140)
- No subhead: body = headline ÷ 4; subhead-like line = headline ÷ 2
- Logo width = margin multiple, sat in the corner
- Show half-frame photography against the layout guides

## 12. Fast brand-kit generation + AI-image QA (Phase 4 Route A — from 96-M-A5GNDJpuc)

Concept-validation fast path: a strong image model (demo: Nano Banana Pro) builds a full
brand kit from zero assets in under an hour. Generation order (hardest test first —
text/logo rendering), Verdant matcha demo prompts verbatim:

1. Brand mark: `An elegant V dot vector logo in sage green on a cream background, sans-serif`
2. Extend to the full logo — keep it "minimalistic and elegant"
3. Packaging (short prompt is fine if the model prompt-follows); iterate ONE variable at
   a time: liquid recolor → multi-layer liquid (blue matcha + deep purple + white cream)
4. Product photo: drink on a concrete counter in a modern cafe
5. Lifestyle probes, one per known AI weakness: many cans in a cooler (logo consistency),
   name on a t-shirt by the sea incl. upside-down text (placement), can in target-avatar
   hands (anatomy), cafe-table scene (light/shadows), Pinterest-vibe media-kit shot (physics)
6. Storefront of the brand's own shop
7. Mascot: `Create a mascot for this brand` then `Generate lore for this mascot next to
   it. The brand is called Verdant. It sells canned matcha.`
8. Feed prior images back in: `Create a screenshot of an Instagram grid for the matcha
   brand called Verdant`
9. `Make the landing page for this drink` — check product clarity, cohesive layout, CTA
   at top
10. Extensions: recipe card (fact-check it yourself), merch set, pop-up stand (`We're
    selling this canned matcha Verdant at a pop-up event. Design a stand`), mascot meme
    (`Generate a meme with this mascot`)

**QA checklist per generation:** text unwarped; logo identical across shots (down to the
dot); textures matte/real, not shiny-artificial; shadows match light sources; correct
finger count and unbroken faces; liquid physics plausible; placement unforced.
Everything here is a CONCEPT — the raster licensing/uniqueness caveat (SKILL.md Phase 4)
applies; redraw the winner as SVG for final marks.

## 13. Claude Design guideline-training checklist (Phase 6 — from 98-_983IQmEBFg)

- [HUMAN] claude.ai/design, Claude Pro plan or higher (beta). Skip the onboarding
  questionnaire ("not very helpful").
- Design-system setup FIRST — "every asset Claude creates will be built from this
  foundation." Source hierarchy:
  1. **Site code — ideal**: GitHub repo link or uploaded export (Webflow: export from the
     main menu). "Exact specs: how round to make the corners, the kerning, your hex
     codes, your spacing, all of it."
  2. **Figma / brand-doc file — next best**, and worth adding ON TOP of code for
     natural-language usage rules beyond the website. In this pipeline: upload
     `brand-guidelines.md`.
  3. **Actual font files — required** for correct text rendering; plus logos, icons,
     illustrations, patterns.
  4. **"Any other notes"** — qualitative personality/feel, ONLY if not already covered by
     an uploaded brand doc.
- Company name + short description: paste the standing marketing blurb verbatim.
- Consistency rule: "don't give it examples that are just really different — that'll
  just confuse the design system." Exclude off-brand/outdated material.
- Generation ~5 min claimed; longer with many files.
- Review loop, component by component (colors → typefaces → spacing → …): approve, or
  "needs work" + specific description; Claude revises in the left chat while you keep
  reviewing; approve revisions. Editable later — don't chase perfection.
- Final component = a full sample marketing site: the style-fidelity test ("colors,
  fonts, layout decisions — it looks like it came from the same brand").
- Payoff: marketing/sales/anyone generates on-brand decks, landing pages, PDFs, campaign
  assets "with a couple of prompts" — the point is team-wide, not saving hours on one
  one-pager.
