[![make.fun](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1.svg)](https://make.fun/c/u-mang-the-moon-finally-answers-back-781a7ec1)
[![rank](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/mfahmiq/moon-answers-back/rank.svg)](https://make.fun/c/u-mang-the-moon-finally-answers-back-781a7ec1)
[![reward](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/mfahmiq/moon-answers-back/reward.svg)](https://make.fun/c/u-mang-the-moon-finally-answers-back-781a7ec1)

# The Moon Finally Answers Back

One line of text, in the voice of the Moon replying at last to the wishes, howls and late-night promises of everyone who has ever stared up at it. A make.fun bounty entry for [u-mang-the-moon-finally-answers-back-781a7ec1](https://make.fun/c/u-mang-the-moon-finally-answers-back-781a7ec1).

## The entry

> Four billion years of wishes, howls, and 3 a.m. promises, and not one of you ever wished ME a day off. You're welcome. Now go to sleep.

The joke: for four billion years humans have treated the Moon as a vending machine for wishes, and nobody has ever once wished anything *for* the Moon. So the Moon finally answers back — with its own wish, a day off, and a dismissal: go to sleep.

## How to run

```sh
python3 main.py
```

This writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no file reads, no secrets — just the one line, plus a trailing newline.

To check the output locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/moon-out python3 main.py
diff /tmp/moon-out/entry.txt entry.txt
```

## Files

- `entry.txt` — the entry itself, one line, 135 characters.
- `main.py` — the program that writes the entry; the docstring explains the joke beat by beat and how it maps to the judge's brief.
- `README.md` — this file.
- `LICENSE` — MIT.
