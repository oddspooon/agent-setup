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
