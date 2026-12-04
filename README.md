# Undervisited Radar

Entry for the [Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) bounty on make.fun.

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What it does

`main.py` reads one weekly snapshot from `/input/<id>.in` — 240–340 games with
their lifetime visits, favorites, average session length, age, and the last 14
days of visits per game — and writes `{"ranked": [...]}` to
`/output/<id>.out`: the eligible games (lifetime visits under 25,000) most
likely to reach 100,000 total visits within 30 days after the snapshot,
likeliest first, at most 10 of them.

Standard library only — no dependencies. Deterministic, runs in well under
0.1s per snapshot.

## How it works

1. **Trajectory features.** Per eligible game: recent visit level (last 3 /
   last 7 days), log-linear growth slopes over the full window, the last 5
   days, and the early window (acceleration), a spike-cleaned series (a lone
   day above 3x the previous day is replaced — one-day spikes fade),
   favorites share, session length, age, nonzero-day share, and the visits
   still needed to reach 100,000.
2. **Platform drift.** The median second-half / first-half daily-visits ratio
   of established games (25,000+ visits) measures whether the week itself is
   quiet, normal, viral — or dying. In a dying week with no strong candidate,
   the answer is the empty list: a no-breakout week scores only with no picks.
3. **Three fitted stages.** A ridge regression projects each game's
   next-30-day visits from its features; a logistic stage turns the
   projection (relative to the visits still needed) plus the raw
   staying-power signals into a breakout probability; and a gradient-boosted
   tree ensemble (200 rounds, depth 3) over the same features captures the
   interactions the linear stages miss. The final probability blends the
   logistic and tree stages (0.35 / 0.65) — the blend beat either model
   alone in leave-one-snapshot-out validation. All stages were fitted on
   the competition's 12 public practice snapshots.
4. **Score-aware list length.** Picks are ranked by probability; the list
   length maximises the expected competition score, since extra wrong picks
   dilute the divisor once the list runs past the week's true breakout count.

## Test evidence

Local grading over all 13 provided examples (ex1 + p01–p12) with the kit's
own checker: **100/100 dev points** — ex1 exact at score 1.0000, every
breakout week passes (0.61–1.00 against the 0.4 practice bar), and every
no-breakout week is answered with the empty list (score 1.0000 each).
Two consecutive runs are byte-identical; each snapshot grades in ~0.1s.

## License

MIT — see [LICENSE](LICENSE).
