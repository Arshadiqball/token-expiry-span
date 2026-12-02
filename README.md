# token-expiry-span

People recording a token's start and end.

The end date is after the start date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/token-expiry-span
```

Manual:

```bash
cp -r skills/token-expiry-span ~/.claude/skills/token-expiry-span
```

## Command

```bash
python skills/token-expiry-span/scripts/check.py check skills/token-expiry-span/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
