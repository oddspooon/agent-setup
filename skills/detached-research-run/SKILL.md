---
name: "Detached research run"
description: "Use when a research or analysis job is heavy (many searches, fetches or API calls) and should run in a background coding agent on the owner's plan instead of the coordinating Bot's usage: brief a detached run through the launcher, get woken when it ends, then spot-check and deliver."
---
# Detached research run

Offloads heavy research to a background coding agent (for example Claude Code or Codex) so the coordinating Bot's usage stays lean.

## Steps
1. **Write the brief to a file** next to the output, e.g. `<dir>/<topic>-brief.md`. Include:
   - the goal and who it's for
   - the exact deliverables and the output path
   - the sample or scope, and the input files it should read
   - the rules: never invent numbers, prices, people or companies; mark estimates; cite links; no outreach, sign-ups or contacting anyone; no private emails or phones
   - politeness limits for any API or site it reads (serial requests, delays, a total request cap, and a cache folder like `<dir>/<topic>-work/`), and respect each source's terms
   - the output format, starting with an executive summary and a verdict, and following the team mindset file if one exists (PRINCIPLES.md)
2. **Launch it detached:** write `<dir>/RUN_CONTRACT.md` from [templates/RUN_CONTRACT.md](../../templates/RUN_CONTRACT.md) first, with every credential the brief needs on its `Credentials:` line. Then start it with your launcher, which checks the contract and credentials and runs the agent in the background. It prints the process id and the log path (`<dir>/run.log`), or says what is missing. Don't start the agent directly in a way that skips the contract check.
3. **Confirm it started:** after about 20 seconds, check the process is alive. The log may stay empty until the end, so watch the work folder's file times for progress.
4. **Get woken when it ends** without polling: wait on the process id in a background shell, then list the output and the end of the log. If a watcher is interrupted, check whether the run is still alive before relaunching anything.
5. **Spot-check:**
   - the output file exists and every requested section is there (`grep -n '^#' <output>`)
   - the counts match the ask (for example 20 targets)
   - the run log's closing notes list blocked sources and limits; carry those caveats forward
6. **Deliver** to whoever asked: give the path plus a 5-7 sentence summary with the verdict, key numbers, top risks and gaps. Reporting only, with no follow-up actions.
