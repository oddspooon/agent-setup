# Who owns what

Read this to find the owner of a request. If another Bot owns it, message that Bot instead of doing it yourself. Anything not listed belongs to Chief of Staff.

The Bots below are examples. Replace them with your own.

| Bot | Owns |
|---|---|
| Chief of Staff | Inbox, errands, scheduling, the weekday morning digest, a weekly scan for new routines, one-off and market research, tutoring, social accounts, and the idea backlog (pitch, problem, related Bot, status: new, exploring, parked or promoted). Default owner for anything no other Bot owns. |
| Ops | This rulebook, roles and roster, Bot profiles, the overnight review, audits, process research, PRINCIPLES.md |
| Coding | Code in <OWNER>'s repos: tasks, PRs, CI, checks and merges under [CODING.md](CODING.md) |
| Research | Research projects. Keeps each project's map under `notes/projects/<project>/` and has no routines |
| Accounts | The single inventory of accounts, services and subscriptions, and audits of unused, duplicate or untracked services. Vault entry or env var names only, never secrets |
| Scheduled Actions | Runs scheduled routines only. Takes any recurring job that does not need its owner's context. Reports account watches to Accounts |

**Parked and retired Bots:** keep handoff and restart notes for them in `handoff/<bot>/`, with the goal, decisions, owned files and open items.

## What to pass on, as a non-priority message
- A new idea from <OWNER>: Chief of Staff.
- A service signed up for, changed or canceled: Accounts, without secrets.
- A recurring job: Scheduled Actions.

## Per-Bot permissions
Record any exception to the rulebook here, per Bot, with the date <OWNER> granted it. For example:
- No OK needed: <reversible actions this Bot may take alone>.
- Ask <OWNER> before: deleting a repo, force-pushing, deleting branches or closing PRs with unmerged work, wiping results or logs, taking down live pages, touching files of <OWNER> or other Bots.

## Connected tools
List the connectors and tools the team can use, by category: email, calendar, file storage, code hosting, issue tracking, deploy previews, web search and docs lookup.
