---
name: brand-voice-training
description: Replicate the client's (or Stuart's) exact writing voice — builds the seven voice files (vocabulary, tone, stories, humor, business-context, beliefs, analogies) by mining Gmail, meeting transcripts, LinkedIn posts, and the website, then wires them into content skills. Use when the user says "train the voice", "clone my tone", "write like me/the client", "voice files", or "this sounds like AI slop".
---

# Brand Voice Training

Make Claude write in a specific person's voice instead of "the sum of the average" of a
million training voices. Output: a populated seven-file voice profile in the client project's
`references/` folder that every content-producing skill consumes.

## Prerequisites

- Client project folder exists (run `client-onboarding` first); voice files live in
  `clients/<client-slug>/references/`.
- **[HUMAN]** Gmail and Fireflies connectors enabled in Claude.ai: Settings → Capabilities →
  Connectors → Customize → add **Gmail** and **Fireflies**, set **always allow** on both.
  (Fireflies is the Zoom/Google Meet bot that records and transcribes meetings.)
- **[HUMAN]** Writing samples collected: representative LinkedIn/Instagram posts pasted in
  full; the business website URL; optionally Notion notes and borrowed passages.

## Workflow

### Phase 1 — Create the seven voice files

1. Create these files in `references/` (full annotated template in `references.md`):

   ```
   vocabulary.md        # words/phrases they use + words they'd NEVER use + sign-offs
   tone.md              # how they address people
   stories.md           # real-life stories with real stats, for reference in content
   humor.md             # how they joke
   business-context.md  # who they are, what the business does/sells (keep private)
   beliefs.md           # what they stand for — takes and opinions
   analogies.md         # comparisons and metaphors they habitually reach for
   ```

   Together these let Claude "understand you better than most people would probably know you."
   Alternative naming from the SEO videos (humor/voice/tone/opinions/stats/stories): fold
   `opinions` into beliefs and `stats` into stories — this library standardizes on the seven.

### Phase 2 — Gather source material

2. **[HUMAN]** Paste representative LinkedIn (or Instagram) posts in full.
3. **[HUMAN]** Optionally add *borrowed passages*: writing the person didn't author but that
   captures a trait (e.g. a dad-jokes article for their humor), labeled by target section.
4. Confirm the website URL to scrape for `business-context.md`.
5. More input = better files. Emails, sales-call transcripts, "anywhere you've written anything."

### Phase 3 — Run the master population prompt

6. Send the master prompt (full verbatim in `references.md`). It instructs Claude to:
   - Read the **last 100 Gmail emails** (vocabulary, tone, sign-offs).
   - Read the **last 25 Fireflies transcripts** from Google Meet/Zoom meetings.
   - Use the pasted LinkedIn post(s) and borrowed passages.
   - Scrape the business website for `business-context.md`.
   - **Privacy filter**: "filter any examples that we clearly shouldn't be using — anything
     with personal information, anything like empty emails, all that kind of stuff."
7. Wait for completion, then confirm all seven files are populated.
   - If a connector is unavailable in the current environment, fall back to pasted email/
     transcript exports and note which sources were skipped.

### Phase 4 — Audit the files

8. **[HUMAN]** Review each file with the person against how they actually talk:
   - `vocabulary.md` — real phrases ("hey guys", "sweet", "no worries", sign-off) plus an
     **anti-list** of never-words ("henceforth", "furthermore", "moreover").
   - `tone.md` — one honest line, e.g. "warm, direct, conversational — talking like I'm
     sitting across from you, not lecturing."
   - `stories.md` — real events with **real numbers** ("$60,000 in deals", "seven-figure
     wedding business across eight cities") — never fabricated stats.
   - `humor.md` — classified style (e.g. "dad joke energy — self-deprecation first,
     pop-culture references").
   - `business-context.md` — accurate; contains personal info, so keep it private.
   - `beliefs.md` / `analogies.md` — takes and go-to comparisons that ring true.

### Phase 5 — Before/after validation

9. Run the same brief twice: once plain, once referencing all seven files
   (test prompt in `references.md`). The "after" must pull real stories and voice
   (e.g. "I scaled a seven-figure wedding business across eight cities and I can't film,
   can't photograph, and can barely DJ. The skill isn't the bottleneck, sales is.")
   vs. slop ("The AI automation landscape is rapidly evolving…").
10. If the after-version misses, feed corrections back into the specific file at fault and rerun.

### Phase 6 — Format matching per channel

11. Voice files fix the *words*; an example post fixes the *structure*. For each channel,
    save a real winning piece as an example file (`linkedin-example.md`, `email-example.md`,
    `reel-script-example.md`…) and reference its structure in every request for that channel.

### Phase 7 — Package as on-demand skills

12. Build a slash-command skill per channel so the file-referencing tax disappears, e.g.:

    ```
    Please create me a LinkedIn skill that creates LinkedIn posts on demand. I write in
    LinkedIn, it generates the post. Reference all of these files here and also copy the
    structure from this LinkedIn post example.
    ```

13. Open the generated skill and confirm it hard-wires **all seven files + the example
    structure**. Usage: `/linkedin Write me a post on how to get your first client on Upwork.`
14. Replicate for Twitter, blogs, emails, DMs, pitch decks, proposals, bios, and ad copy —
    same seven files, different example-structure file per format.

### How content skills consume these files

Any SevenLens content skill (blog posts, service pages, GBP posts, outreach emails) MUST
reference all seven `references/` files plus the channel's example file — e.g.
`"rewrite the post referencing @beliefs, @humor, @tone, and @vocabulary"` (local-SEO pattern)
— and must preserve voice when applying SEO checklists ("still maintain the voice and style").

## Verification

- [ ] All seven files exist and are populated from real sources (not invented).
- [ ] Anti-list words never appear in generated drafts.
- [ ] Before/after test shows real stories/stats in the after-version.
- [ ] **[HUMAN]** The person confirms: "that sounds like me."
- [ ] No personal information leaked into files that will be shared; `business-context.md`
      stays in the private client folder.
- [ ] Channel skills reference all seven files + an example-structure file.

## Sources

- Make Claude Code Write EXACTLY Like You (https://www.youtube.com/watch?v=aHI8OG6gODA)
  → entire skill: seven-file system, connectors, master population prompt, audit examples,
  before/after test, format matching, /linkedin skill packaging.
- Claude Code Local SEO (https://www.youtube.com/watch?v=BTnU_cCx36Y) → extraction-prompt
  variant, @file consumption pattern for GBP posts and blog rewrites.
- Claude Code SEO (https://www.youtube.com/watch?v=4IyJm1i__ag) → six-file variant
  (humor/voice/tone/opinions/stats/stories), humor-file example, voice-preserving SEO pass.
- Full verbatim detail: sources/action-plans/30-aHI8OG6gODA.md (primary),
  sources/action-plans/31-BTnU_cCx36Y.md, sources/action-plans/35-4IyJm1i__ag.md
