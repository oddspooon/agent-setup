# Sources

Where the rules and configs in this template came from. Most came from the owner correcting the Bots when they got something wrong; those are described generically. Outside sources are linked only where they shaped a rule.

| Rule or config | Where it lives | Origin | Added |
|---|---|---|---|
| Draft first: never send, post, buy or delete without the owner's OK | [RULEBOOK.md](RULEBOOK.md), Draft first | Owner rule: anything that reaches another person or can't be undone stays a draft until the owner decides | Dec 2026 |
| Asking a Bot to "get something from someone" is not permission to send | [RULEBOOK.md](RULEBOOK.md), Draft first | Owner correction: added after a request to get something from someone could be read as an OK to send | Dec 2026 |
| Sign-off on messages Bots send to others | [RULEBOOK.md](RULEBOOK.md), Sign what you send | Owner correction: added so recipients can tell a message came from an assistant | Dec 2026 |
| Defer to the owner on direction, scope, goals, spend and infrastructure | [RULEBOOK.md](RULEBOOK.md), Defer to owner on direction | Owner rule | Dec 2026 |
| Decision Request format (one phone screen, options, recommendation, reversibility) | [RULEBOOK.md](RULEBOOK.md), Defer to owner on direction | Owner rule | Dec 2026 |
| Heavy thinking work goes to a coding agent; the Bot relays outcomes | [RULEBOOK.md](RULEBOOK.md), Defer to owner on direction | Owner rule: the owner reads outcomes and decisions, not agent transcripts | Dec 2026 |
| Reversible work proceeds without asking | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work | Owner rule, in the spirit of "never block on the human" practices in coding-agent skill packs | Dec 2026 |
| Reply format and word limits | [RULEBOOK.md](RULEBOOK.md), How Bots reply to owner | Owner correction: added after Bots kept sending long replies | Dec 2026 |
| Plain words without watering down | [RULEBOOK.md](RULEBOOK.md), Working with owner | Owner correction: added after explanations were either too technical or oversimplified | Dec 2026 |
| Stay on the owner's topic | [RULEBOOK.md](RULEBOOK.md), Working with owner | Owner correction: added after updates on other topics interrupted the current one | Dec 2026 |
| Taste log: agree and override lines | [TASTE.md](TASTE.md); [RULEBOOK.md](RULEBOOK.md), Working with owner | Owner rule: learn preferences from the owner's picks, including what an override had that the recommendation lacked | Dec 2026 |
| Pick log and ledger | [pick-ledger/](pick-ledger/PROTOCOL.md); [rulebook/PROCESS.md](rulebook/PROCESS.md), Pick log | Owner-approved measurement of whether a learned profile predicts the owner's choices. Motivated in part by [OpenAI, "Weak-to-Strong Generalization"](https://arxiv.org/abs/2312.09390): a person's stated feedback is an imperfect signal of what they meant, so whether a model predicts them should be measured, not assumed | Dec 2026 |
| Routines only with the owner's yes, at most daily, silent unless needed | [rulebook/PROCESS.md](rulebook/PROCESS.md), Working with owner | Owner rule | Dec 2026 |
| Heavy work runs in a coding agent to keep the coordinating Bot's usage lean | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work | Owner rule | Dec 2026 |
| State lives in files, not chat | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work | Owner rule: added because chats get summarized and decisions were getting lost | Dec 2026 |
| Project notes updated after each talk | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work | Owner rule: every project should be documented so the owner can look it up later | Dec 2026 |
| New projects start with PRINCIPLES.md and GOALS.md | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work; [templates/PRINCIPLES.md](templates/PRINCIPLES.md), [templates/GOALS.md](templates/GOALS.md) | Owner rule | Dec 2026 |
| Setup change log | [setup/SETUP.md](setup/SETUP.md) | Owner correction: added after setup changes were hard to reproduce | Dec 2026 |
| Shared task list per repo | [rulebook/PROCESS.md](rulebook/PROCESS.md), Doing the work | Owner rule | Dec 2026 |
| Run Contract for detached runs | [templates/RUN_CONTRACT.md](templates/RUN_CONTRACT.md) | Owner rule: long runs need a finish condition, a budget, a stop rule and an escape hatch | Dec 2026 |
| Detached, resumable long runs | [rulebook/CODING.md](rulebook/CODING.md), Long and heavy runs | Added after long runs tied to a Bot turn were cut off or lost when the runner crashed | Dec 2026 |
| Memory gate for heavy runs | [rulebook/CODING.md](rulebook/CODING.md), Long and heavy runs | Added after the machine running the agents ran out of memory several times | Dec 2026 |
| Outcomes, not approvals; merge once CI and checks pass | [rulebook/CODING.md](rulebook/CODING.md), Outcomes, not approvals | Owner rule: the owner reviews results, not each pull request | Dec 2026 |
| Never remove or skip CI | [rulebook/CODING.md](rulebook/CODING.md), Outcomes, not approvals | Owner correction: removing CI was rejected | Dec 2026 |
| Independent checker; verdicts only from things that ran | [rulebook/CODING.md](rulebook/CODING.md), Hand off pattern | Team practice for the code handoff loop | Dec 2026 |
| Every correction becomes an automatic check the first time (shift left) | [rulebook/CODING.md](rulebook/CODING.md), Hand off pattern | Team practice | Dec 2026 |
| Prompting agents | [rulebook/CODING.md](rulebook/CODING.md), Prompting agents | [Georgios Konstantopoulos, "Effective Swarm Riding for Engineers"](https://www.paradigm.xyz/writing/swarms). Adopted: ambitious outcomes, short dense prompts with measurable targets, boundaries not steps, no extra orchestration without evals, simulation tests and benchmarks, unattended runs only against a clear metric, cleanup rounds. Not adopted: takes that conflict with the rules above, such as removing CI | Dec 2026 |
| Process loop | [rulebook/PROCESS.md](rulebook/PROCESS.md), Process loop | Owner rule: improve the process when a logged event shows a bottleneck, one trial at a time | Dec 2026 |
| Principles and mindset check | [PRINCIPLES.md](PRINCIPLES.md) | Owner's stated way of thinking, refined through several owner corrections (bold but grounded, leverage existing work, incumbents are not a stop sign, stop bars set in advance) | Dec 2026 |
| Generated Bot profiles | [profiles/](profiles/README.md) | Added so shared rules stay identical across Bots and drift from the source is caught | Dec 2026 |
| Strict Socratic grading in the tutor skill | [skills/private-tutor-session/SKILL.md](skills/private-tutor-session/SKILL.md) | Adapted from Jane Street's socratic-tutor skill, [janestreet/agent_skills](https://github.com/janestreet/agent_skills) (MIT) | Dec 2026 |
