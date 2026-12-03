# credit-memo

People writing a credit whose lines match the credit total.

The credit lines sum to the total.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/credit-memo
```

Manual:

```bash
cp -r skills/credit-memo ~/.claude/skills/credit-memo
```

## Command

```bash
python skills/credit-memo/scripts/check.py check skills/credit-memo/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
