---
name: document-processing
description: Extracts knowledge from client documents at scale — picks the right OCR tier (traditional vs structure-aware vs VLM), chunks long documents, uses screenshot/visual reads when text parsing loses answers, picks build-time vs run-time knowledge layers, and prints custom CLIs for apps with no API. Use when the user says "process these PDFs/scans", "OCR these documents", "extract data from these files", or "connect to an app without an API".
---

# Document Processing

Turns a client's messy document estate — PDFs, scans, spreadsheets, web pages, and data locked
inside apps — into agent-readable knowledge, choosing the cheapest approach that doesn't lose
the answers. Key evaluation question throughout: "there is a big difference between something
working versus is it actually worth using?"

## Prerequisites
- For visual/screenshot reads: Chrome + Playwright, and the Pixel Shots skill's environment
  variables (paths) set so it can drive Chrome
- For CLI printing: Chrome DevTools access to the target web app and the Printing Press
  toolkit (printingpress.dev)
- **[HUMAN]** Client logins/credentials for any web apps whose data must be captured
- Downstream: feed extracted markdown into the `client-knowledge-base` skill

## Workflow

### Phase 1 — Triage the corpus: pick the OCR tier
Decide by use case, not hype:
| Corpus | Approach | Tools |
|---|---|---|
| Lots of clean, simple pages | Traditional OCR — fast, cheap, CPU-capable, deterministic; loses page structure | Tesseract, PaddleOCR |
| Tables, forms, invoices — layout carries meaning | Structure-aware parser — keeps tables and reading order without an LLM | Docling (table/layout parsers, markdown export), PaddleOCR PP-Structure |
| Messy, varied, or handwritten documents | VLM — reads the page like a photograph; **warning: can hallucinate values when unsure instead of leaving a blank** | Local VLM, or Datalab's API / Chandra 2 |

Before adopting any new OCR model, verify its benchmark claims independently against current
OmniDocBench-class leaders (Mistral OCR 4, Chandra 2, MinerU 2.5 Pro, PaddleOCR VL, GLM OCR)
— vendor stats usually beat a baseline nobody runs in production.

### Phase 2 — Long documents: default to chunk-and-parallelize
1. Production default: split documents into pages, OCR pages in parallel across workers,
   aggregate results, restart failed workers (durable execution). Standard pipeline: Docling,
   with a local VLM fallback for complex documents.
2. Adopt single-shot sequential processing **only** where chunking actively causes problems:
   translations, audio transcripts, or tables/sentences that span page breaks and get sliced
   at chunk boundaries.
3. If single-shot is genuinely needed, Unlimited-OCR (Baidu, open weights, fine-tuned on
   DeepSeek OCR; MoE ~3B params/~0.5B active) is the reference option — but know its limits:
   32,000-token input ceiling (so "unlimited" is not unlimited), tested only to ~40+ pages,
   and only two resolution modes survive from DeepSeek OCR: **Gundam** (high-res tiling,
   page-by-page, batch required) and **Base** (lower-res, whole document in one pass). Serve
   locally via SGLang in Docker; build a small test app that streams transcription, captures
   layout/coordinates, and shows GPU use before trusting it.

### Phase 3 — When text parsing loses the answer: go visual
1. Diagnose **parser loss** first: test questions whose answers live in tables, charts, or
   diagrams. Research finding: on a 1,000-question factual benchmark, over a third of failures
   were caused by HTML→text conversion destroying the answer before search; the agent itself
   caused under 10%.
2. For single pages where WebFetch fails (it converts pages to markdown and misses diagrams):
   install the **Pixel Shots** skill from the Pixel RAG repo (three commands; set the env-var
   paths for Chrome/Playwright). Its slash command screenshots the page and a multimodal
   model reads the image directly (e.g. reading team formations 4-2-1-3 / 4-2-2-2 off a
   diagram WebFetch couldn't see). Reserve it for demonstrated WebFetch failures — the
   screenshot route is much slower.
3. To build a visual knowledge base (screenshot RAG) over a visually rich corpus: render
   every page as an image at fixed width → slice into fixed-height tiles → embed each tile
   with a vision embedding model → store vectors in a vector DB → at query time hand
   retrieved tiles to a VLM. No text anywhere in the pipeline, so the lossy step is gone.
4. Budget the moved costs before committing: ingestion is where the money goes (reference:
   7M pages = 30M tiles = 8×H100 GPUs for 2 days and 5+ TB tile storage); query-time reading
   needs a VLM of at least ~4B parameters (accuracy drops >12.5 points below that floor).
   Upside: behind a multi-hop research agent, prompt tokens fell 37.5M → 3.6M (~10x).
5. Production stance: **hybrid retrieval** — route visually rich documents to a visual index
   and clean text to a text index, or expose both retrieval tools and let the agent choose.
   Don't dump working text-RAG pipelines wholesale.

### Phase 4 — Choose the knowledge layer around the extracted content
1. Diagnose against the four requirements for agents at scale: can the agent (a) navigate
   the data (relationships, entities), (b) retrieve it quickly, (c) trust its freshness, and
   (d) improve across sessions? Identify which is failing before picking architecture.
2. **Stable corpora, recurring known questions** (contracts, compliance, manuals) →
   build-time compiled knowledge layer: a Karpathy-style wiki (use `client-knowledge-base`)
   or Pinecone Nexus-style typed artifacts. Requires recompiling when sources change.
3. **Fast-changing operational data across many sources** (the "why is my order late?" bot
   that needs customers + orders + shipping + tickets + policies at once) → run-time context
   layer, per the Redis Iris pattern:
   - Change-data-capture sync (Redis Data Integration or equivalent) from source DBs
     (Postgres, Oracle, Snowflake, MongoDB) into a fast operational copy — agents can make
     thousands of times more requests than a human; never let them hit transactional systems.
   - Remodel the copy: flatten/denormalize so the agent never joins across tables (joins are
     incredibly unreliable in agentic RAG); index for speed.
   - Model entities, fields, relationships + role-level access control; expose them as scoped
     tools via MCP or CLI (find product by range, get customer by ID, search by text…) —
     never raw database access.
   - Two-tier memory: short-term session memory with a TTL matched to data staleness, plus
     promotion of durable preferences/patterns to long-term (see `agent-memory`).
   - Optional semantic response cache (LangCache pattern): check for similar prior responses
     before calling the LLM — but similar past responses can be out of context, so evaluate
     thoroughly before trusting it.
4. Neither is plug-and-play: plan ongoing maintenance — when the shape of source data
   changes, update the retrieval layer's models and mappings to match.

### Phase 5 — Connect data sources that have no API (print a CLI)
1. Standing first move when connecting any external tool: ask whether a CLI already exists.
   Preference order for token efficiency: **CLI > API > MCP** — an MCP preloads every tool
   description into each session's context ("the whole menu first"); APIs return verbose
   JSON; a CLI returns only what was asked.
2. Check the Printing Press Library repo for community-printed CLIs first (existing: Google
   Photos, Google Ads, Mercury, Kalshi, Domino's, Notion, Slack, Linear, Fireflies.ai):
   `What are the top CLIs here that might be useful to me, given all you know about me?`
3. Install the Printing Press toolkit (printingpress.dev GitHub repo) with a personalization
   prompt: `Using this, what are the top three CLIs that I can print based on all you know
   about me?`
4. **[HUMAN]** Capture the HAR — the only manual step: open the target site in Chrome, press
   F12 → Network tab → tick "Preserve log" → confirm recording → perform the actions to
   automate once (e.g. adding a food entry) → right-click the request list → Copy →
   **"Copy all as HAR"** → hand the archive to Claude Code.
5. Claude runs the rest end-to-end: reads the HAR, picks out the real API calls, drops
   tracker noise, groups endpoints by topic. Steer the spec to match exactly the actions
   wanted, then approve — Printing Press generates a token-efficient Go CLI plus a Claude
   Code skill (and an OpenClaw skill / MCP server if wanted).
6. Set up the local mirror when prompted: download the relevant subsection (not the whole
   database) of the tool's remote data into a local SQLite cache so repeat queries hit the
   local copy — avoids IP blocks, saves tokens/bandwidth; ask Claude to prune it if it grows.
7. Invoke like any skill — slash command, natural language, a scheduled routine, or through
   a Telegram-connected agent.

## Verification
- **Parser-loss audit:** run a QA test set against the processed corpus and classify each
  failure as parser loss, ranker miss (answer present but outside top-K), or agent error —
  fix the pipeline stage that's actually failing.
- **Retrieval A/B:** same question against the original binaries and the processed markdown;
  the processed side must answer with specifics.
- **OCR spot-check:** formatting and tables survived; on the VLM tier, verify no hallucinated
  values against source pages.
- **CLI check:** each generated command runs against the live service and the spec covers
  exactly the captured actions; SQLite mirror returns current data for a known-changed record.
- **Cache check (if semantic caching enabled):** evaluate a query set for out-of-context
  cache hits before production.

## Sources
- DeepSeek + Baidu for Reading Long Documents (Unlimited-OCR)
  (https://www.youtube.com/watch?v=hESwB7Xv-K8) → Phase 1, Phase 2.
- The New RAG Method that Sees the Page Instead of Reading It
  (https://www.youtube.com/watch?v=90kPA7DOdRk) → Phase 3, Verification (parser-loss audit).
- RAG Just Got Inverted. Here's The Stack That Replaces It.
  (https://www.youtube.com/watch?v=F-Ewm7qOr_c) → Phase 4.
- The OpenSource Tool That Connects Claude to ANY App You Use
  (https://www.youtube.com/watch?v=J44D3BrGKoo) → Phase 5, Verification (CLI check).

Full verbatim detail: sources/action-plans/03-hESwB7Xv-K8.md,
sources/action-plans/04-90kPA7DOdRk.md, sources/action-plans/06-F-Ewm7qOr_c.md,
sources/action-plans/17-J44D3BrGKoo.md.
