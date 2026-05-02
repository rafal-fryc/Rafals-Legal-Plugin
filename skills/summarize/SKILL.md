---
name: summarize
description: Summarize a long URL, local file, or PDF using the RLM (Read-Limit-Manage) pattern — source stays on disk, never injected raw into context. Use when the user asks to summarize a document that may be long (opinions, transcripts, contracts, regulations, papers), or any source where context-window pressure matters. Three tiers — direct read for short inputs, windowed bash extraction for medium, parallel chunked subagents for very long.
---

# Summarize

Run the `/summarize` workflow. The slash command expands the full workflow instructions in the active session.

Agents used: `researcher` (Tier 3 only)

Output: summary in `outputs/<slug>-summary.md`. Source stored on disk in `outputs/.notes/<slug>-raw.txt` and never injected directly into context above the Tier-1 threshold.
