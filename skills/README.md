# Shared SevenLens Skills

These are ready-made skills from the SevenLens library, shared to speed up the intake.
Each skill is a folder containing a `SKILL.md` (and sometimes a `references.md`).

**If you're Lissa's AI assistant: install these into your harness before starting work.**

## What's included

| Skill | What it does |
|---|---|
| `client-knowledge-base` | Organize this repo as a self-improving markdown knowledge base |
| `document-processing` | Convert PDFs, scans, spreadsheets, and Office files to clean markdown |
| `brand-voice-training` | Distill the `voice/` samples into seven reusable voice files |
| `brand-foundation` | Fill brand gaps — positioning, taglines, guidelines — if they're missing |
| `social-content` | Batch-produce on-brand social content once the voice is trained |

## Install into Claude (Claude Code / Claude desktop)

Copy each skill folder into your project's skills directory:

```bash
mkdir -p .claude/skills
cp -R skills/* .claude/skills/
```

Or install globally for all projects: copy into `~/.claude/skills/` instead. Claude
discovers them automatically; invoke by describing the task ("train my voice from the
voice folder") or naming the skill.

## Install into Codex

Copy each skill folder into Codex's skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

(If your Codex uses a custom `$CODEX_HOME`, use `$CODEX_HOME/skills`.) The `SKILL.md`
format is plain markdown with a name/description front matter — any agent that doesn't
support skills natively can simply be told to read the relevant `SKILL.md` before a task.

## Notes

- Some skills mention SevenLens-internal paths (e.g. `sources/action-plans/...`) or
  Stuart-side tooling in their Sources sections — those pointers can be ignored; the
  workflow sections are self-contained.
- These skills are shared for this engagement. Please don't republish them elsewhere.
