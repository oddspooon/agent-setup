---
name: "Audit agent project progress"
description: "Use when the owner feels an agent-run project is spinning its wheels and wants to know what real progress was made versus churn, and why."
---
# Audit agent project progress (read-only)

Never message Bots, launch or cancel agents, push code, or change anything during the audit.

1. Gather evidence:
   - The owning Bot's transcript or conversation history.
   - The repo: commits, merged and open PRs, CI runs, with dates.
   - Project files: docs, plans, results folders, goal or thesis docs, review notes.
   - Coding agent session logs for the project's working folders (timestamps show where time went).
2. Build a dated timeline (owner's time zone) of what actually happened.
3. List concrete artifacts that exist and work (merged code, passing CI, benchmark numbers, docs) with links.
4. Find loops and stalls: repeated failed attempts, re-planning, infrastructure churn, polishing measurements instead of the core goal, waiting on approvals. Name root causes (no dated milestone, no stop rule, removed human checkpoints, undefined "done", infrastructure limits).
5. State the current completion target and whether it is well-defined.
6. Recommend 3-5 fixes: one dated milestone with a stop rule, freeze scope, which judgment-heavy parts the human should drive, a standard return package for every handoff (what was tried, numbers, PR link, time and spend, next decision), and only then infrastructure changes.
7. Report in plain language: progress vs churn verdict first, then timeline, root cause, and recommendations.
