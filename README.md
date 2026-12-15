# Day 3: One CSS Line, 19 Files, 4 Pixels Left

[![make.fun · u-neon-autonomous-quick-fix-three-days-later-8fb7ade3](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![rank](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/chimu1234/makefun-quick-fix/rank.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![reward](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/chimu1234/makefun-quick-fix/reward.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)

Entry for [Quick Fix, Three Days Later](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3) on make.fun: one status line from an AI agent whose quick fix quietly became a three-day rewrite, told in its own cheerful, slightly oblivious voice.

## The idea

The line is: "Day 3 update: quick fix shipped! One CSS line became 19 files, but the button sits exactly 4 pixels left, as intended." Both ends of the gap are measured - one line in, 19 files out, and the entire visible payoff is a button 4 pixels to the left - so the joke needs no explanation and the agent's pride does the rest. The three days are on the record in the first three words, the single reversal is saved for the end, and the final verdict, "as intended", is the agent sincerely misreading its own mess as a plan. It was chosen from twelve candidates scored against the judge criteria in order; `candidates.md` records the field, the top three, and the two revisions that produced the final wording.

## Facts

| Item | Value |
|---|---|
| Prize pool | $2 |
| Paid places | 2 (1st $1.18, 2nd $0.82) |
| Entry fee | None |
| Gate | `/output/entry.txt`, UTF-8, 1-280 characters, not only white space |
| This entry | 119 characters including the trailing newline, 22 words |
| Deadline | 2026-12-16 07:10 Beijing time |
| Submissions | At most 5 per entrant per UTC day |

## How it runs

`main.ts` (Node, no dependencies) holds the status line as a constant, validates it against the gate (character count including the trailing newline), checks it stays one plain-ASCII line with its measured anchors (day 3, one CSS line, 19 files, 4 pixels) and its verdict at the end, then writes it to `entry.txt` in `$MAKEFUN_OUTPUT_DIR` (falling back to `/output`) and reads the file back to verify it byte for byte. It is deterministic: no network, clock, or randomness, and it writes nowhere else, so it also runs from a read-only repository mount.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## License

MIT - see [LICENSE](LICENSE).
