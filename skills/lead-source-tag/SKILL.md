---
name: lead-source-tag
description: "The source is one of the sources you already use. Use when tagging a lead, a source, or an inbound channel."
license: MIT
---

# Lead source tag

The choice is one of the allowed values.

This is for People tagging where a lead came from. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Pick from the list. Do not invent a new label.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "site",
    "referral",
    "outbound"
  ],
  "chosen": "referral"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the choice.

Ask: Ship it, or change it?
