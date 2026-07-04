# References — client-knowledge-base

## 1. The one-shot second-brain setup prompt

Reconstructed from the source video's description of the prompt's contents (the creator's
verbatim prompt is linked below the video and was not read out on screen).
<!-- GAP: creator's exact prompt text lives in the description of
https://www.youtube.com/watch?v=K2BpNt3UBOQ — swap it in if higher fidelity is wanted. -->

```
Set up a self-improving knowledge base ("second brain") for me on this machine, based on
Andrej Karpathy's LLM wiki pattern. Create a knowledge-base folder containing:

1. raw/ — a dumping ground for all research and files to be captured. Both I and you can
   put things here (deep-research results, shared article links, converted documents).
2. wiki/ — the organization layer, with three files you maintain:
   - index: a table of contents listing concepts, entities, and sources — your map for
     parsing the knowledge base fast
   - log: a date-stamped record of everything added or removed
   - processed: a registry of which raw files have already been ingested, so future
     sweeps skip them
3. outputs/ — where artifacts go when I ask you to create PDFs, slide packs, or apps from
   this knowledge.
4. CLAUDE.md — the operating manual for this knowledge base, loaded every session. State
   that the knowledge base is self-improving and based on Karpathy's LLM wiki pattern,
   include a view of the building blocks and architecture, and maintain this file yourself:
   when I change the rules in conversation, self-edit it.
5. Schedule a weekly "dream sequence" maintenance routine (default: every Monday) that
   (a) ingests anything new in raw/, and (b) lints the wiki — flagging contradictions,
   stale claims, duplicates, and orphans in the index. I can also invoke it manually.

Include a command I can run for you to teach me how to use the system (feed it inputs,
ask it questions, run the dream sequence).

Before building, ask me two refinement questions: (1) what topic/focus this wiki should
have, and (2) whether you should pull knowledge from the internet via deep research, or
I will supply the files myself. State your plan and wait for my go-ahead.
```

Customization pattern (natural language, agent self-edits CLAUDE.md and reschedules):
```
Update the second-brain system: when new raw files are ingested, don't auto-update the
wiki — let the dream sequence handle that. Also make the dream sequence run daily instead
of weekly.
```

## 2. MarkItDown prompts (verbatim from source)

Personalized install:
```
Hey, so I want to install this tool by Microsoft. Can you tell me how best it would fit my
setup? And what are my top three use cases for it, please, based on everything that you
know about me?
```

Batch conversion:
```
Hey, so I want to flatten this set of files into markdown files. Can you use the
MarkItDown tool in order to do that, please?
```

Retrieval A/B test question:
```
Are the numbers in our investor pitch consistent with our actual Q1 results?
```

Graph visualization:
```
Can you create a one-page HTML slide that shows a force-directed graph similar to
Obsidian's interface, where the size of each bubble corresponds to the contents of each of
these MD files, and I also want the interactivity where if I click on each of those
bubbles, it will open the MD file for us so that we can inspect what is in there.
```
(Reference output auto-classified files by department: orange = marketing, blue = ops,
green = finance, plus people and readme/other, with search and filter.)

Wiki gap analysis:
```
Hey, so I want to see how I can personalize and integrate this Karpathy LLM wiki idea into
our setup. Can you recommend ideas for me, please? [+ URL of Karpathy's LLM wiki gist]
```

## 3. OKF structure summary

- **Knowledge bundle** → self-contained hierarchical collection of **concepts** (.md files);
  **concept ID** = path within the bundle.
- **Front matter (YAML):** `type` required — free text, not centrally registered; pick
  descriptive, self-explanatory values. Optional: `title`, `description`, `resource`,
  `tags`, `timestamp`, plus arbitrary custom keys.
- **`resource`:** pointer to the page's live source of truth (Python file, database table,
  API endpoint) — keeps markdown thin and fights staleness.
- **Indexes:** global index file + an index file in every subdirectory (the key upgrade over
  Karpathy's gist, which had only a global index); one-line explainers per entry. Optional
  log file.
- **Links:** standard markdown links in the body assert relationships (graph edges; absolute
  links relative to bundle root, or relative links). Edges are untyped — relationship kind
  lives in prose.
- **Citations:** at the bottom of a concept, linking to external sources supporting claims.
- **No required body sections.**
- **Known caveats:** OKF standardizes the container, not the knowledge (your "customers" vs
  their "clients" won't align across bundles); Obsidian imports the folder but index files
  appear as extra graph nodes; curation is the hard part — schedule the LLM and keep a human
  in review.

## 4. Producer-agent guardrails (to replicate as Claude Code hooks)

From Google's OKF reference agent — deterministic validation keyed off the `type` field:
- Verify the agent actually fetched any URL it cites before enrichment (no hallucinated URLs).
- Refuse writes that would shrink a verified schema.
- Refuse writes that would drop citations.

## 5. Four C's / second-brain prompts (verbatim from source)

Grill-me extraction interview (originally Matt Pocock's skill, modified to write brainstorm
docs into an auto-created brainstorm folder; 15–30 questions per session):
```
Use the grill me skill to figure out everything about my business.
```

Connection wiring (after giving Claude the tool's API documentation):
```
Here are the exact endpoints I need to connect to — what do you need, how does that work?
```

Error-correction after a confident mistake:
```
Update your CLAUDE.md so this never happens again. Update the skills so this never happens
again. Always be verifying the exact source, and show me the exact source where you're
getting this data from.
```

Skill feedback loop (run after every skill use so capabilities compound):
```
Here's what I liked about what you just did. Here's what I didn't like. Update the skill.
Let's run it again.
```

Rich-context build prompt pattern (give the *why* and self-verification instructions so
first passes land ~92% instead of ~70%):
```
This is a demonstration for YouTube, so don't feel the need to make this
production ready, but it should be easy to understand, so don't make it
confusing. Once you have built that, use a dynamic workflow to verify that
everything is accurate and works as expected. It's really important that you
are visually checking your work and testing that different personas would be
able to click through this and understand it — meaning a beginner, a software
engineer, a business owner, etc.
```

## 6. Obsidian-vault LLM wiki prompts (video 83, verbatim)

Setup flow: install Obsidian (obsidian.md) → Manage vaults → Create new vault → locate it
inside the AI-OS project → open the vault folder in Claude Code (`claude` in the terminal)
→ paste Karpathy's LLM-wiki gist in full (linked in the video description), followed by:
```
You are now my LLM wiki agent. Implement this exact idea file as my complete second
brain. Guide me step by step. Create the CLAUDE.md schema with my full rules, set up
the index, the log, define folder conventions, and show me the first ingest example.
From now on, every interaction follows the schema.
```

Ingest prompt (URL + PDF dropped in `raw/`, in one message; expect one dense source →
5–10+ cross-linked pages, ~10–12 min for two dense sources):
```
Read this article and then ingest that into our wiki here. And also I dropped in a PDF
in the raw called [name], and I want you to also ingest that.
```

HTML knowledge-explorer prompt (near-verbatim; experiential phrasing lands better on
Fable-class models — same request took ~a day of Opus 4.8 iteration on the same database):
```
Turn this messy blob of [transcript/source] connections into something that people could
actually look at and understand. I want this to be a simple resource that's not
overwhelming, but shows my audience how these tools, techniques and ideas connect to
each other — in a way that a beginner could understand and could click through and it
wouldn't overwhelm them.
```

Visual-journey recap prompt (near-verbatim; one-shot page with real stats, branding, funnel):
```
Tell me a story about the past 6 months. Build me a visual journey of what we've done so
far in [year].
```

Model note: run scaffold and ingests on Opus (Fable is overkill there); reserve Fable-class
models for post-ingest generation. Structure note: flat wiki until clusters earn subfolders;
every wiki ends up with different structures/rules because of its data type. Portability:
"it's just markdown files with routing" — any agent (Codex, etc.) can be pointed at the
same folders.
