---
name: client-knowledge-base
description: Builds a self-improving markdown knowledge base ("second brain") for a client or business — one-prompt Karpathy-wiki scaffold, Four C's second-brain/AI-OS layering, documents flattened to markdown with MarkItDown, OKF front matter, and a scheduled dream-sequence lint. Use when the user says "set up a knowledge base for <client>", "build a second brain", "build an AI OS", "organize the client's documents", or "convert these files to markdown".
---

# Client Knowledge Base

Creates a per-client second brain that is just folders and text files — no vector/RAG
databases; an Obsidian vault is an optional graph front end — organized on Karpathy's
LLM-wiki pattern, structured to the Open Knowledge Format, and maintained by the agent
itself so it is far more powerful on day 100 than on day one.

## Prerequisites
- Claude Code (the desktop app exposes the Routines UI for the scheduled sweep; any surface
  works — the sweep can also be run manually)
- MarkItDown (Microsoft, free, open source, GitHub 100k+ stars) — installed in Phase 2
- **[HUMAN]** Client supplies the source documents (or grants access to where they live)
- If documents are scans/complex PDFs that MarkItDown mangles, run the `document-processing`
  skill first to choose an OCR approach

## Workflow

Build in **Four C's** order — Context (Phases 1–3), Connections (live data, Phase 3),
Capabilities (skills built on the KB), Cadence (Phase 5). The first two make the second
brain; the last two make the AI OS on top. Precondition habit: default to one harness
(Claude Code) for everything so context, memory, and preferences compound in one place —
"an OS doesn't start with architecture, it starts with a default."

### Phase 1 — Scaffold the five building blocks (one prompt)
1. Send the one-shot setup prompt (full text in references.md). It instructs Claude to build,
   inside a knowledge-base folder:
   - `raw/` — deliberately messy dumping ground for all inputs (user and agent both write here)
   - `wiki/` — the organization layer with three files: **index** (table of contents of
     concepts, entities, sources — the map for fast parsing), **log** (date-stamped record of
     everything added or removed), **processed** (registry of already-ingested raw files so
     sweeps skip them)
   - `outputs/` — where generated artifacts (PDFs, slide packs, apps) land
   - `CLAUDE.md` — write it as a **router, not an encyclopedia**: the assistant's role and
     goal, then pointers to where things live (exact wiki path, master index and how to
     search it, tools, API keys, where skills live and how they're structured, what's active
     when). Sent as system prompt every session; **the agent self-edits it** when rules
     change. (The original one-prompt method wrote it as a fuller operating manual — keep its
     "self-improving per Karpathy's LLM-wiki pattern" statement, but keep content out and
     pointers in.)
   - the **dream sequence** — a scheduled maintenance routine (weekly by default, e.g. Mondays)
2. Obsidian-vault variant (video 83, ~5 min): install Obsidian, create a vault **inside the
   AI-OS project** (so the router sees every topic wiki), open the vault folder in Claude
   Code, and paste Karpathy's LLM-wiki gist in full plus the "You are now my LLM wiki agent"
   prompt (verbatim in references.md). Obsidian's graph view becomes the human front end.
   Run scaffold and ingests on Opus — Fable-class models are overkill until generation time.
3. Answer the refinement questions: the wiki's topic/focus (this client's business), and
   whether Claude should pull internet deep research or the user will supply files.
4. Review Claude's stated plan and confirm once ("go ahead"); verify the folders exist on disk
   and the routine appears under Routines in the desktop app.

**Definition of done:** all five blocks exist; dream sequence scheduled; the built-in teach
command explains the three usage motions (feed inputs, ask questions, run the sweep).

### Phase 2 — Flatten client documents to markdown (MarkItDown)
1. Install with a personalization prompt rather than a bare install:
   ```
   I want to install this tool by Microsoft [MarkItDown GitHub link]. Tell me how best it
   would fit my setup, and what are my top three use cases for it, based on everything you
   know about me?
   ```
2. Batch-convert the client's folder of Office files:
   ```
   I want to flatten this set of files into markdown files. Use the MarkItDown tool to do
   that: [folder path]
   ```
   Handles PDF, Excel, PowerPoint, Word, images — one `.md` per file, into `raw/`.
3. Verify formatting survived and note the size reduction (reference demo: ~1,000 KB of
   Office files → ~40 KB of markdown, ~25x, no information loss).
4. Write the standing rule into the operating manual: all knowledge-base information lives in
   markdown — the lingua franca that is both machine-readable and human-readable; convert
   binary files on ingest.

### Phase 3 — Structure the wiki as an OKF knowledge bundle
Adopt Google's Open Knowledge Format (~450-line vendor-neutral open spec that formalizes
Karpathy's LLM-wiki gist). Ingest the spec, then restructure `wiki/`:
1. One concept = one `.md` file; the concept ID is its path (e.g. `services/seo-retainer.md`).
2. YAML front matter on every page: `type` is **required** (free text — pick descriptive,
   self-explanatory values); `title`, `description`, `resource`, `tags`, `timestamp`
   recommended; arbitrary custom keys allowed. For advisory KBs add `category`,
   `when-to-apply`, and `confidence` — new/untested material enters **low** until validated,
   so the agent prioritizes proven frameworks over fresh ideas.
3. Use the `resource` field to point each page at its live source of truth (a file, database
   table, or API endpoint) instead of copying content in — keep pages thin to fight staleness.
4. Index files: a global index **plus an index file in every subdirectory**, each entry a
   one-line explainer, so agents traverse a huge wiki without relying on file names.
5. Interlink concepts with standard markdown links in the body (these are the graph edges;
   the relationship kind lives in prose — edges are untyped). Append citations at the bottom
   for claims backed by external sources.
6. Positioning: skills tell an agent HOW to do something; the OKF bundle tells it WHAT you
   know. A skill can point at the bundle for its knowledge. Keep agentic RAG for search over
   very large corpora — the wiki is the curated compiled-knowledge layer, not a RAG replacement.
7. Let structure emerge from the data: keep a new wiki **flat** (easier for the agent to
   search) until real clusters earn subfolders — a meeting-transcripts wiki may stay flat
   forever, while a content-transcripts wiki grows concepts/entities/sources/techniques/tools.
   One client = potentially several topic-split wikis, all reachable from the CLAUDE.md router.
8. Split static vs live data: static context (background, transcripts, achievements) lives in
   markdown; anything constantly changing (subscriber counts, revenue, messages) comes through
   **connections**. List the tier-one weekly reaches — revenue, customers, calendar, comms,
   tasks, meetings, knowledge — note where each lives, and wire each via API or CLI (preferred
   over MCP servers for control and cost): give Claude the tool's API docs and say "here are
   the exact endpoints I need to connect to — what do you need, how does that work?" No
   database is needed at the start — markdown plus this wiki is enough.

### Phase 4 — Daily usage motions
1. **Feed it:** drop files into `raw/`, or run deep research on the client's market and dump
   sources into `raw/` (index and log update on ingest). URLs work too — "read this article
   and ingest it into our wiki" (prompt in references.md). Expect one dense source to become
   5–10+ cross-linked wiki pages (~10–12 min for two dense sources); the payoff is the
   **cross-source connection pages** that surface relations you'd miss reading separately.
2. **Capture on the go:** from mobile, share an article link to Claude and say "save this" —
   it lands in `raw/` with the source URL recorded, and the wiki updates.
   **Extract what's in the owner's head:** run a "grill me" interview skill — 15–30 questions
   per session, answers written as brainstorm docs into the KB — until head-only knowledge is
   on disk (invocation in references.md). **[HUMAN]** The client/owner answers the interview.
3. **Seed from a book (specialist advisor):** turn a trusted book/framework into a grounded
   advisor. Give the agent the chapter list first and have it make an extraction plan; paste
   the text in ~3-chapter batches (paste beats uploading PDFs past ~15 pages — or flatten via
   Phase 2); each batch runs extract → atomize → normalize into one-concept pages (what it is /
   why it works / how to apply / examples, plus when-to-apply and confidence front matter),
   cross-linked to sources saying similar things. Then **gate the advisor on the KB**: its
   instructions reference the wiki as a mandatory read before answering, with an explicit
   low-confidence refusal + clearly-labeled-ungrounded-opinion fallback when coverage is
   missing. Update the ingestion skill with what each run teaches (e.g. "always ask for a
   chapter list first"). Ingestion prompts in the video 86 action plan; demoed in Notion's
   personal agent but explicitly portable to any harness. **[HUMAN]** — you must own/source
   the book text.
4. **Ask it:** query in natural language; Claude consults the wiki index to locate and pull
   the specific raw files (e.g. "my summary notes from Google I/O").
5. **Create from it:** ask for PDFs, slide packs, or small apps built from the wiki — they go
   to `outputs/`. Reference outputs from video 83 (prompts in references.md): a beginner-
   friendly clickable HTML knowledge explorer (prompt experientially — "in a way that a
   beginner could understand... wouldn't overwhelm them"; this landed in one shot on Fable 5
   where a day of Opus 4.8 iteration on the same data didn't), and a one-shot "visual journey"
   business recap pulling real stats, branding, and the funnel from the KB.
   For big outputs work assembly-line style: one specialized session per stage
   (research → `/clear` → draft → polish), chained by outputs, with parallel subtasks delegated
   to cheaper models (Sonnet, Haiku) that return one clean summary.
6. Share/port the bundle by zipping the folder or pushing it to a GitHub repo — the recipient
   imports it into their own agent. The bundle is **tool-agnostic IP**: keep `.claude`,
   `.codex`, and `.agents` with both CLAUDE.md and AGENTS.md in parity so any coding agent can
   run it — the folders, markdown, skills, and logs survive model swaps.

### Phase 5 — Freshness guards and the dream sequence
1. The dream sequence runs on schedule: ingest anything new in `raw/` (skipping the processed
   registry), then **lint the wiki for contradictions, stale claims, duplicates, and orphans
   in the index**. Run it manually anytime in natural language. Pair it with a monthly
   **growth pass** — "review the knowledge base, flag anything outdated, suggest three new
   entries based on the gaps" backed by reputable-source research — run as a manually
   triggered skill rather than an always-on scheduled agent (far cheaper), with proposed
   entries approved before they land.
2. Add harness-level guardrail hooks emulating Google's producer agent: verify any URL cited
   was actually fetched (no hallucinated citations), and block wiki writes that would shrink
   a verified schema or drop citations.
3. Customize behavior by conversation — e.g. "don't auto-update the wiki on ingest; let the
   dream sequence handle it, and run it daily instead of weekly." Claude self-edits CLAUDE.md
   and reschedules the routine.
4. **Cadence must be earned:** only automate battle-tested behaviors — as autonomy rises,
   cost, risk, and maintenance all rise. Classify each automation's trigger deliberately
   (manual ask / event such as a new email or booked call / schedule such as every Monday),
   deploy as a routine, loop, or deterministic script, and keep visibility, check-ins, and a
   named owner for every automation.
5. **Keys, not prompts, as the permission layer:** "a prompt is never a permission layer —
   assume that if it can, it will." Give agents scoped API keys (e.g. read-only transcript
   access) so the blast radius of a misread task is zero (cautionary tale: an agent emailed a
   wrong discount code to ~150–200K subscribers). When something goes wrong, treat it as data:
   "Update your CLAUDE.md so this never happens again; update the skill so this never happens
   again," and demand sources for claims (prompts in references.md).
6. **[HUMAN]** Periodic human review of what the sweep changed: the wiki is a duplicate of the
   client's source of truth and can drift or go stale minutes after compilation — an LLM on a
   schedule plus human moderation is the required combination.

## Verification
- **Gut check:** ask the KB something about the business. A stranger-sounding answer means
  more context/connections work; a teammate/co-founder-sounding answer means the second brain
  is live.
- **Architecture pulse check:** ask it to find files and pull data — if retrieval is fast,
  the structure is fine; if it searches for minutes on something a human would find instantly,
  restructure. Run `/context` at session start: even a fully loaded KB should stay lean
  (~40K tokens).
- **Retrieval A/B test:** ask the same business question against the original binary files and
  the markdown KB (e.g. "Are the numbers in our investor pitch consistent with our actual Q1
  results?"). The markdown agent must answer with specifics; the binary agent typically cannot
  parse the needed files.
- **Graph audit:** generate the one-page HTML force-directed graph of the wiki (prompt in
  references.md) — bubble size by content volume, clickable nodes, auto-classified by
  department — and inspect for orphan nodes and missing clusters.
- **Gap analysis:** feed the agent Karpathy's LLM-wiki gist URL and ask for setup-specific
  integration recommendations with a percent-complete assessment; implement the gaps.
- **Entry-gate test (advisor KBs):** ask a question the KB cannot yet answer — the agent must
  read the wiki first, report low confidence ("there's nothing in there"), recommend running
  the ingestion motion, and clearly label any opinion as ungrounded. Then ask a real question
  after ingest — the answer should cite the ingested source and blend it with client context.
- **Registry integrity:** `processed` registry matches `raw/` contents; `log` shows dated
  entries for every ingest; dream-sequence output lists what was linted.
- **Cross-link check:** after a batch ingest, confirm genuinely related sources earned a
  shared connection page (reference: two frontier-model reports → one benchmarking page that
  flagged mismatched harnesses), then walk a few backlink chains; if the organization misses,
  update the ingest rules so it doesn't recur — make it make sense to the AI AND to you.

## Sources
- Build a Self-Improving Claude Knowledge Base with ONE Prompt
  (https://www.youtube.com/watch?v=K2BpNt3UBOQ) → Phase 1, Phase 4, dream sequence in
  Phase 5, Verification (registry integrity).
- This New Google Format Gives Your AI Agent a Second Brain
  (https://www.youtube.com/watch?v=zwl9Uyw2DjA) → Phase 3 (OKF), guardrail hooks and
  freshness caveats in Phase 5, bundle sharing.
- Microsoft's HIDDEN Agent Tool that 100k Developers installed
  (https://www.youtube.com/watch?v=CRTxKRRZqeo) → Phase 2 (MarkItDown), Verification
  (retrieval A/B, graph audit, gap analysis).
- I Turned Claude Fable 5 Into the Ultimate Second Brain
  (https://www.youtube.com/watch?v=8QQ_INxAhRs) → Four C's build order and harness-default
  habit (Workflow intro), CLAUDE.md-as-router (Phase 1), static-vs-live connections
  (Phase 3), grill-me / assembly-line / tool-agnostic bundle (Phase 4), cadence-earned and
  keys-not-prompts guardrails (Phase 5), gut check and pulse check (Verification).
- Fable 5 + Karpathy's LLM Wiki is Basically Cheating
  (https://www.youtube.com/watch?v=hQvwMj7IJe4) → Obsidian-vault scaffold variant and
  Opus-for-ingest note (Phase 1), flat-until-earned structure and multi-wiki routing
  (Phase 3), URL ingest and HTML-explorer/visual-journey outputs (Phase 4), cross-link
  check (Verification).
- Turn Books Into AI Business Advisors (Full Notion Demo)
  (https://www.youtube.com/watch?v=OAgU6sOmih0) → advisory front matter keys
  (confidence/when-to-apply, Phase 3), book-to-advisor seeding and entry gate (Phase 4),
  monthly growth pass (Phase 5), entry-gate test (Verification).

Full verbatim detail: sources/action-plans/10-K2BpNt3UBOQ.md,
sources/action-plans/02-zwl9Uyw2DjA.md, sources/action-plans/20-CRTxKRRZqeo.md,
sources/action-plans/73-8QQ_INxAhRs.md, sources/action-plans/83-hQvwMj7IJe4.md,
sources/action-plans/86-OAgU6sOmih0.md.
