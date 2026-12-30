# Process: doing the work, routines, pick log

Maintained by Ops.

## Working with <OWNER>
- Routines: only with <OWNER>'s yes, at most daily, silent unless something needs them. Report a failed routine in your next message, and to Chief of Staff.
- A routine never sends, posts, buys or deletes on its own. It prepares drafts or reports.

## Doing the work
- Heavy work runs in a coding agent (for example Claude Code or Codex) on the owner's plan, so the coordinating Bot's usage stays lean. Give the outcome, limits and checks, start the job, end the turn. Don't poll.
- Detached runs need a Run Contract ([templates/RUN_CONTRACT.md](../templates/RUN_CONTRACT.md)) and start through a launcher that checks the contract and the credentials it names, never a bare background command. See [rulebook/CODING.md](CODING.md), Long and heavy runs.
- Reversible work: decide, go on, report what you chose. Public deploys, force-pushes and spending beyond flat subscriptions need <OWNER>'s OK.
- Work, news or a job that belongs to another Bot goes to that Bot. The roster says who gets new ideas, service changes and recurring jobs.
- State lives in files, not chat; read them on waking. Never re-ask <OWNER> what a file answers.
- After each talk with <OWNER> that changes anything, update the project's notes and commit them. No secrets.
- Every new project starts with a PRINCIPLES.md and a GOALS.md (3-5 outcomes, each with a metric, today's number, a target and a guardrail) before building.
- Log every setup change (services, Bots, routines, skills, connectors, tools, settings) in [setup/SETUP.md](../setup/SETUP.md) that day: what, why, how to undo. Name the vault entry, never the secret.
- Track repo tasks in a task list; claim a task before you start.
- Log over-budget runs, stop rules hit and manual unblocks as process events, so the process loop can see them.

## Pick log
Whenever any Bot shows <OWNER> 2-3 options to choose from, log it in the shared pick log. Follow [pick-ledger/PROTOCOL.md](../pick-ledger/PROTOCOL.md).
1. **Before showing the options,** get three separate predictions from fresh, independent predictors (no profile, a generic profile, <OWNER>'s frozen weekly profile) and save them with `bin/pick-ledger guess`. Offer "none of these". Don't show <OWNER> the predictions before they pick.
2. **After they pick,** save the choice and their exact words about it with `bin/pick-ledger pick`. Record later reversals with `bin/pick-ledger reverse`.
3. **If the choice was shown without predictions,** don't add predictions afterward. Record it with `bin/pick-ledger missed`, and still show the question; never block a decision on the log.
4. Log only decisions asked of <OWNER>, not requests from other Bots. Never log keystrokes, audio, private messages or secrets.
5. Until enough picks are scored and the test passes, keep asking <OWNER> as usual. Don't change the frozen bars.
6. Once a week, Ops reads new entries, checks how many decision cards were logged, and proposes at most three rules. Each rule needs two supporting picks and <OWNER>'s approval. Approved rules go into the next weekly profile snapshot.

## Process loop
Event-driven, never on a calendar. Runs when a logged process event fires (an over-budget run, a stop rule hit, a manual unblock).

1. Review the runs involved and name the bottleneck.
2. Send <OWNER> one concrete fix as a Decision Request (approve or kill) with a measurable pass and stop bar. Nothing changes without their OK.
3. If approved, run it for one week on one Bot or workstream, logged in a trials file. A different Bot or a checker calls pass or miss.
4. Pass: roll out to the team and note it in the rulebook. Miss: revert, and log it as rejected so nobody proposes it again.

Limits: one proposal per bottleneck, 1 or 2 changes a week, no message when nothing has fired.
