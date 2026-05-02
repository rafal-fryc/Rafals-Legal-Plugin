# Legal Adaptation Plan

This document is the roadmap for turning the v0.1 generic research foundation (lifted from Feynman) into a legal-research plugin. Each item is a discrete adaptation pass — work them in any order, but do not skip the **Critical** ones before serious legal use.

---

## Layer 1 — Critical (do these before any real legal work)

### 1.1. Replace `verifier` agent's URL-only model with legal authority model
**File:** `agents/verifier.md`
**Current:** Verifier checks URL liveness via `fetch_content`. Treats all sources equally.
**Adaptation:**
- Add **authority hierarchy**: constitutional > statutory > regulatory > caselaw (binding > persuasive) > secondary (treatises, law reviews) > tertiary (legal news, blog posts).
- Reject citations to AI-generated or unverified case names — *Mata v. Avianca* problem. Every cited case must be confirmed via a verifiable database (CourtListener, Justia, Google Scholar, Westlaw/Lexis if available) **and** the cite parser must succeed.
- **Pincites mandatory** for any quoted or paraphrased holding. No "see generally" hand-waves on critical claims.
- Distinguish between **citation exists** (the case is real) and **citation supports the proposition** (the holding actually says what we claim). The current verifier already enforces "verify meaning, not just topic overlap" — keep that, sharpen it for legal context.

### 1.2. Add jurisdiction awareness to `researcher` agent
**File:** `agents/researcher.md`
**Current:** Source quality hierarchy assumes academic/general-web context.
**Adaptation:**
- Add jurisdiction as a first-class dimension: every legal source tagged with jurisdiction (federal circuit, state, agency) and date.
- Tag each source as **binding** or **persuasive** for the user's target jurisdiction (which the workflow must elicit upfront).
- Replace academic source-quality rules with legal: official reporters > court websites > Google Scholar/CourtListener > Justia > secondary commentary. Reject Wikipedia and blog posts as primary authority.
- Flag overruled / abrogated / superseded cases — current researcher has no concept of this.

### 1.3. Hallucination defense — case-name & cite verification
**Where:** New step in `verifier` + new tool conventions.
**Why:** This is the #1 failure mode of LLM legal work. *Mata v. Avianca* (2023) sanctioned lawyers who cited fabricated cases.
**Adaptation:**
- After draft + cite, run a dedicated **citation existence check** before review: every case cite must be resolved to a real, accessible record. If it cannot be resolved, the case is presumed fabricated and stripped.
- For statutes / regulations: confirm the section number exists and the quoted text matches the current version.

---

## Layer 2 — Workflow adaptations (rename + reframe existing commands)

### 2.1. `/deepresearch` → `/legalresearch`
**Adaptation:**
- Add an explicit **issue → rule → analysis → conclusion** (IRAC) skeleton to the draft step instead of the generic "executive summary / findings by theme" structure.
- Add jurisdiction elicitation to the plan step ("Federal? Which circuit? Which state? Which date range?").
- Replace `papers/` output dir with `memos/` or matter-named dirs (e.g., `matters/<matter-slug>/research/`).

### 2.2. `/lit` → `/authority-survey` (or kill it)
**Adaptation:** Literature review maps directly to "survey of authority on X." Same workflow, but framed as binding-vs-persuasive split per jurisdiction. May be redundant once `/legalresearch` is solid — consider deleting.

### 2.3. `/compare` → `/split-of-authority`
**Adaptation:** Comparing sources maps perfectly to "circuit split" or "state split" analysis. Adapt the comparison matrix columns: jurisdiction, holding, reasoning, dicta vs. holding, status (good law / abrogated / criticized).

### 2.4. `/review` → `/brief-critique` and `/contract-review`
**Adaptation:** Two distinct adaptations of the same skeleton:
- **Brief critique** — adversarial read of a brief or memo: weak arguments, unsupported propositions, missed counter-authority, factual gaps.
- **Contract review** — different beast: clause-by-clause risk analysis, missing standard provisions, ambiguous terms, deviations from playbook. May warrant its own dedicated workflow rather than reusing `/review`.

### 2.5. `/summarize` — KEEP MOSTLY AS-IS (this one is gold)
**Why:** Long opinions, deposition transcripts, contracts, regulations — all routinely exceed context windows. The RLM tier-3 chunked approach handles them cleanly.
**Adaptation:** Minor — the per-chunk extraction prompt should ask for legal-relevant items (holdings, parties, procedural posture, key facts, ratio decidendi) instead of generic "key claims + methodology."

### 2.6. `/draft` — KEEP, lightly reframe
**Adaptation:** Replace academic paper structure (abstract, related work, method, experiments) with memo or brief structure (question presented, brief answer, facts, discussion, conclusion). Probably worth two variants: `/memo` and `/brief`.

### 2.7. `/log` — KEEP AS-IS
**Why:** Session logging is jurisdiction-neutral. Useful for matter diaries, billable-time reconstruction, and continuity between sessions on a long matter.

---

## Layer 3 — Runtime fixes (Claude Code compatibility)

These are bugs in the v0.1 port — not legal-specific, but blockers for the plugin actually running.

### 3.1. Tool-name normalization
- Feynman uses: `web_search`, `fetch_content`, `get_search_content`, `subagent`, `pi-charts`, `pi-generative-ui`, `memory_remember`, `alpha`, `init_experiment`, `run_experiment`, `log_experiment`.
- Claude Code uses: `WebSearch`, `WebFetch`, `Task` (with `subagent_type`), no native chart tool, no native memory tool, no `alpha`, no autoresearch tools.
- **Action:** Sweep all `prompts/` and `agents/` files. Rewrite tool references to Claude Code equivalents. Drop references to tools that don't exist (charts, generative-ui, memory).

### 3.2. Subagent invocation pattern
- Feynman dispatches subagents via JSON blocks like `{ "tasks": [...], "concurrency": 4 }`.
- Claude Code dispatches via the Task tool with one call per agent (parallel possible by sending multiple tool uses in one assistant message).
- **Action:** Rewrite the JSON examples in `commands/` to be Task-tool examples.

### 3.3. Skill → command linkage
- Each `skills/*/SKILL.md` says "Run the `/X` workflow." Confirm Claude Code's plugin loader actually exposes `commands/X.md` as `/X` — verify by loading the plugin and trying it.

---

## Layer 4 — New legal-only skills (build from scratch)

These have no Feynman analog.

### 4.1. `citator` skill
Status check on a case: Has it been overruled? Distinguished? Followed? Criticized? Pulls from CourtListener's citator data or similar. Hard to do without a paid Westlaw/Lexis API — note this is the first place a paid API integration becomes worth it.

### 4.2. `bluebook` skill
Format citations to Bluebook (or ALWD) standard. Pure text-transformation skill — no external calls needed. Drives consistency across drafts.

### 4.3. `holding-extractor` skill
Given an opinion, extract: (a) the rule announced, (b) the facts that triggered the rule, (c) the holding, (d) any dicta. Distinct from `/summarize` — much narrower output.

### 4.4. `playbook-check` skill
Given a contract and a playbook of must-have / nice-to-have / must-not-have clauses, produce a gap report. Domain-specific (M&A, employment, NDA, MSA, etc.) so probably starts as one playbook and grows.

### 4.5. `dsr` (data subject request) skill
Templated workflow for handling GDPR/CCPA/etc. data subject requests. Already partially covered by the existing `legal` skill in your global library — confirm overlap before duplicating.

---

## Layer 5 — Conventions and infrastructure

### 5.1. Output directory convention
- Feynman dumps to `outputs/`, `papers/`, `notes/` at the project root.
- For matter-based legal work, prefer `matters/<matter-slug>/{research,memos,drafts,notes}/`.
- **Action:** Decide at adaptation time. May be configurable.

### 5.2. Privilege and confidentiality
- Nothing in the v0.1 port flags privileged content. Need a convention: any matter dir is presumed privileged; never include matter content in web searches; never paste matter content into external tools.
- **Action:** Add a privilege-warning preamble to every command that touches matter content.

### 5.3. Source database conventions
Document what sources are acceptable for each task type:
- Free: CourtListener, Justia, Google Scholar, official court websites, government sites for statutes/regs.
- Paid (if available): Westlaw, Lexis, Bloomberg Law, Fastcase.
- Authoritative secondary: official treatises (Wright & Miller, Moore's, Restatement, etc.), top-tier law reviews.
- Reject: random blogs, AI-generated summaries of cases, Wikipedia for primary law.

---

## Suggested order of operations

1. **First session** (after this v0.1): Layer 3 (runtime fixes) — get the plugin actually working in Claude Code.
2. **Second session**: Layer 1.1 + 1.3 (hallucination defense, citation existence checking). This is the single highest-value adaptation.
3. **Third session**: Layer 2.1 + 2.5 + 2.6 (rename `/deepresearch` → `/legalresearch` with IRAC, lightly adapt `/summarize` and `/draft` for legal output). At this point the plugin is genuinely useful.
4. **Fourth session onward**: Pick from Layer 4 based on actual day-to-day need. Don't build skills speculatively — build the one you need next.

Layer 5 is ambient — apply as you go.
