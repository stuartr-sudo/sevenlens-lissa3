---
name: social-content
description: Produces client social media content — Instagram carousels (8 current formats, fast production in Canva or Claude Design), Pinterest pins, and brand-trained batch generation (the 30-posts-in-10-minutes system, context → content matrix → style-lock → scale → schedule). Use when the user says "social posts", "Instagram carousel", "Pinterest pins", "content calendar", "batch social content", or "this month's posts for the client".
---

# Social Content

Turn one brand-training session into a month of on-brand social assets: pick the format by
goal, write the content before touching any design tool (the 90/10 rule — 90% writing, 10%
design), then mass-produce via Claude Design style-locking or Canva Bulk Create. Carousel
performance is almost never a design problem; ugly carousels with strong content routinely
beat pretty ones.

## Prerequisites

- **Voice files** for the client — run `brand-voice-training` first; consume
  `clients/<client-slug>/references/` (vocabulary, tone, stories, humor, business-context,
  beliefs, analogies) when writing hooks, slides, and captions.
- **[HUMAN]** Canva Pro subscription (Canva route): unlocks Brand Kit, Background Remover,
  Magic Resize. Free Canva covers template search and Bulk Create.
- **[HUMAN]** Claude Pro subscription (Claude Design route): the Design feature — "Design"
  button on the Claude home page — is paid-plan only. Design runs on the top Opus model burn
  credits fast (one demo session hit 89%; ~5-hour lockout when exhausted), so batch intent
  into fewer, smarter prompts.
- **Brand hub file** (one-time, Phase 1): HTML brand-guidelines file attached to every
  Claude Design session.
- **[HUMAN]** Scheduling tool account with the client's platforms connected (source videos
  use Vista Social; alternatives: Hootsuite, HubSpot, Later).
- For product pins: a plain screenshot/image of the product. Optionally validate demand
  first (Everbee: real search keywords, competing shops, trends) before spending design
  effort on a product nobody searches for.

## Workflow

**Automation gates — apply before wiring any new content automation:** (1) never automate
what you can't do manually — you can't judge quality you can't produce; (2) run the process
by hand at least once first; start small — "even just saving one hour per day is going to be
a game-changer because that stacks up"; (3) judge by outputs, not plumbing — "do you feel
proud to put this out into the world?" Claude is Rocky from Project Hail Mary: a brilliant
analyst with no taste — human judgment stays at every filter point. Build the team as
**one skill per task** ("you don't want one agent to be good at many things"), each made
with the built-in skill creator for your situation rather than downloaded generically.

### Phase 1 — Brand/context training (once per client)
1. Load the client's voice files from `clients/<client-slug>/references/`.
2. Send the strategist context prompt (full template in `references.md`): who the client is,
   what they talk about, who they're trying to reach, what they like, what they hate, and
   real examples of ideas they actually post. Never open with a design request.
3. Have Claude play back its understanding (~8 bullets: audience, tone, exclusions).
   **[HUMAN]** confirms the playback is right before anything is generated — AI doesn't have
   taste; the client/operator provides it.
4. One-time asset: generate a **brand hub HTML file** (colors, fonts, design style) and save
   it to the client folder; attach it to every future Claude Design session.
   Definition of Done: playback approved + brand hub file saved.

### Phase 2 — Choose format by goal
5. Match the asset to one of the 8 current carousel formats (the 2022 style — solid
   background + self-cutout + big text hook — is dead):
   - Repurpose a winning Reel / headline-style news → **hook slide carousel** (exactly 2
     slides: slide 1 pure hook, slide 2 payoff — the YouTube thumbnail+title model).
   - Podcast/YouTube/interview clips → **freeze frame** (comic-book stacked frames + closed
     captions per slide).
   - Personal brand, story, or tips → **photo dump + text overlay** (photos drive the swipe,
     text tells the story — study Her First 100K).
   - Design-forward visual showcase → **collage carousel** (one long canvas, Phase 5).
   - Competing audience segments / shares → **same meme, different meaning** (one meme
     repeated, label swapped per slide).
   - Easy filler under an umbrella theme → **curated collection** (quotes/visuals, one per
     slide, no sequence).
   - Comments and engagement → **interactive** (pick-a-winner races, this-or-that,
     back-and-forth loop audio).
   - Photographers/videographers/artists → **flip book** (followers drag the pagination dots
     to animate stop-motion).
6. Pinterest pins for digital products → skip to the Claude Design route (Phase 4), three
   variations per product. <!-- GAP: sources give no Pinterest pin dimensions, SEO
   (titles/descriptions/keywords), or board strategy — only the design workflow. -->

### Phase 3 — Write first, design second
7. For a **monthly batch**, build the content matrix before any design tool: 5 carousel
   concepts × 6 slides = 30 assets, each with a hook, a flow, and a lesson. Ask for the five
   concepts FIRST — not the full build — so direction can be steered early (prompt in
   `references.md`). Seed concepts with **market intelligence**, not guesses: run a research
   skill over the past ~30 days of X/Twitter, Reddit, forums, Google Trends, TikTok, and
   YouTube for the topic — sentiment, trending subtopics, high-demand/low-supply gaps,
   competitor view velocity, audience pain points as ready-made talking points, and "what is
   everyone saying that I can say the opposite?" (contrarian positioning). A concept is done
   when it's validated as high-demand AND differentiated — the seed insight stays human.
8. **[HUMAN]** runs the taste filter on the five concepts: Does this sound like the client?
   Specific enough? Would the target audience actually stop? Real idea behind it or just a
   nice-sounding title? Reject/revise failures before expanding.
9. Expand approved concepts into the full matrix: 6 slides each, a rough visual idea per
   slide, and caption angles.
10. For a **single carousel**, write three things in a doc before opening any tool: the
    hook, the slide structure (e.g. hook / setup / points 1–5 / CTA = 8 slides), and the key
    points per slide. Gate on the hook: "Would I stop scrolling for this?" If no, rewrite
    the hook before touching design. Maintain a **hook library** (doc, notes app, or a Canva
    page) of strong hooks seen elsewhere plus first slides of the client's top performers.

### Phase 4 — Production route A: Claude Design (batch generation, Pinterest pins)
11. Convert the chosen concept into a **design brief** in chat first — better instructions
    produce better design output.
12. Open Claude Design, attach two files via the plus icon: the brand hub HTML + any product
    image. Select the top Opus model. For Pinterest use the three-variations prompt; for
    carousels paste the design brief (both verbatim in `references.md`).
13. Generate ONE test carousel only. Grade against the five acceptance checks: (1) each
    slide understandable in <2 seconds; (2) feels specific to the brand; (3) the visual
    actually explains the idea; (4) you'd genuinely post it; (5) the style can scale. If any
    fail, iterate — markup (circle an element, type the change) and tweaks (instant
    brand-color variations) — fix the style while the mistake is 1 carousel, not 30.
14. **[HUMAN]** approves the test carousel, then set it as the standard and batch-generate
    the remaining carousels in that same direction. This step is what makes it a ~10-minute
    workflow.
15. Export correctly: saving directly yields an HTML file, not an image. Ask Claude to save
    each design as a PNG — first offer is a zip download; ask for a per-design download
    button for one-click exports. Expect minor font differences from the preview.

### Phase 5 — Production route B: Canva (template systems, mass covers)
16. Set up once: Brand Kit (fonts, colors, logos) + a saved 4-template system (cover slide,
    content slide, case-study slide, CTA slide). Every new carousel duplicates and swaps
    content — never redesign. For blank-page starts, Canva AI (hooks, outlines, angles) or
    the Carousel Studio app (enter the title as prompt, generates full structure) give a
    rough draft to improve, never publish-as-is output.
17. Search templates, don't browse: "Instagram carousel minimal/text/tips/checklist" or
    "<topic> carousel". Pick the template matching your planned structure — not the
    prettiest — that's 80% of the way there; if every slide needs redesigning, wrong
    template. Follow the template's image logic: match your photo's empty space to the
    original's; drag to replace, double-click to reposition.
18. Polish moves: Background Remover for a face cutout (people connect with people, not
    graphics); Frames for screenshot proof (one screenshot beats 20 paragraphs); select all →
    Position → spacing tools for even alignment (spacing is the amateur/professional divide).
19. **Duplicate winners**: when a carousel performs, File → Make a copy, keep the hook
    format/slide flow/layout, change only the topic ("five mistakes… growing on Instagram" →
    "…landing brand deals").
20. **Bulk Create** for mass covers: Apps sidebar → search "bulk create" → enter data
    manually (or CSV) → column "hook" → paste the hook list → right-click the text box →
    Connect data → choose "hook" → Continue → Generate. 5–20 covers in one run; works for
    hook, quote, checklist, tip, and meme slides (hook list examples in `references.md`).
21. Magic Resize converts one finished carousel into Stories, Pinterest, LinkedIn, and
    Facebook formats — one asset, many placements.

### Phase 6 — Sizing, music, publish
22. Size vertical: custom size **1080 × 1440** (3:4) — takes more screen, gets pushed
    further. Collage carousels: one canvas at height 1440, width = 1080 × slide count (7
    slides = 7560 × 1440), design across slide boundaries, export, split with the Pine Tools
    image splitter (pinetools.com) into 1080×1440 panels.
23. **[HUMAN]** at the Instagram posting screen: add music to every carousel (option below
    the caption) — audio that fits the vibe makes it eligible for the recommended
    Reels/Explore feed, not just home feed.
24. Write all captions in the client's voice (use the matrix's caption angles + voice
    files), then schedule the batch in the scheduling tool's calendar view. **[HUMAN]**
    confirms platform connections and approves the calendar. Everything then publishes
    automatically.

### Phase 7 — Per-client monthly batch (the repeatable session)
25. Run one batching session per client per month, separating cognitive modes into distinct
    passes: (1) write five carousel ideas (or the 5×6 matrix), (2) write every hook, (3)
    outline slide content, (4) open the design tool, (5) duplicate the best-performing
    template / locked style, (6) plug in all text, (7) adjust images, (8) export, (9) write
    all captions, (10) schedule. Target: a week-to-month of content in under an hour instead
    of 2–5 hours per post. <!-- GAP: sources don't specify per-client posting cadence
    (posts/week) or a client sign-off step for agency work — set per contract. -->

### Phase 8 — Close the loop: sales calls → next batch (content that signs clients)
26. Content exists to drive DMs and booked calls, not views. **[HUMAN]** record every sales
    call (source video uses Fathom), then paste transcripts into a **sales-call analyzer**
    skill → ICP, dreams/desires/pains, challenges, blockers, and exactly why they bought.
    Feed that language into the next batch's concepts — "the moment someone gives you money,
    you need to understand exactly why they paid you so your content can reflect that";
    otherwise you drift into tutorial/how-to content that doesn't convert. Real-conversation
    sourcing is also the originality moat: "the only way to have the same content is to live
    the same experiences and have the same conversations."
27. Long-form video arm (YouTube; same system adapts to Instagram/LinkedIn): packaging order
    is idea → thumbnail → title — packaging is 70–80% of success. A script skill drafts the
    structure (desired-outcome/cost-of-inaction/urgency/open-loop intro, chapters, mid-CTA at
    3–4 minutes, close), but **[HUMAN]** handwrites the intro line by line and freestyles the
    body from bullet talking points — never read the draft verbatim. Thumbnails: remix proven
    outliers with Nano Banana (Gemini) when budget-free, or human designer + pose library to
    actually stand out; human editors for creative formats, AI cuts (Descript) only for plain
    talking-head. Title: five variations, pick by taste, A/B test a top-three tie. Full
    workflow + verbatim prompts: sources/action-plans/100-o_Vkl9oXxxY.md.

## Verification
- Playback confirmed before generation; every concept passed the four-question taste filter.
- Hook gate passed on every post: "Would I stop scrolling for this?"
- Test-first rule respected: no batch generated before one carousel passed all five
  acceptance checks and was set as the standard.
- Format is current (one of the 8), not 2022-style solid-background + cutout + text.
- Every carousel: 1080×1440 vertical, music attached at posting, even spacing checked.
- Claude Design exports are PNG (not HTML); Pinterest runs produced 3 on-brand variations.
- Time/effort ratio flipped: majority of session spent writing, minority designing.
- Posted beats perfect: the batch shipped on schedule — "carousels don't have to be
  perfect, but they have to be posted."
- Every automation passed the three gates (can do manually / done once by hand / proud of
  the output); where sales calls exist, the batch's concepts trace to analyzed transcripts.

## Sources
- How to Create Instagram Carousels FAST with Canva
  (https://www.youtube.com/watch?v=xoZgpiNngec) → Phase 5 Canva Pro tools, 90/10 rule, hook
  gate, Magic Resize.
- 8 GENIUS Instagram Carousel Ideas to Get More Followers & Engagement!
  (https://www.youtube.com/watch?v=t7UDk-ItjrQ) → Phase 2 eight formats, music hack, collage
  math, Pine Tools.
- Design Pinterest Pins Fast with Claude AI (to sell more Notion templates)
  (https://www.youtube.com/watch?v=0WTz0by6uI0) → Phase 4 Claude Design, brand hub, PNG
  export, credit budgeting, Everbee.
- I Created 30 Social Media Posts in 10 Minutes Using Claude Design
  (https://www.youtube.com/watch?v=diw7gspqWAk) → Phases 1, 3, 4: context training, content
  matrix, taste filter, acceptance checks, style-lock, scheduling.
- How to Create Instagram Carousels FAST in Canva (Step-by-Step)
  (https://www.youtube.com/watch?v=ks4prRKm_5k) → Phases 3, 5, 6, 7: write-first, template
  search, Bulk Create, hook library, 1080×1440, 10-step batch.
- How I Built a Full AI Content Creation Team with Claude Skills To Sign Clients
  (https://www.youtube.com/watch?v=o_Vkl9oXxxY) → automation gates + one-skill-per-task
  (Workflow intro), market-intelligence concept seeding (Phase 3), Phase 8 sales-call loop
  and long-form arm, Verification gates check.
- Full verbatim detail: sources/action-plans/76-xoZgpiNngec.md, 78-t7UDk-ItjrQ.md,
  80-0WTz0by6uI0.md, 81-diw7gspqWAk.md, 82-ks4prRKm_5k.md, 100-o_Vkl9oXxxY.md
