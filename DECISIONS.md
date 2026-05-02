# Decisions

## 2026-05-01 — Plugin format: Claude Code skills + commands + agents
**Chosen:** Standard Claude Code plugin layout with `.claude-plugin/plugin.json`, `commands/*.md`, `skills/*/SKILL.md`, `agents/*.md`.
**Alternatives:**
- Inline approach — merge each prompt into its SKILL.md so skills are self-contained (no commands dir).
- Fork Feynman as a standalone CLI — too heavy, not what user wants.
**Why:** Faithful to Feynman's architecture (skills are thin entry points, commands hold workflow, agents hold subagent prompts) and idiomatic for Claude Code plugins. Keeps each concern in its own file so legal adaptation can target one layer at a time.
**Trade-offs:** Two-step indirection (skill → command) — slightly more files than the inline approach. Worth it for separation of concerns.
**Revisit if:** Claude Code plugin spec changes, or if the indirection turns out to confuse the skill router.

---

## 2026-05-01 — Copy Feynman content largely verbatim in v0.1
**Chosen:** Lift agents and prompts as-is; do not legal-adapt yet.
**Alternatives:**
- Legal-adapt during port — rewrite each prompt for legal context now.
- Write new prompts from scratch using Feynman as inspiration only.
**Why:** User decision — get the good bones in fast, adapt later in a focused pass. Verbatim copies preserve Feynman's hard-earned discipline (provenance rules, integrity commandments, FATAL/MAJOR/MINOR severity, on-disk verification) which would be easy to dilute during simultaneous adaptation.
**Trade-offs:** Some prompts contain academic-flavor language (`peer review`, `arxiv`, `benchmarks`) that will read oddly until adapted. Tool names (`web_search`, `fetch_content`, `subagent`) don't match Claude Code's (`WebSearch`, `WebFetch`, Task). Documented in LEGAL-ADAPTATION-PLAN.md.
**Revisit if:** Legal adaptation pass reveals that wholesale rewrite is cleaner than incremental edit.

---

## 2026-05-01 — License: ignored per user direction
**Chosen:** Copy Feynman content without verifying license compatibility.
**Alternatives:** Audit Feynman LICENSE before copying; rewrite anything with copyleft constraints.
**Why:** User explicit direction ("fuck a license"). Logged here so the decision is on the record.
**Trade-offs:** If Feynman is GPL/AGPL-licensed, redistributing this plugin under a different license could violate that license. Not a runtime problem — only matters if/when this plugin is published or shared.
**Revisit if:** This plugin gets published publicly or shared with anyone outside the user's personal use.

---

## 2026-05-01 — Skills dropped from port
**Chosen:** Drop `replication`, `paper-code-audit`, `modal-compute`, `runpod-compute`, `paper-writing`, `alpha-research`, `autoresearch`, `eli5`, `docker`, `jobs`, `watch`, `preview`, `contributing`.
**Alternatives:** Port everything and let users ignore unused skills.
**Why:** Each dropped skill either (a) depends on academic-paper or GPU infrastructure that does not apply to legal research, (b) depends on Feynman-specific tooling (`alpha`, `pi-autoresearch`) we do not have, or (c) is plugin-housekeeping (contributing, preview) that does not belong in a personal plugin.
**Trade-offs:** `summarize` keeps Feynman's RLM windowing approach which is gold for long opinions/contracts; we kept it. `session-search` was also dropped — it depends on Feynman's own session JSONL storage in `~/.feynman/sessions/`, which Claude Code does not produce. Could be rebuilt against Claude Code transcripts in a later phase.
**Revisit if:** A specific dropped skill turns out to be useful (e.g., `docker` for sandboxed contract execution? unlikely but possible).
