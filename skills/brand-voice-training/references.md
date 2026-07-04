# Brand Voice Training — Full Templates & Prompts

Verbatim assets preserved from "Make Claude Code Write EXACTLY Like You (Free Templates)"
(https://www.youtube.com/watch?v=aHI8OG6gODA), with supporting variants from the SEO
masterclasses (31-BTnU_cCx36Y, 35-4IyJm1i__ag).

## 1. The seven-file voice template

Create all seven in the client project's `references/` folder:

```
vocabulary.md        # words/phrases you use + words you never use + sign-offs
tone.md              # how you address people (e.g. warm, direct, conversational,
                     # "talking like I'm sitting across from you, not lecturing")
stories.md           # real-life stories with real stats, for reference in posts/emails
humor.md             # how you joke (e.g. dad-joke energy, self-deprecation first,
                     # pop-culture references)
business-context.md  # who you are, what your business/work is
beliefs.md           # what you stand for, your takes and opinions
analogies.md         # comparisons and metaphors you habitually use
```

### What "good" looks like per file (audit examples from the video)

- **vocabulary.md** — phrases actually used: "hey [name]", "hey guys", "sweet", "awesome",
  "cool", "no worries", "happy to do whatever"; email sign-off "Best, Jono".
  **Anti-list** (words never used): "henceforth", "furthermore", "moreover".
- **tone.md** — "warm, direct, conversational — talking like I'm sitting across from you,
  not lecturing."
- **stories.md** — real events Claude may cite: "I ran a wedding DJ company and here is my
  story"; real stats only ("$60,000 in deals starting from zero", "seven-figure wedding
  business across eight cities") — "it's not making up some BS."
- **humor.md** — classified style: "dad joke energy — self-aware, slightly cringey, would
  embarrass my hypothetical 14-year-old kid; self-deprecation first; pop culture references."
- **business-context.md** — who you are, what you do/sell. Contains personal info — keep private.
- **beliefs.md** — takes and opinions you stand for.
- **analogies.md** — the comparisons you reach for.

### Voice-extraction file content example (humor file from the SEO masterclass, 35)

```
Plumbing is boring, your job is to make it more fun. Every blog post should be funny,
this isn't optional. Opening rule: if the first 50 words don't land at least one dad joke,
or a self-aware wink, or a parenthetical aside, rewrite them. We are not a brochure, we are
a guy at the pub who has had one beer and is now explaining how the toilet works.
```

### Six-file variant mapping (from videos 31/35)

The SEO videos use `humor / voice / tone / opinions / stats / stories`. Standardize on the
seven-file set: `opinions` → `beliefs.md`; `stats` → merge into `stories.md`;
`voice` → split across `vocabulary.md` and `tone.md`.

## 2. Master population prompt

Run after the Gmail + Fireflies connectors are enabled (always allow) and manual samples
are pasted in. Reconstructed from the walkthrough:

```
Auto-populate all of these voice files for me:
- Read the last 100 emails from my Gmail.
- Read the last 25 transcripts from my past meetings on Google Meet and Zoom (via Fireflies).
- Use the LinkedIn post(s) pasted below under "LinkedIn posts".
- Fill in the business context by scraping my website.
- Use the passage pasted below under "humor passage" — it represents my sense of humor.
Please filter any examples that we clearly shouldn't be using: anything with
personal information, empty emails, all that kind of stuff.

LinkedIn posts:
[pasted post]

Humor passage:
[pasted passage]
```

Notes:
- Borrowed passages work for traits you can't source from the person's own writing
  (the video used a dad-jokes article the creator didn't write).
- Extraction-prompt variant when working from pasted samples only (from video 31):

```
Please extract from these posts data to put into my @beliefs, @humor, @tone, and
@vocabulary. I want to make sure that you understand what I sound like so you can
write like me.
```

- Business-context variant (video 31): `Pull up this website [URL] — add to
  business-context.md what I do.`

## 3. Before/after test prompt

```
Hey Claude, write me a 100 word LinkedIn post on how to land your first AI
automation client.
```

Run once **plain**, then again **referencing all seven voice files**. Compare:

- **Generic slop (fail)**: "How to land your first AI automation client — what you need to
  know. The AI automation landscape is rapidly evolving in 2026…" / "Landing your first AI
  automation client isn't about cold pitching strangers. It's about solving one pain point."
- **On-voice (pass)**: "If I had $100 and needed to close my first AI automation client,
  here's exactly how I'd do it. This is the same approach I used to close my first $60,000
  in deals, starting from zero. Upwork. Not because it's easy, but because it removes the
  hardest part of starting. Why it works: clients already know they have a problem, they're
  already actively looking for a solution, and they already have a budget."
  And: "I scaled a seven-figure wedding business across eight cities and I can't film,
  can't photograph, and can barely DJ. The skill isn't the bottleneck, sales is."

## 4. Channel-skill creation prompt (verbatim as spoken)

```
Please create me a LinkedIn skill that creates LinkedIn posts on demand. I write
in LinkedIn, it generates the post. Reference all of these files here and also
copy the structure from this LinkedIn post example.
```

Usage after creation (new conversation required for the skill to take effect):

```
/linkedin Write me a post on how to get your first client on Upwork.
```

Replicate per channel — Twitter, blog posts, emails, DMs, pitch decks, proposals, bios,
ad copy — same seven files, a different example-structure file per format.

## 5. Voice-preserving consumption rule for other skills

When another skill applies mechanical requirements (SEO checklists etc.) to voice-trained
content, always include the balance clause (from video 35):

```
We also need to add all the following items but still maintain the voice and style
of the blog post.
```
