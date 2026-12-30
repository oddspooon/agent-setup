# agent-setup

A template for running a small team of AI agent "Bots" for one owner. Copy it, fill in the placeholders, and adapt the rules to your own taste.

It is a set of plain markdown files plus two small scripts. Any agent tool that reads files can use it. Nothing here depends on a particular vendor or model.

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
| [templates/RUN_CONTRACT.md](templates/RUN_CONTRACT.md) | Contract for detached background runs |
| [skills/](skills/) | Reusable skills, scrubbed to be generic |
| [bin/](bin/) | `build-profiles` and `pick-ledger` |
| [AGENTS.md](AGENTS.md) | Short map for coding agents that read `AGENTS.md` |

## Getting started

1. Replace every placeholder: `<OWNER>`, `<your-repo>`, `<team-root>`, `<SIGNATURE>`.
2. Edit [rulebook/ROSTER.md](rulebook/ROSTER.md) to list your Bots and what each owns. The example Bots are Chief of Staff, Research, Coding, Ops, Scheduled Actions and Accounts.
3. Fill in [PRINCIPLES.md](PRINCIPLES.md), [skills/how-the-owner-thinks/SKILL.md](skills/how-the-owner-thinks/SKILL.md) and the role files in `profiles/roles/` with your own content.
4. Put the rulebook where every Bot can read it, and point each Bot's profile at it (see [profiles/README.md](profiles/README.md)).
5. Keep a private backup of your filled-in copy. This template holds no personal data; your copy will.

## Placeholders

- `<OWNER>`: the person the Bots work for.
- `<team-root>`: the folder where you keep this setup.
- `<your-repo>`: a repository name.
- `<SIGNATURE>`: the sign-off added to messages Bots send to other people, for example "Sent by <OWNER>'s AI assistant".

## License

MIT. See [LICENSE](LICENSE).
