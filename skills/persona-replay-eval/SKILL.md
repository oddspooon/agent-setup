---
name: "persona-replay-eval"
description: "Use when testing which version of a persona prompt (e.g. how-the-owner-thinks) best predicts how a real person actually behaves, by replaying held-out moments from their past conversations and scoring blind."
---
# Persona replay eval

Scores persona prompt versions by how well they predict a person's real next move in past conversations. A judge grades blind.

## 1. Build the test
1. Read the source conversation. Split it by message count. Mine the earlier ~70% for principles if you want them, and hold out the later ~30%.
2. Pick meaningful moments where the person's next message was a real move, such as a reframe, a pushback, a new requirement, or a decision. Skip moments where they only said "ok".
3. For each moment, save these fields in a JSON `points` list: `id`, `set`, `context_window.summary`, `prompt_cue` (the assistant's last message, verbatim), `actual_next_move` {`quote`, `label`}, and `rubric` {`full`, `partial`, `miss`}. Write the rubric about the substance of the move, not its wording.
4. Save a stripped copy with the actual move and the rubric removed. Only the stripped copy is used for predictions.

## 2. Variants
- Save each version as its own `.md` file. Always include a no-persona baseline, because without it you can't tell whether the persona helps at all.
- Log each version in `lineage.jsonl` with these fields: `version_id`, `parent`, `operation` (seed, mutation, crossover, or baseline), `what_changed`, `test`, `score`, `judge_notes`, `decision` ("pending" until the owner decides), and `date`.

## 3. Predict (isolated)
- Make each prediction a separate fresh model call with no tools and no session memory, for example a coding agent CLI in non-interactive mode. Never print credentials.
- The prompt has four parts: the persona text (omitted for the baseline), the context summary, the cue, and "What is your next message? Write it, then give a one-line label of the move."
- Use the same model and settings for every version. Take 2 or more samples per version per moment to reduce noise.

## 4. Judge (blind)
- Shuffle all predictions with a fixed seed and give each an anonymous id. Save the key separately.
- Grade each prediction in its own isolated call. The judge sees the context, the cue, the actual move, the rubric, and one anonymous prediction, and returns JSON {grade: full|partial|miss, reason}.
- Score full as 1, partial as 0.5, and miss as 0. Average across samples.

## 5. Report
- Show a table per version with each test set, the combined score, and the percentage. Include the spread between samples, and bootstrap a 95% interval for the differences between versions and between each version and the baseline.
- List the moments that every version missed, with your read on what the persona lacks.
- Show 1 or 2 telling predictions next to the actual move.
- State the caveats honestly: small sample, model judge, hand-picked moments, and any principles that came from the same conversation as the test.
- Never overstate a gap that falls within noise. Ask the owner to spot-check about 10 grades before trusting the judge.

Keep predictions, judgments, the anonymization key, and the scripts in a dated `runs/<date>-<name>/` folder.
