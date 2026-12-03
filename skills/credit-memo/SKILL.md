---
name: credit-memo
description: "The credit lines sum to the credit total. Use when writing a credit memo, a credit note, or a write-off."
license: MIT
---

# Credit memo

The credit lines sum to the total.

This is for People writing a credit whose lines match the credit total. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the credit lines and the total.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "lines": [
    {
      "name": "Returned seat",
      "amount": 20
    },
    {
      "name": "Tax",
      "amount": 2
    }
  ],
  "total": 22
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total.

Ask: Ship it, or change it?
