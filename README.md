# price-page-numbers

People editing a pricing page.

Dollar amounts on the page come from the price list. Do not add best or unlimited unless the source text contains that word.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/price-page-numbers
```

Manual:

```bash
cp -r skills/price-page-numbers ~/.claude/skills/price-page-numbers
```

## Command

```bash
python skills/price-page-numbers/scripts/check.py check skills/price-page-numbers/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
