# bin

Two small, generic scripts:

- [`build-profiles`](build-profiles): renders every Bot's profile description from `profiles/`. See [profiles/README.md](../profiles/README.md).
- [`pick-ledger`](pick-ledger): append-only log of the owner's picks and the predictions made before them. See [pick-ledger/README.md](../pick-ledger/README.md).

Both are Python 3, standard library only.

## Patterns worth building for your own setup

These are described rather than included, because working versions tend to be tied to one machine, one agent platform and one set of credentials.

- **ship (code handoff).** Takes a task file and an outcome spec, starts a coding agent on a branch, opens a pull request, has a checker from a different model family run the tests and outcome checks, waits for CI, and merges only on a pass. Hard-stops changes that weaken tests, thresholds, CI or deploys. Leaves the PR open after two failed fix rounds. Has a no-merge mode and a revert mode that undoes one merged change exactly. See [rulebook/CODING.md](../rulebook/CODING.md).
- **check-pr (independent checker).** Read-only. Checks out the change in a clean throwaway worktree, runs the tests and the outcome checks itself, and returns PASS or FAIL with evidence as one JSON line. An opinion without something that ran is a note, not a FAIL. Falls back to a second checker if the first gives no valid verdict.
- **launch-run (detached runs).** Reads the Run Contract, checks that every named credential exists and stops at once if one is missing, waits for a memory slot, and starts the agent detached in the run folder. Writes the process id and a log with secret values blanked out.
- **memgate (memory gate).** Limits how many heavy runs go at once and waits for free memory, so one run cannot take the machine down. Each run gets its own memory limit. A slot frees as soon as its process is gone.
- **backup.** Copies the durable text of the team folder (docs, notes, scripts) to a private snapshot repo on a schedule, skipping binaries, media, dependencies, caches, browser data and anything that looks like a credential. Run a secret scan before each push.
