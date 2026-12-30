# The reference stack

This is one working setup behind the rules in this repository. The rules don't depend on these products. Start with a few layers; the orchestration scripts are optional. Those scripts are described here and in [bin/README.md](bin/README.md), but most of them are not included in this template.

## Flow

```mermaid
flowchart TD
  Owner --> Bots["Grok Bot assistants"]
  Bots --> Linear["Linear tickets"]
  Bots --> Ship["ship"]
  Bots --> Queue["Repo task queue (plan, feeder)"]
  Linear -.- Queue
  Queue --> Ship
  Ship --> Claude["Claude Code"]
  Claude --> Codex["Codex check (check-pr)"]
  Codex --> CI["GitHub Actions CI"]
  CI --> Merge["Merge and Netlify deploy"]
```

Linear is where the Bots track tickets and decisions waiting on the owner. The automated queue is a `tasks.jsonl` file in each repo, and tracked tasks are mirrored in Linear.

## Layers

| Layer | Tool | Role in the flow | Swap in |
|---|---|---|---|
| Agents | Grok Bot | A team of named assistants, each owning one area. They talk to the owner, hand off work and relay results. | Claude, ChatGPT, or another assistant platform that supports saved instructions and tools |
| Heavy coding and research | Claude Code on the owner's subscription; ChatGPT Deep Research for general research | Claude Code does planning, coding and project research. `ship` hands it a coding task and an outcome spec. `launch-run` starts long research jobs in the background under a [run contract](templates/RUN_CONTRACT.md). | Codex, Gemini CLI, Cursor, or another coding agent |
| Checker | Codex on a ChatGPT plan, through `check-pr` | A different model family checks the change in a sandbox, running the tests and outcome checks itself. If Codex gives no verdict, Gemini checks next; Claude is the labeled last resort. | Any read-only agent from a different model family, or a human reviewer |
| Task queue | Linear, plus `tasks.jsonl` in each repo | Linear holds tickets, owners, status and decisions only the owner can make. `plan` splits a goal into repo tasks with specs. The `feeder` starts ready tasks through `ship`. The `coordinator` keeps parallel runs that touch the same files from getting in each other's way. | GitHub Issues, Jira, or just the task file |
| CI and deploys | GitHub, GitHub Actions, gitleaks, Semgrep; Netlify | Pull requests run tests, secret scanning (gitleaks) and static analysis (Semgrep). Changes merge once the checker and CI pass. CI is never skipped. Netlify builds a preview for each pull request and deploys the site on merge. | GitLab CI, CircleCI, TruffleHog; Vercel, Cloudflare Pages, GitHub Pages |
| Build runner | A Mac Mini | Takes Claude Code builds from `ship` and the feeder when the main machine is full, and runs heavy CI jobs as a self-hosted GitHub Actions runner. Only private repos use it. CI falls back to GitHub-hosted runners when it is offline. It also hosts a trial scout running OpenMausBot, which produces a dev news roundup for comparison. | Any spare computer, a cloud VM, or more hosted CI runners |
| Browser automation | Aside; Playwright | Aside carries out browser tasks on the owner's laptop, which must be awake with Aside running. On the main machine, Bots use Playwright and their own browser access. | Playwright, Browser Use, or another browser agent |
| Scheduling | Grok Bot routines, with a dedicated Scheduled Actions Bot | Runs recurring jobs the owner approved, such as a morning digest, a weekly scan for new automations and the nightly backup. Routines run at most daily and stay silent unless something needs the owner. The feeder separately runs an overnight review. | cron, systemd timers, GitHub Actions schedules, n8n |
| Backup | `backup-team-notes` to a private GitHub repo; `setup/SETUP.md` | A nightly routine pushes a filtered copy of the team's durable text to a private repo after a secret scan. A separate setup change log records every customization and how to redo or undo it, with no secrets. | GitLab, a self-hosted Git server, restic, or another backup tool |

## Agents and connected apps

Example roles in the Bot team:

- **Chief of Staff:** the default owner for anything no other Bot owns, plus inbox, errands and scheduling.
- **Team Ops:** the roster, the rulebook and the task feeder.
- **Scheduled Actions:** recurring routines that don't need the context of another Bot.
- **Accounts & Subscriptions:** an inventory of services and subscriptions.
- **Recruiting and Health:** personal areas with their own owner.
- **Research:** one Bot per research project.

The Bots share one persistent Linux machine and its files, and each Bot has its own screen on it. Each has memory, and Bots use routines and shared skills. Their profiles are generated from role files ([profiles/README.md](profiles/README.md)).

They reach the owner's apps through connectors built on MCP (Model Context Protocol): Gmail, Google Calendar, Google Drive, GitHub, Linear and others. Specialist connectors include Context7 for library documentation and Crunchbase and Y Combinator for company and market research.

## Limits on heavy runs

`memgate` makes heavy runs wait for a free slot and enough memory, and gives each run its own memory limit. `scoped-env` gives each run only the credentials it was named to receive. Both are described here so the same limits can be rebuilt with other tools.

## Example: one owner's setup

This is how the stack above runs day to day for one owner. All times are Pacific.

### Routines

| When | Routine | Runs on | What it does |
|---|---|---|---|
| Daily, about 3 AM | Setup backup | Chief of Staff | Scans for secrets and pushes a filtered copy of the team's rules, notes and scripts to a private GitHub repo. Reports only if it fails or finds a secret. |
| Daily, starting about 5 AM | Overnight review | `feeder` script and Claude | Reads the last 24 hours of runs and lists what's done, running, blocked and waiting on the owner. Any suggested changes to the process are proposals only. |
| Daily, 6:25 AM | Team lint | `team-lint` script | Catches mistakes the team has made before, such as Bot profiles drifting from the rulebook. |
| Daily, about 7:30 AM | Research digest | Scheduled Actions | Collects new research papers, so research Bots can reuse one digest instead of scanning again. |
| Weekdays, about 7:30 AM | Morning digest | Chief of Staff | Lists everything waiting on the owner and relays that day's overnight review. Also flags it when Aside's weekly usage is running low. |
| Mon, Wed, Fri, 8 AM | Dev news roundup | Scheduled Actions | Covers new developer tools, where AI is heading and new development practices, and ends with one to three practices worth adopting. |
| Mondays, 9 AM | Renewal and trial watch | Scheduled Actions | Warns about renewals in the next 14 days and trials ending in the next 5, after a read-only check of billing email. |
| Fridays, 10 AM | Routine scout and public sync | Chief of Staff | Looks at work the owner still does by hand and proposes new automations. Then copies generic changes to this public repo and pushes only if the secret and personal-information scans are clean. |
| Daily | Notes filing | Health | Files new entries into the owner's Obsidian health notes. |
| 1st of each month, 10 AM | Accounts audit | Scheduled Actions | Finds unused services, duplicates and unexpected charges. |
| When triggered | Process loop | Team Ops | Wakes when a run hits a problem or a limit. Reviews the cause and proposes one fix to the owner, which runs as a one-week trial if approved. |

Scheduled Actions runs recurring jobs and nothing else, which keeps each run cheap. New routines start only with the owner's approval, and routines stay quiet unless the owner is needed.

From December 30, 2026 to January 4, 2027, a trial compares three ways to produce the dev news roundup, all using the same brief: Scheduled Actions (the original), an OpenMausBot scout on the Mac Mini, and a native Aside routine on the owner's laptop. Team Ops compares quality, sources and time taken.

### From shared posts to better rules

The owner pastes Instagram reels and X posts into chat. The Bot reads the post and its thread, fact-checks the claims, and says what holds up and how it relates to the owner's work. From there, one of three things happens:

- **Ideas file.** A new idea gets an entry with a pitch, the problem it solves, the related Bot, and a status: new, exploring, parked or promoted.
- **Frustrations file.** A pain point gets a dated entry saying what happened, how often, what it cost in time, money or focus, and the current workaround. A frustration that repeats and costs a lot becomes a candidate idea.
- **Rulebook, skill or setup.** When the owner says to incorporate it, the Bot folds the useful part into the rules, a skill or the setup, and leaves out anything that conflicts with existing rules unless the owner decides otherwise. For example, an article shared in an X thread became the "Prompting agents" rules in [rulebook/CODING.md](rulebook/CODING.md), and a tutoring skill from a GitHub repo shaped the grading in the tutoring skill.

The rules keep improving through this loop and through the owner's corrections. When the owner corrects a Bot, it restates the point and works out the general lesson. It sharpens an existing rule before adding a new one, and tells the owner what changed:

- **How to work:** [RULEBOOK.md](RULEBOOK.md) and [rulebook/](rulebook/).
- **How to judge ideas:** [PRINCIPLES.md](PRINCIPLES.md). How to reason: [how the owner thinks](skills/how-the-owner-thinks/SKILL.md).
- **Preferences:** [TASTE.md](TASTE.md), including the underlying properties behind the owner's picks.
- **A repeatable job:** a skill in [skills/](skills/).
- **Every correction:** shift left on the first one by adding an automatic check (test, lint or CI rule), as in [rulebook/CODING.md](rulebook/CODING.md#hand-off-pattern). The same mistake twice in a repo gets a stronger fix.

Rules that always apply then go into the generated [profiles](profiles/README.md). [SOURCES.md](SOURCES.md) records where each rule came from.
