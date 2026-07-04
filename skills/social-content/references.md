# Social Content — Verbatim Prompts & Templates

Collected verbatim from the five source action plans. Adapt bracketed fields per client;
keep the structure.

## 1. Strategist / brand context prompt (Phase 1)

Verbatim opening from the 30-posts system (adapt the identity block to the client, pulling
from `clients/<client-slug>/references/business-context.md` and the other voice files):

```
You are my social media strategist and carousel production lead. I'm Chris
Cunningham, founding member of ClickUp. I run all things social media and content
marketing at ClickUp. I'm all about media growth, B2B brand building, content-led
marketing, etc.
```

Extend the prompt to cover all six context areas, then request playback:
- who you are
- what you talk about
- who you're trying to reach
- what you like
- what you hate (e.g. no random quotes or graphics, no fluffy AI posts)
- a few examples of ideas you actually post

Then: ask Claude to play back its understanding (~eight bullets covering audience, tone,
exclusions). Only proceed once the playback is confirmed correct.

## 2. Content matrix prompt (Phase 3)

Verbatim core:

```
Now, build the content matrix for the 30 social media assets. Create five carousel
concepts with six slides per carousel.
```

Rules that ride along with it:
- Tell Claude explicitly to take things slowly — the five concepts FIRST, not the full
  build, so you can steer direction before anything is expanded.
- After approval, expand into: five content directions, six slides each, a rough visual
  idea for every slide, and caption angles.
- Matrix structure: 5 concepts × 6 slides = 30 assets; each concept has a hook, a flow,
  and a lesson.

## 3. Concept taste filter (four questions)

- Does this sound like something I would make?
- Is it specific enough?
- Would a marketer or founder [the client's target audience] actually stop and care?
- Is there an interesting idea behind each one, or just a nice-sounding title?

"AI doesn't have taste. That's something that we have to provide."

## 4. Design acceptance checklist (five checks, test carousel)

1. Can I understand each slide in under 2 seconds?
2. Does it feel specific to me and my brand?
3. Does the visual actually explain the idea?
4. Would I actually post this?
5. Can this style scale and grow my brand?

If it fails any, don't post — keep tweaking. "Fix the style here and now while the mistake
is still small" (1 carousel, not 30). Then set the approved carousel as the standard and
ask Claude Design to create the rest using that same direction.

## 5. Pinterest three-variations prompt (Claude Design)

Attach two files via the plus icon first: (1) the brand hub HTML file, (2) a plain image
of the product. Verbatim:

```
Can you create three variations of this Notion template for Pinterest using this
format? Follow my brand guidelines. Make sure the space is well used. Use bigger
fonts and use the image provided in some variations and make sure the spacing is
well balanced.
```

Swap "this Notion template" for the client's product. Use the top Opus model for best
results (heaviest credit consumer — budget prompts).

### Markup edit prompts (circle the element, then type)
- "Make this point font bigger."
- "Change the style."

### PNG export workaround prompts
Saving directly produces an HTML file, not an image. Ask:
- "How could I save each pin as a PNG file so I could upload it to Pinterest?" → yields a
  zip-file download button.
- Then ask it to "create a button for me" → per-pin one-click PNG download button.

Exported fonts may differ slightly from the on-screen preview; not significantly.

## 6. Canva Carousel Studio prompt

Open the Carousel Studio app inside Canva, enter the carousel title as the prompt, click
generate (builds cover + content slides + CTA in seconds; edit before publishing).
Verbatim example:

```
Why most creators stay stuck under 10,000 followers
```

Canva AI equivalents: ask for hook ideas, carousel outlines, content angles, and headline
variations on the topic. Treat all output as a rough draft to improve, never publish
as-is. "A blank page is intimidating. A rough draft is easy to improve."

## 7. Canva template search queries (verbatim)

- "Instagram carousel minimal"
- "Instagram carousel text"
- "Instagram carousel tips"
- "Instagram carousel checklist"
- Topic form: "productivity carousel", "marketing carousel", "fitness carousel",
  "travel carousel", "business tips carousel"

80% rule: if you'd have to redesign every slide to make it work, it's the wrong template —
pick one that's 80% of the way there. "Do not fight the template. Follow the template."

## 8. Bulk Create hook lists (verbatim examples)

Flow: Apps sidebar → search "bulk create" → enter data manually (or upload CSV) → column
named "hook" → paste list → Done → right-click the design's text box → Connect data →
choose "hook" → Continue → review → Generate (5–20 covers in one run).

Example hook column:

```
Five mistakes keeping you from growing on Instagram
Five habits that are slowing you down
Five things I wish I knew before posting every day
Five reasons carousels are not getting saved
Five ways to make content creation easier
```

Duplicate-winner topic swaps (keep hook format, slide flow, layout; change topic only):
- "Five mistakes keeping you from growing on Instagram"
- "Five mistakes keeping you from landing brand deals"
- "Five mistakes keeping you from getting reel views"
- "Five mistakes keeping you from making your content look beginner"

Bulk Create suits repeated layouts: hook slides, quote slides, checklist slides, tip
slides, meme slides. It doesn't replace strategy, ideas, or value.

## 9. Sizing and collage math

- Standard vertical slide: **1080 × 1440 px** (3:4). Canva: Create a design → Custom size
  → 1080 w × 1440 h.
- Collage carousel: one canvas, height 1440, width = 1080 × slide count. 7 slides →
  7560 × 1440. Design across slide boundaries, export, then split with Pine Tools image
  splitter (pinetools.com — set number of pieces, auto-cuts) or crop manually.

## 10. Hook gate + hook library

- Gate every post before design: **"Would I stop scrolling for this?"**
- Hook library storage: Google Doc, notes app, Asana task, or a page inside Canva. Save
  every strong hook encountered + the first slide of any post of the client's that
  performs well.

## 11. Example slide structure (write-first doc)

Topic: "Five mistakes keeping you from growing on Instagram" (8 slides):
- Slide 1: hook
- Slide 2: quick setup
- Slides 3–7: mistakes one through five
- Slide 8: CTA

Write only what every slide is supposed to say — no full novel.
