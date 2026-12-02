# day-plan-times

Travelers ordering one day.

Stop times increase. Titles stay unique.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/day-plan-times
```

Manual:

```bash
cp -r skills/day-plan-times ~/.claude/skills/day-plan-times
```

## Command

```bash
python skills/day-plan-times/scripts/check.py check skills/day-plan-times/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
