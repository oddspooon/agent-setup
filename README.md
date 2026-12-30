# agent-setup

A template for running a small team of AI agent "Bots" for one owner. Copy it, fill in the placeholders, and adapt the rules to your own taste.

It is a set of plain markdown files plus two small scripts. Any agent tool that reads files can use it. The rules are vendor-neutral: they don't depend on a particular vendor or model. [STACK.md](STACK.md) shows one working stack, with Grok Bot, Claude Code, Codex, Linear and the other tools behind it.

The repo gives you instructions and templates. You supply the agent platform, messaging and scheduling. Where a rule or config came from is listed in [SOURCES.md](SOURCES.md).

## The philosophy

- **Draft first.** Bots prepare drafts of emails, messages, posts, purchases and deletions. The owner sends, buys or deletes. Asking a Bot to "get something from someone" is not permission to send.
- **Outcomes, not approvals.** The owner sets the vision and reviews results. They are not a gate on every pull request. Code merges once CI and the agreed checks pass, and never by skipping CI.
- **Defer on direction.** Decisions about direction, scope, goals, spend or infrastructure go to the owner as a short Decision Request. Everything reversible keeps moving.
- **Succinct replies.** Answer first, keep to word limits, never cut risks, costs, failures or numbers, and put extra detail in a linked file.
- **One owner per area.** Each Bot owns a set of work. A request that belongs to another Bot is handed to that Bot.
- **Taste learning.** When the owner agrees with or overrides a recommendation, the Bot logs it in `TASTE.md`. A pick log measures whether a learned profile actually predicts the owner's choices before anyone relies on it.
- **Setup log.** Every change to the setup (services, Bots, routines, skills, tools, settings) is recorded with how to redo or undo it, and never with secrets.
- **State lives in files.** Files, not chat history, hold decisions and progress. Never re-ask the owner what a file already answers.

## Layout

| Path | What it is |
|---|---|
| [RULEBOOK.md](RULEBOOK.md) | The one page every Bot reads before starting work |
| [rulebook/PROCESS.md](rulebook/PROCESS.md) | Doing the work, routines, the pick log, the process loop |
| [rulebook/CODING.md](rulebook/CODING.md) | Code handoff, checks, merges, heavy runs, prompting agents |
| [rulebook/ROSTER.md](rulebook/ROSTER.md) | Who owns what, with example Bots |
| [PRINCIPLES.md](PRINCIPLES.md) | Mindset template for ideas and go/no-go calls |
| [TASTE.md](TASTE.md) | Template for logging the owner's agree and override picks |
| [setup/SETUP.md](setup/SETUP.md) | Setup change log template |
| [profiles/](profiles/README.md) | Bot profiles generated from role files, shared rules and triggers |
| [pick-ledger/](pick-ledger/PROTOCOL.md) | The pick log: protocol, and a small append-only ledger script |
| [templates/PRINCIPLES.md](templates/PRINCIPLES.md), [templates/GOALS.md](templates/GOALS.md) | Templates every new project starts with before building |
| [templates/RUN_CONTRACT.md](templates/RUN_CONTRACT.md) | Contract for detached background runs |
| [skills/](skills/) | Reusable skills, scrubbed to be generic |
| [bin/](bin/) | `build-profiles` and `pick-ledger` |
| [AGENTS.md](AGENTS.md) | Short map for coding agents that read `AGENTS.md` |
| [STACK.md](STACK.md) | The reference stack: the tools in one working setup, and what to swap in |
| [SOURCES.md](SOURCES.md) | Where each rule and config came from |

## Start here (about five minutes)

1. Copy this repo into a folder your agent tool can read. Call that folder `<team-root>`.
2. Replace the placeholders listed below: `<OWNER>`, `<team-root>` and `<SIGNATURE>`.
3. Start with one Bot. Keep one role file in `profiles/roles/` (for example `chief-of-staff.md`) and its entry in `profiles/bots.json`, and delete the others.
4. Run `bin/build-profiles`, then paste `profiles/out/<bot>.txt` into that Bot's profile or instructions in your agent tool.
5. Give the Bot read access to `<team-root>`, and ask it for something small, such as a draft reply to an email.
6. Add more Bots, and edit [rulebook/ROSTER.md](rulebook/ROSTER.md) to say what each one owns, once the first one works.

The taste log ([TASTE.md](TASTE.md)) is useful from the first day. The pick log, detached-run launchers, weekly profile snapshots and the process loop are optional and can wait (see [rulebook/PROCESS.md](rulebook/PROCESS.md)).

Then:
- Fill in [PRINCIPLES.md](PRINCIPLES.md), [skills/how-the-owner-thinks/SKILL.md](skills/how-the-owner-thinks/SKILL.md) and the role files with your own content.
- Keep a private backup of your filled-in copy. This template holds no personal data; your copy will. Don't commit `profiles/live/` (copies of your live profiles) to a public repo.

## Placeholders

These appear across the files. Replace them everywhere.
- `<OWNER>`: the person the Bots work for.
- `<team-root>`: the folder where you keep this setup.
- `<SIGNATURE>`: the sign-off added to messages Bots send to other people, for example "Sent by <OWNER>'s AI assistant".

Other angle-bracket fields, such as `<date>` or `<Area, ...>` in the templates, are filled in per entry, not globally.

## License

MIT. See [LICENSE](LICENSE).
