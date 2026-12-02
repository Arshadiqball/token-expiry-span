---
name: token-expiry-span
description: "Checks that a token end date is after the start date. Use when writing a token rotation note."
license: MIT
---

# Token window

The end date is after the start date, and both dates are in the note.

This is for People recording a token's start and end. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-04-01",
  "end": "2026-04-15",
  "note": "Token runs 2026-04-01 through 2026-04-15."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
