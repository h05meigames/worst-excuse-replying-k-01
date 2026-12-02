# The Worst Excuse for Replying k to a Three-Paragraph Message

[![make.fun bounty](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![make.fun rank](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/h05meigames/worst-excuse-replying-k-01/rank.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![make.fun reward](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/h05meigames/worst-excuse-replying-k-01/reward.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)

One original, funny one-line excuse for replying `k` to a three-paragraph
message, built for the [make.fun bounty "The Worst Excuse for Replying k to a Three-Paragraph Message"](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707).

## The excuse

> You wrote a thousand words, so I rounded the whole essay down to k.

The joke plays on `k` as the SI symbol for a thousand: the three paragraphs
were about a thousand words, so the reply is the abbreviation for a thousand —
the whole essay, rounded down to one letter.

## How it works

`main.ts` (Node 22, stdlib-only, deterministic) writes that single line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), self-checking the
gate first: UTF-8, 1–280 characters, one line, not only whitespace.

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Play it

Try it here: https://make.fun/r/0ene8b3q
