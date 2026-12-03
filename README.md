# lead-source-tag

People tagging where a lead came from.

The choice is one of the allowed values.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/lead-source-tag
```

Manual:

```bash
cp -r skills/lead-source-tag ~/.claude/skills/lead-source-tag
```

## Command

```bash
python skills/lead-source-tag/scripts/check.py check skills/lead-source-tag/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
