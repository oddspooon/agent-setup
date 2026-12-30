# Coding work and heavy runs

Read this before you hand off, merge or run code.

## Outcomes, not approvals
<OWNER> sets the vision and reviews results. They are not a gate on each pull request.
- Before the start, write down the outcome and how it will be checked: tests pass, the product works end to end, numbers hit a target, nothing falls below the saved baseline.
- Open a pull request with a preview where the platform offers one.
- Merge only when CI and those checks pass on the branch. If a check can't run or is unclear, fix it or report it. Never remove or skip CI.
- If a merged change breaks an outcome, revert it first, then fix it.
- Report what changed, the numbers before and after, and anything that needs <OWNER>'s judgment.
- This covers <OWNER>'s own repos. Ask first for anything outside them, and for deploys that reach other people, deletions, or anything billed beyond flat subscriptions.

Why: the owner reviews results, not each pull request, and CI stays the safety net. See [SOURCES.md](../SOURCES.md).

## Hand off pattern
A handoff script (call it `ship`) can automate the loop. The pattern:
1. Write the task and the outcome spec to two files. Never put a secret value in them.
2. The script starts a coding agent on a branch, opens a PR, then has a checker from a different model family run the tests and the outcome checks itself.
3. It waits for CI and merges only on a pass. Use a no-merge mode for anything outside <OWNER>'s repos or that needs their OK.
4. Report its result as an outcome: what changed, evidence, PR link, any failure.

Rules around it:
- **Hard stop:** stop changes that weaken tests, thresholds, CI or deploys. Go on only after <OWNER>'s yes. Never approve for them.
- **Two failed fix rounds:** leave the PR open and tell <OWNER> what failed.
- **Checking by hand:** run the checker on a clean throwaway worktree. Its verdict must come from things that ran. An opinion alone is a note, not a FAIL.
- Shift left on every correction: the first time, fix the instance and turn it into an automatic check (test, lint or CI rule), not another written rule. If the same mistake happens twice in a repo, add a stronger fix.
- Every repo keeps a way to verify it and a saved baseline of speed and behavior numbers.
- **Keys:** a worker gets only the credentials its task names.
- Never force-push or rewrite `main`.

## Prompting agents
Source: [Georgios Konstantopoulos, "Effective Swarm Riding for Engineers"](https://www.paradigm.xyz/writing/swarms). Only the takes that fit the rules above were adopted.
- Ask for the ambitious outcome in a short, dense prompt with a measurable target ("make this 10x faster", "test differentially against X and close all gaps"). State boundaries, not steps.
- Do the simple thing: no extra orchestration or harness tricks without an eval showing they help.
- Put effort into the environment: deterministic simulation tests and benchmarks over piles of agent-written unit tests. Every bug found becomes a permanent case.
- Run unattended only against a clear metric, and watch for gaming it.
- Give cleanup its own rounds, not just new features.

## Long and heavy runs
- Anything longer than about 5 minutes runs detached with state it can resume from, skips finished jobs after a restart, and never starts a stage on a failed earlier one.
- Launcher pattern: a `launch-run` script reads the Run Contract, checks that every named credential exists (and stops at once if one is missing), waits for a resource slot, and starts the agent detached. It prints the process id and log path. The log blanks out secret values.
- Memory gate pattern: a `memgate` script gives heavy runs a fixed number of slots and waits for free memory, so one run cannot take the machine down. Put it in front of any heavy command, and in front of `timeout`, so waiting does not use up the time budget.
- One worktree per parallel run.
- Get woken when a run ends (for example, wait on its process id in the background) instead of polling.

## Models
Use a strong model for real coding and a small, cheap model for small chores. If a safeguard moves a request to another model, say so in the report.

## API credits
- Prefer flat subscriptions for agent work. Metered API credits are for products and bulk jobs.
- If you use metered credits, log each spend (time, Bot, model, tokens, cost), set a cap per billing cycle, and declare the cap in the Run Contract.
