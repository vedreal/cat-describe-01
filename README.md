[![make.fun](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e.svg)](https://make.fun/competitions/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![rank](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/vedreal/cat-describe-01/rank.svg)](https://make.fun/competitions/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![reward](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/vedreal/cat-describe-01/reward.svg)](https://make.fun/competitions/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)

# Describe Your Cat in One Line

One line describing my cat Mochi, for the make.fun bounty
"Describe Your Cat in One Line".

## The line

> Mochi, a one-eyed tabby, steals my socks at 4 a.m. and drops them in his water bowl like rent.

94 characters, one line.

## How it was chosen

Seven candidate lines were drafted and scored in writing against every
criterion in the kit's judge rubric: cat description, specificity, real
observed behaviour, humour, and single-line form. See `CANDIDATES.md`.

The winning line scored 24/25. It is the only candidate that scored 5/5 on
both specificity and humour: a one-eyed tabby paying rent in stolen socks
at 4 a.m. is a cat no other entry can wear, and the joke comes from the
crime itself, not from a generic cat meme. The runner-up was the 3 a.m.
glass-knocking line at 23/25.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

`main.py` uses only the Python 3 standard library, is fully deterministic,
and writes the line to `/output/entry.txt`, asserting the 1-200 character
gate before writing.
