---
name: brand-foundation
description: Creates a brand from scratch — positioning and strategy, a naming sprint with screening gates, tagline and messaging pillars, a logo flow (fal.ai concepts, SVG final marks), a complete brand-guidelines.md (7 must-haves, rule-book dos/don'ts, layout math), then trains Claude Design on the finished guidelines. Use when the user says "new brand", "name the business", "we need a logo", "brand guidelines", "brand kit", "positioning", or "tagline".
---

# Brand Foundation — Name, Positioning, Tagline, Logo, Guidelines

Build a brand from zero for a business that doesn't exist yet. Output: a gate-validated name,
positioning statement, tagline + messaging pillars, an SVG logo set, a complete
`brand-guidelines.md` that gates ALL downstream design/content work, and a Claude Design system
trained on those guidelines so every generated asset obeys them.

## Prerequisites

- Nothing upstream — this is the pipeline's true start for brand-new businesses. (Existing
  brand instead? Skip to `website-design` Phase 1 / `brand-voice-training`.)
- For logo/brand-kit concept exploration only: **[HUMAN]** fal.ai account with billing; key in
  `.env` — setup exactly as in `video-production` Phase 2.
- For demand validation: **[HUMAN]** SEMrush access (see `market-keyword-research` Prerequisites).
- For Phase 6 guideline training: **[HUMAN]** Claude Pro plan or higher (Claude Design is beta).

## Workflow

### Phase 1 — Positioning and strategy first (never name first)

1. Define the foundation using the `ad-creative` four-trigger sequence — it applies to brands,
   not just ads: **avatar** (ONE specific person, not "everyone") → their **problems** (listed
   exhaustively) → the **unique mechanism** (the specific HOW, not "we solve it") → the **offer**.
2. Deepen into a brand strategy set (video 95; full document contents in references.md §8):
   **mission & vision** (draft and propose if none exist — expect the human to tweak them),
   the **unspoken truth** (the real motive behind the category — e.g. hair care isn't
   aesthetics, it's preserving youth — saying it aloud strengthens every message),
   **max THREE brand values** (more = harder to tie decisions to), **brand story** (why it was
   founded), **audience personas** incl. three named specific people to write messaging at,
   **competitor audit** (strengths, weaknesses, your edge), and a **tone-of-voice trio**
   (three styles, e.g. bold / energetic / unapologetic). The more detailed the strategy, the
   easier the visual identity — every later design decision must tie back to it.
3. Validate demand before committing: run `market-keyword-research` Phases 1–3 on the niche's
   root keywords — real volume and real CPCs, never Claude-guessed. If no keyword shows money
   behind it, reposition before naming anything.
4. Condense into a one-sentence positioning statement:
   `For [avatar] who [problem], [brand] is the [category] that [benefit via unique mechanism], unlike [main alternative].`
   <!-- GAP: positioning-statement template is standard practice, not video-derived — refine if a future playlist video covers positioning. -->
5. Decision point: if the statement reads generic (any competitor could sign it), the mechanism
   is too weak — a name cannot fix weak positioning. Loop step 1 before proceeding.

**Done when:** **[HUMAN]** approves the positioning statement and the strategy set.

### Phase 2 — Naming sprint (parallel fan-out + screening gates)

Reuse the library's consensus pattern (`sub-agent-orchestration` Phase 3, from video 01):
breadth from agents, judgment from the human.

1. Fan out (full prompt in references.md §1): spawn 8 parallel sub-agents, each proposing ~15
   name candidates under one assigned constraint — descriptive, invented/coined,
   founder/personal, metaphor, compound, foreign/classical roots, altered spellings, evocative
   adjacent words. Tell them not to self-censor for availability — screening comes later.
2. Aggregate 100+ candidates, dedupe, group by style, and present grouped. Expect mostly junk
   with a handful of gold — that ratio is the method working.
3. **[HUMAN]** shortlists 5–10. Filtering is the bottleneck skill — never let an agent
   self-select the winner.
4. Run the shortlist through the screening gates, cheapest first (checklists in references.md §2):
   - **Gate 1 — pronunciation/spelling test.** Radio test: hear it once, spell it correctly.
     Say it aloud in a sentence ("I work at ___"). Kill ambiguous spellings.
   - **Gate 2 — meaning check in target-market languages.** No negative, absurd, or profane
     meaning in any language of the markets the brand will sell into.
   - **Gate 3 — [HUMAN] domain availability.** Check the .com (or an acceptable alternative the
     positioning can live with) at a registrar; the human confirms and purchases.
   - **Gate 4 — trademark knock-out search.** The basic search is automatable: exact and
     phonetic matches in the relevant classes across USPTO, EUIPO, and the WIPO Global Brand
     Database, plus plain Google, app stores, and company registries. A clean knock-out is NOT
     clearance — **[HUMAN]** formal clearance via a trademark lawyer before major spend.
     <!-- GAP: trademark databases/classes are general knowledge, not source-derived — verify current search URLs at execution time. -->
   - **Gate 5 — social handle availability** on every channel the brand will actually use;
     **[HUMAN]** registers the handles for survivors.
5. **[HUMAN]** picks the winner from the gate survivors. If nothing survives, re-run the fan-out
   with new constraints — cheaper than compromising on a blocked name.

**Done when:** one name has passed all five gates and is human-picked.

### Phase 3 — Tagline + messaging pillars

1. Derive from the positioning statement — never brainstorm taglines in a vacuum. Generate
   20–30 candidates across the five modes in references.md §3 (benefit, imperative, contrast,
   avatar callout, mechanism). **[HUMAN]** picks one plus 2 backups for later ad testing.
2. Write 3–5 **messaging pillars**: each is a claim + its proof, and each maps to one of the
   avatar problems from Phase 1. Lead the messaging with the unspoken truth from Phase 1 —
   it's the line that makes the audience feel seen (video 95).
3. Feed forward: write the positioning, pillars, and founding beliefs into seed versions of
   `business-context.md` and `beliefs.md` so `brand-voice-training` Phase 1 starts warm instead
   of empty (it will overwrite/extend them from real writing samples later).

### Phase 4 — Identity direction + logo flow

1. **Mood-board gate before any design** (video 95): build exactly TWO mood boards — each
   prioritizes different parts of the strategy but tells the SAME story (more boards = harder
   to keep one story). Source Pinterest first (looser search prompts), then Behance; save 5–6
   references per category (type, color, packaging/layout); sweat exact color values ("too
   pale" vs "electric" is a real decision). Present as Direction 1 / Direction 2 with a written
   overview each. **[HUMAN]** signs off one direction before design starts.
2. **Wordmark vs logo mark decision point** (video 95): for shelf products and
   recognition-first brands, make the wordmark the focal point — memorable wordmarks beat
   separate logos, and a separate mark + unique wordmark is "too many things to remember."
   Bake story into the letterforms where it exists (customized letters, negative-space icons).
3. **Logo brief** (template in references.md §4): mark, wordmark, or combination; usage
   contexts (16px favicon, circle-cropped social avatar, site header, print, merch);
   constraints (single color, legible at 16px, light + dark backgrounds); 3–5 personality
   words; liked/disliked references.
4. **Route A — concept exploration via image models (fal.ai).** Generate 3 distinct visual
   directions with a cost checkpoint before firing paid generations. Fast path (video 96): a
   strong image model (e.g. Nano Banana Pro) can produce a full concept brand kit from zero
   assets in under an hour — logo, packaging iterations, product/lifestyle photography, mascot
   + lore, Instagram-grid mock, landing-page mock (prompt sequence + AI-image QA checklist in
   references.md §12). Treat every raster output as a *concept* to react to, never the final file.
5. **Route B — code-generated SVG (prefer this for final marks).** Claude writes the SVG
   directly: geometric marks from primitive shapes; wordmarks from an auditioned typeface
   (type the brand name at display sizes first, per `website-design` Phase 2C — and reject
   Inter) converted to outlines. Prompts and a preview-page harness in references.md §5.
   **Optical-weight match** (video 95): compare lockup variants side by side at their real
   sizes and thin the heavier one's outline slightly (Illustrator: Offset Path ≈ −0.3; SVG:
   reduce stroke/path weight) until they read identically.
6. **Route C — [HUMAN] professional designer** for refinement if budget allows: hand over the
   brief, the chosen concept, and the SVG drafts — far cheaper than starting a designer cold.
7. **Honest caveat:** raster AI-generated logos carry licensing and uniqueness caveats — model
   terms vary, similar outputs can be generated for anyone else, and purely AI-generated images
   may not be copyrightable. **[HUMAN]** judgment before shipping an AI raster as the actual
   mark; the safe default is redrawing the chosen concept as original SVG (Route B).
8. **Deliverables:** `logo-primary.svg` (full color), `logo-mono.svg` (single color via
   `currentColor`), favicon set (`favicon.svg` simplified mark + 32px/16px PNG + `.ico`), and
   usage notes (clear space, minimum size, don'ts).

**Done when:** **[HUMAN]** approves the mark after seeing it at 16px and 400px on light and dark.

### Phase 5 — Brand guidelines (the artifact that gates everything downstream)

Every client gets `brand-guidelines.md` BEFORE any design/content work — this file is binding
on `website-design` and every content skill.

1. **[HUMAN] scope interview first** (video 97): list the planned contents and ask "Would you
   use it? Would you open it? What are the most important things to you?" — 4 of 5 clients
   never read the whole document, and of 400 delivered logo files they use one or two. Depth
   follows the deliverables actually executed; there is no correct page count.
2. **Two artifacts, in order** (video 95): first a **brand presentation** — the WHY behind
   every design decision, for **[HUMAN]**/client approval; then the **brand guidelines** — the
   HOW-to rule book for everyone else who will ever touch the brand.
3. Write `brand-guidelines.md` in the project root (template in references.md §7) covering the
   **seven must-haves** (video 97; full checklist §9): brand overview (story, mission, vision,
   personality — from Phase 1), logo + usage variations (lockups, safe zones, responsive
   versions), type pairing (header/copy/display with font download links), colour options
   (hex + CMYK + RGB + Pantone for print — **[HUMAN]** confirms Pantone with the printer if no
   book), associated imagery (photography style, illustration, iconography — the
   most-forgotten, highest-power section), communication style (voice pillars + examples), and
   application templates ("the logo is only as good as the system it's built in").
4. Write it as a **rule book** (video 94): every section carries dos AND explicit don'ts —
   logo don'ts, typography don'ts, approved color pairings AND banned mismatches (full lists
   in references.md §10) — so a stranger to the brand can't wreck it.
5. Include the **layout calculation system** (video 94; constants in references.md §11) so
   asset producers derive margins, logo width, type scale, and buttons from any artboard by
   arithmetic instead of guessing — the difference between random ads and consistent ones.
6. Choose colors/fonts by answering the `website-design` Phase 2C questions deliberately
   (light/dark, accent strategy, typeface audition) — this file *seeds* that skill's design
   system; it doesn't replace it.
7. **Delivery** (videos 94/97): give long documents an interactive clickable contents page;
   ship a short companion version (colour codes, logo variations, type choices) alongside the
   full doc; optionally publish as an interactive guidelines website with downloadable logo
   assets. Never dump 400 logo files — deliver a curated set with usage rules.
8. Handoffs: `website-design` consumes it as the binding brand reference (its Phases 1–2);
   `brand-voice-training` consumes the business-context/beliefs seeds; `ad-creative` and
   `social-content` consume the avatar, pillars, and tagline. Force-feed the real hex codes and
   SVG files in every downstream prompt — assume substitution otherwise.

**Done when:** **[HUMAN]** approved the presentation, and `brand-guidelines.md` covers all
seven must-haves with dos/don'ts and layout rules — zero placeholders.

### Phase 6 — Train Claude on the finished guidelines (video 98)

Guidelines buried in a folder get ignored; train them into Claude Design so every generated
asset inherits them. Full checklist in references.md §13.

1. **[HUMAN]** claude.ai/design on a Pro+ account. Skip the onboarding questionnaire; go
   straight to design-system setup — the one step that matters.
2. Upload sources best-first: **site code is ideal** (GitHub link or export — exact corner
   radii, kerning, hex codes, spacing) → **Figma/brand-doc file** (natural-language usage
   rules beyond the site; for this pipeline, `brand-guidelines.md`) → **actual font files**
   (required to render text correctly) + logos/icons → "any other notes" for personality only
   if no brand doc was uploaded. Keep uploads consistent — off-brand examples confuse the system.
3. Generate (~5 min; longer with many files), then review component by component (colors →
   typefaces → spacing → …): approve, or "needs work" + a specific description; the final
   component is a sample marketing website — the style-fidelity test against the guidelines.
   Don't over-polish; the design system stays editable.
4. Payoff: anyone on the team produces on-brand decks, landing pages, and PDFs with a couple
   of prompts; `website-design` Phase 2A consumes this same trained system.

**Done when:** design system approved component-by-component and the sample site passes a
**[HUMAN]** style check against `brand-guidelines.md`.

## Verification

- [ ] Name passed all five gates: radio test, target-language check, **[HUMAN]**-confirmed
      domain, clean trademark knock-out (formal clearance **[HUMAN]**-lawyered if stakes
      justify), handles registered.
- [ ] Winner was human-picked from a deduped shortlist — never agent-selected.
- [ ] Positioning statement is specific enough that no competitor could sign it; strategy set
      includes unspoken truth, ≤3 values, named personas, tone trio.
- [ ] Tagline traceable to the positioning; every pillar maps to an avatar problem.
- [ ] Mood-board direction was **[HUMAN]**-approved before design began.
- [ ] Logo renders legibly at 16px favicon AND at 400px+; mono variant works on light and
      dark; lockup variants optically weight-matched; SVGs open clean in a browser.
- [ ] `brand-guidelines.md` contains all seven must-haves; every section has dos AND don'ts;
      colour specs complete (hex + CMYK/RGB/Pantone where print applies); layout constants
      included; application templates delivered; short companion version shipped.
- [ ] **[HUMAN]** scope interview happened — the doc contains what the client said they'd use.
- [ ] Claude Design system trained and reviewed; sample site passed the guidelines style check.
- [ ] Voice-seed files written and flagged for `brand-voice-training` to extend.

## Sources

- Brand Guideline Fundamentals in 11 minutes (https://www.youtube.com/watch?v=DJg4Pl_61B4)
  → Phase 5 rule-book format, dos/don'ts lists, layout calculation system, guidelines-website
  delivery; references §10–11.
- How To ACTUALLY Design a Brand Identity (Full Guide 2026)
  (https://www.youtube.com/watch?v=y_2P5o_msuo) → cornerstone: Phase 1 strategy set (unspoken
  truth, 3 values, personas, tone trio), Phase 4 mood-board gate + wordmark decision +
  optical-weight match, Phase 5 presentation-vs-guidelines split; references §8.
- Create a Complete Brand Kit in Minutes (No Design Skills)
  (https://www.youtube.com/watch?v=M-A5GNDJpuc) → Phase 4 Route A brand-kit fast path +
  AI-image QA; references §12.
- The 'Must Haves' For Brand Guidelines (https://www.youtube.com/watch?v=KCMv6HYzvLE)
  → Phase 5 seven must-haves, scope interview, short companion version; references §9.
- I Trained Claude on Our Brand Guidelines in 10 Minutes. Here's What Happened.
  (https://www.youtube.com/watch?v=_983IQmEBFg) → Phase 6 entire; references §13.
- I Built a $1M/y SaaS with Claude Code, Here's How (https://www.youtube.com/watch?v=K65vd9EYbDU)
  → Phase 2 fan-out/dedupe/human-filter pattern.
- Naming sprint gates (Phase 2), tagline modes (Phase 3), and SVG logo flow (Phase 4 Routes
  B/C) authored at the user's request (2026-07-04), not video-derived.
- Cross-referenced library skills: `sub-agent-orchestration`, `market-keyword-research`,
  `ad-creative`, `video-production`, `website-design`, `brand-voice-training`.
- Full verbatim detail: sources/action-plans/94-DJg4Pl_61B4.md, 95-y_2P5o_msuo.md,
  96-M-A5GNDJpuc.md, 97-KCMv6HYzvLE.md, 98-_983IQmEBFg.md, 01-K65vd9EYbDU.md (fan-out only).
