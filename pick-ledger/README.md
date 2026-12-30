# Pick ledger

Read [PROTOCOL.md](PROTOCOL.md) first.

- Data: `pick-ledger/data/` (ignored by git), or set `PICK_LEDGER_DIR`.
- The ledger is append-only. A guess, its later pick, and any reversal are separate timestamped lines joined by an id.
- Do not create fake entries in the live ledger. Tests use a temporary `PICK_LEDGER_DIR`.

## Commands

```sh
bin/pick-ledger init
```

Ask three fresh, independent predictors, each given only the question, the options and its own profile. Save their predictions **before** showing <OWNER> the options:

```sh
bin/pick-ledger guess --bot Design --area layout --question "Which layout?" \
  --option "Quiet" --option "Bold" --recommend B \
  --none B:0.5 --generic B:0.6 --own A:0.7 --isolated yes
```

Options are labeled A, B and C in the order given. Use `none` for "none of these". Confidence is from 0 to 1. The command prints only the decision id. Keep that id with your message or question card.

```sh
bin/pick-ledger pending --bot Design
bin/pick-ledger pick p-1234abcd --choice A --words "too heavy"
bin/pick-ledger reverse p-1234abcd --note "changed their mind after seeing it"
bin/pick-ledger missed --bot Design --area layout --reason "Forgot to log before sending"
bin/pick-ledger score
bin/pick-ledger score --cards 70
```

`--cards` is the total number of eligible decision cards from all Bots, from the start of the test until the 60th pick was recorded, including cards still unanswered at that moment and cards never logged. Coverage is the decisions logged in that window divided by `--cards`. Without `--cards`, or below 80%, the verdict is incomplete. A `--cards` smaller than the decisions recorded in the window is rejected. If <OWNER> adds new information, add `--new-info` to `pick`. If they combine options or choose something not offered, use `--choice other` with their words.

## Weekly learning

Once a week, Ops reads the new entries and proposes at most three rules, each supported by at least two picks. Record <OWNER>'s approval of a rule before using it, and make the new profile snapshot from the previous snapshot plus approved changes.
