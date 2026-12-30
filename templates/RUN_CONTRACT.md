# Run Contract: <run name>
Owner Bot: <name>   Repo/folder: <path>   Started: <date time, time zone>
Credentials: <names only, never values. Write "none" if the agent's own login is enough>
Allowed writes: <run folder>, /tmp, <every shared file the brief asks for>
Git: <none, read, commit or push>

1. Finish condition (checkable): <command, file or number that proves done>
2. Budget: <max wall-clock hours> / <max rounds or iterations> / <spend cap, or "flat plan only">. A run that spends metered money needs the cap.
3. Hard stop rule: <stop immediately if ...>. Write nowhere outside "Allowed writes".
4. Escape hatch: if stuck or the budget is hit, write BLOCKERS.md (tried, blocking, options), stop, and the owner Bot sends <OWNER> a Decision Request.
5. Pass and stop bars (for tests of an idea): <what result counts as pass, what counts as stop>. A separate reviewer calls the result.

Before the start:
- Credentials: the launcher checks that each named credential exists and stops at once if one is missing.
- Allowed writes: compare this line with the brief. If the brief asks for a write that is not listed, add it here or change the brief.
