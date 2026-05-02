# Rafal's Legal Plugin (v0.1 — generic research foundation)

A Claude Code skills/commands plugin. **This v0.1 is the generic research backbone**, lifted from [getcompanion-ai/feynman](https://github.com/getcompanion-ai/feynman) and stripped of academic/GPU-specific pieces. Legal-specific adaptation is tracked in [`LEGAL-ADAPTATION-PLAN.md`](./LEGAL-ADAPTATION-PLAN.md).

## What's in here

### Agents (`agents/`)
- `researcher` — primary-source evidence gathering with strict integrity rules (no fabricated sources, URL-or-it-didn't-happen)
- `verifier` — post-process drafts: inline citations, URL liveness checks, removes unsupported claims
- `reviewer` — adversarial reviewer / evidence auditor with FATAL/MAJOR/MINOR severity grading
- `writer` — turns research notes into structured drafts (no citations — verifier owns those)

### Slash commands (`commands/`)
- `/deepresearch <topic>` — full multi-agent investigation with plan → confirm → evidence → draft → cite → review → deliver, plus `.provenance.md` sidecar
- `/lit <topic>` — literature review variant
- `/compare <topic>` — source comparison matrix (agreements, disagreements, confidence)
- `/review <artifact>` — peer-review-style critique with inline annotations
- `/draft <topic>` — paper-style draft from collected research notes
- `/summarize <source>` — long-document summarizer using the RLM pattern (windowed reads, never injects whole doc into context). Three tiers: direct read / windowed bash / parallel chunked subagents.
- `/log` — durable session log

### Skills (`skills/`)
Thin pointers that trigger the corresponding command when relevant. Skill descriptions are written so Claude Code's skill router fires them at the right moments.

## What was deliberately dropped from Feynman

- `replication`, `paper-code-audit`, `modal-compute`, `runpod-compute`, `paper-writing`, `alpha-research`, `autoresearch` — academic/GPU/experiment-loop specific
- `eli5`, `docker`, `jobs`, `watch`, `preview`, `contributing` — utility skills not core to the research spine

## Known gaps before this is production-usable

See [`LEGAL-ADAPTATION-PLAN.md`](./LEGAL-ADAPTATION-PLAN.md) and [`DECISIONS.md`](./DECISIONS.md). The big ones:

1. **Tool-name mismatch** — Feynman prompts reference `web_search` / `fetch_content` / `subagent`. Claude Code uses `WebSearch` / `WebFetch` / Task tool with `subagent_type`. The prompts will mostly still work because Claude reads them as instructions, but they should be normalized.
2. **No legal-specific guidance yet** — these workflows treat all sources equally. Legal research needs jurisdiction handling, primary-vs-secondary authority, pincite discipline, citator/Shepard's logic, and statute-vs-regulation-vs-caselaw differentiation.
3. **`outputs/` / `papers/` directory conventions** — inherited from Feynman; may not be the right convention for matter-based legal work.

## Install (rough — will document properly post-adaptation)

Drop this directory under your Claude Code plugins location, or load via marketplace.

## Source

Original work: [getcompanion-ai/feynman](https://github.com/getcompanion-ai/feynman). Adapted with their structure and prompts as the starting point.
