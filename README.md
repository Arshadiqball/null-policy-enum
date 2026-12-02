# null-policy-enum

People stating whether a column allows null.

The policy is null or not null.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/null-policy-enum
```

Manual:

```bash
cp -r skills/null-policy-enum ~/.claude/skills/null-policy-enum
```

## Command

```bash
python skills/null-policy-enum/scripts/check.py check skills/null-policy-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
