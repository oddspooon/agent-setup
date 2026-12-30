# Bot profiles: generated from one source

Every Bot's profile description is built from this folder by [`bin/build-profiles`](../bin/build-profiles). Edit the source here, never a live profile by hand, so shared rules stay the same for every Bot.

| File | What it holds |
|---|---|
| `roles/<bot>.md` | That Bot's own role text |
| `shared.md` | The always-on directives, the same for every Bot: reply format, read TASTE.md and log agree/override lines, sign-off, draft first, defer on direction |
| `triggers.md` | One line per situational rule: "Before <moment>, read <path>, <section>." Paths are relative to the repository root |
| `bots.json` | Per Bot: name, optional `skip_triggers` (exact lines from triggers.md that cannot apply to it), optional `extra` (Bot-only lines) |
| `baseline.json` | Optional. Longest profile description you accept as a baseline (chars, words); an output may be at most 25% longer |
| `out/<bot>.txt` | The generated description, ready to paste into that Bot's profile |

Each output is: role text, a blank line, the shared directives, a blank line, the trigger lines, then any extra lines.

Name role files by a short slug (as here) or by the Bot's id in your agent platform, whichever you can match to the live profile.

## Change a rule
1. Change the rule in its home file (RULEBOOK.md, rulebook/*.md, setup/SETUP.md).
2. If it is always-on, update `shared.md`. If it is situational, add or edit a trigger in `triggers.md`.
3. Run `bin/build-profiles`. It fails if an output is too long, or a trigger names a file or section that does not exist.
4. Apply each `out/<bot>.txt` to that Bot's profile description.
5. Check for drift: keep a private copy of each live profile description in `profiles/live/<bot>.txt` (git-ignored; never push it to a public repo) (exported from your platform), and run `bin/build-profiles --check`. It fails while any live profile differs from its generated text, so a rule changed here but not applied is caught. Also run the check once a day on a schedule, with a fresh export of the live profiles, to catch hand edits.
