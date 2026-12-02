# sample-no-live-key

People writing an example that must not contain a live key.

The sample uses the example token. It does not contain sk-.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sample-no-live-key
```

Manual:

```bash
cp -r skills/sample-no-live-key ~/.claude/skills/sample-no-live-key
```

## Command

```bash
python skills/sample-no-live-key/scripts/check.py check skills/sample-no-live-key/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
