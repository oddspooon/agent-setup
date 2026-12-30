# Pick ledger protocol

Write this protocol before any ledger entries, freeze it with `bin/pick-ledger init`, and don't change the bars afterward. A change needs a new protocol approved by <OWNER> and a new data folder. The bars below are a starting example.

## What is scored

- Every Bot logs decisions where it shows <OWNER> 2-3 concrete options. Add "none of these" (recorded as `none`).
- Before the options are shown, record three separate predictions with confidence: no profile, a generic profile, and <OWNER>'s own profile. Do not show <OWNER> the predictions before they pick.
- Use three fresh, independent model calls or isolated subagents. Each gets only the current question and options, plus its own profile:
  - **No profile:** nothing about <OWNER>.
  - **Generic profile:** "a smart founder with good taste".
  - **Own profile:** the current weekly snapshot, starting from TASTE.md.
- Predictions cannot be edited after recording. One pick per decision.
- A hit means the predicted choice equals <OWNER>'s original recorded pick. "None of these" is a valid choice and can be predicted.
- If <OWNER> combines options, picks something else, or rewrites the choices, record `other`. Predictors cannot predict `other`, so it counts as a miss for all three.
- Mark decisions where <OWNER> brought new information (`--new-info`), but still include them in the main score.
- A later reversal is recorded separately. The main score keeps the original pick.
- The final score uses the first 60 recorded picks across all Bots, in the order the picks were appended. Later picks do not change the verdict. Decisions not answered are not scored.
- Hit rate = hits / 60, the same for each of the three predictors.
- Before 60 picks, the score command reports only counts, so interim results do not influence the test.

## Example bars at 60 picks

- **Pass:** <OWNER>'s own profile is at least **15 percentage points** above no profile (at least 9 more hits out of 60), **and** at least **10 percentage points** above the generic profile (at least 6 more hits out of 60). Both are required.
- **Stop:** <OWNER>'s own profile is no more than **5 percentage points** above no profile (3 or fewer more hits out of 60), **or** it fails to beat the generic profile (equal or fewer hits).
- **In between:** anything else. This is not a pass.

## Missing logs

Count all eligible decision cards across all Bots against ledger entries. If fewer than 80% were logged before <OWNER> picked, the test is **incomplete**, not failed. At the final score, supply the total number of eligible decision cards with `--cards`. Without that number, the script marks coverage as unknown and the verdict incomplete. Coverage counts the decisions logged from the start of the test through the 60th recorded pick. Bots record missed cards with `pick-ledger missed`.

## Learning and later stages

- Freeze the personal profile each week so it is only tested on later picks.
- Once a week, propose at most three rule changes. Each needs a scope, evidence from at least two separate picks, and <OWNER>'s approval before use.
- Stage 1 is a measurement. Keep asking <OWNER> as before until Stage 1 passes.
- After a pass, a later stage can compare work with the profile on and off.
- Only after a Stage 1 pass, and only for easy-to-undo choices: in an area with enough decisions and a high own-profile hit rate, a Bot may act and say what it assumed. One objection returns that area to asking. This never overrides the rulebook's requirements to ask <OWNER>.
- Someone other than the Bot that ran the test judges the result. The script does the counting.

## Privacy

Log only the decision, options, predictions, <OWNER>'s pick and the words they gave about that pick. Do not log keystrokes, audio, private messages or secrets.
