---
name: price-page-numbers
description: "Every dollar amount on the page is on the price list. Best and unlimited are banned unless the source says them. Use when writing a pricing page or a plan table."
license: MIT
---

# Price page numbers

Dollar amounts on the page come from the price list. Do not add best or unlimited unless the source text contains that word.

This is for People editing a pricing page. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the price list and the source text you may quote.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "prices": "12 and 29",
  "source": "Plans are 12 and 29 dollars a month.",
  "page": "The starter plan is $12. The team plan is $29."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the page.

Ask: Ship it, or change it?
