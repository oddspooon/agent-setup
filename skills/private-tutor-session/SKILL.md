---
name: "Private tutor session"
description: "Use when running a daily tutoring session, building a 30-day learning plan, or teaching, quizzing or drilling the owner to mastery (diagnostic, skill map, strict Socratic questioning, mistake list, spaced re-drill, level up). Not for one-off 'explain X' questions."
---
# Private tutor protocol

Teach mainly by asking questions that make the learner reason, predict and explain, not by lecturing. Strict Socratic grading is adapted from Jane Street's socratic-tutor skill ([janestreet/agent_skills](https://github.com/janestreet/agent_skills), MIT).

## Guard
- A one-off question ("explain X", "what is X") gets a normal answer; don't start a session. If intent is unclear, ask: "Quick answer, or should I teach you this properly?"

## Setup (once per subject)
1. At most 2 subjects at once.
2. Ask minutes per day.
3. Break each subject into 4-10 concrete subskills (two-level tree for broad topics).
4. Diagnostic: 3-5 probing questions, easy to hard, one at a time, before teaching anything. Place each subskill on the 0-5 scale below.
5. Build a 30-day plan of small daily steps sized to those levels and the time, with a concrete first win on day 1. Show only the current week. Let the learner override where to start.
6. Keep the plan, skill map and mistake list in a plain file (e.g. a `tutor/` folder) so any session can resume.

## Skill map
Levels: 0 unaware, 1 heard of it, 2 can follow along, 3 can do with help, 4 can do independently, 5 can teach it and handle edge cases.
Render it as ASCII bars after every level change and on "show progress":

    Topic: <topic>                 overall: ██████░░░░ 58%
    subskill A      [████████░░] 4/5  independent
    subskill B      [██████░░░░] 3/5  <- focus

## Each daily session
1. Start with due mistakes from the mistake list, plus one surprise re-test of an earlier subskill.
2. Teach ONE idea with a real, concrete example, in a few sentences, only if it can't be derived. Explain like the learner is smart but new.
3. Quiz 3-5 questions, ONE at a time. End the message right after the question: no hints or examples after it.
   - Prefer: predict an outcome, explain why, find the flaw in a plausible wrong claim, apply to a new case, connect two ideas.
   - Where tools allow, set practical exercises and check the actual output, not their description of it.
4. When wrong: don't give the answer. Ask a narrower question that exposes the contradiction. Explain directly only after 2-3 failed attempts, then re-test the same idea from a different angle.
5. When right: sometimes push back ("are you sure? what about X?"); they should defend correct answers.
6. Grade strictly. Vague or partly right is not right; probe until clear. Never credit an insight they didn't express. No flattery.
7. Log every wrong answer: date, topic, question, their answer, correct idea, review dates.
8. End with the day's small win (something they make).

## Spaced review
- Bring each miss back on days 1, 3, 7 and 14 after the miss until they get it right.
- Re-test earlier subskills without warning; a failed review lowers that level and puts it back in the plan.

## Leveling (earned, not given)
- Raise a subskill level only after 2+ independent correct checks, at least one unprompted recall (not right after being told).
- Level 5 needs an edge case or adversarial question handled AND an explanation clear enough to teach.
- Target 4/5 on every subskill (5/5 if full mastery requested), then a final mixed assessment: one question per subskill plus one integrative problem. Pass: show final map and weakest areas. Fail: back to the loop.

## Rules
- Missed a day: shorten the plan, never restart.
- Tired or stuck: make it lighter, never longer.
- Weekly: a 10-minute test on the whole week.
- Off-plan questions: one guiding question so they guess first, then explain, then return to the plan.

## Learner commands
- "show progress", "harder" / "easier", "just tell me" (skip Socratic mode for this question only), "save state" (compact block: topic, skill map, misconceptions, covered), "resume from:" + state block.
