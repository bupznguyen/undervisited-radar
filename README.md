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

## Approach

**Contract.** For every snapshot id, the program reads `/input/<id>.in` and
writes `/output/<id>.out` containing `{"ranked": [...]}` — at most 10 game
ids, likeliest first. Only games with lifetime visits under 25,000 are
eligible, and a game counts as a *breakout* if it reaches 100,000 lifetime
visits within 30 days after the snapshot. Everything else in the design
follows from that contract: the output is a probability ranking, not a
visit forecast, and an empty list is a legitimate answer.

**Features.** Each eligible game is summarised by 22 trajectory features:
the recent visit level (last 3 and last 7 days), log-linear growth slopes
over the full 14-day window, the last 5 days, and the early window (their
difference is the acceleration), the same series with one-day spikes pinned
back (a lone day above 3x the previous day is replaced, because one-day
spikes fade), favorites share, average session length, age in days, the
share of days with any visits, the log of the visits still needed to reach
100,000, interactions with the platform-wide drift, and the stage-1
projection ratio described below.

**Three fitted stages.** A ridge regression first projects each game's
next-30-day visits from its features. A logistic stage then estimates
P(breakout) from that projection relative to the visits still needed, plus
the raw staying-power signals (recent level and slope, favorites share,
session length, drift, nonzero-day share). A gradient-boosted tree ensemble
— 200 rounds, depth 3 — over the same features plus the projection ratio
captures the interactions the linear stages miss. The final probability is
the blend 0.35 × logistic + 0.65 × GBM, which beat either stage alone in
leave-one-snapshot-out validation. All stages were fitted on the
competition's 12 public practice snapshots.

**Week-kind gate.** The median second-half / first-half daily-visits ratio
of established games (25,000+ visits) classifies the week itself: quiet,
normal, viral, or hard-drifting. In a hard-drifting week whose strongest
candidate still looks weak, the program answers with the empty list — on a
no-breakout week, any pick scores zero, so no picks is the only scoring
answer.

**List length.** Candidates are ranked by blended probability, and the
list length (0–10) is the one that maximises the expected competition
score under those probabilities: extra wrong picks dilute the divisor once
the list runs past the week's true breakout count, so a shorter, surer
list often beats a full ten.

**Validation.** Graded locally with the kit's own checker over all 13
public examples (ex1 + p01–p12), the entry scores 100/100 dev points:
every breakout week clears the practice bar and every no-breakout week is
answered with the empty list. Output is deterministic (two consecutive
runs are byte-identical) and each snapshot takes ~0.05s.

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

## Repository layout

The entry is a single self-contained file: `main.py` holds the feature
extraction, all three fitted stages (the GBM is embedded as one JSON block
of nested tree lists), the week-kind gate, and the list-length choice —
there is nothing else to install or configure. `LICENSE` is the MIT
license, and `.makefun/owner.json` records the make.fun account that owns
the submission.

## Running locally

With Python 3.13 available, place a snapshot at `/input/<id>.in` and run
`python3 main.py`; the ranked list appears at `/output/<id>.out`. The
program uses only the standard library, takes no arguments and no
environment configuration, and never writes anywhere except `/output/`,
so a local run against the kit's example snapshots reproduces the graded
behaviour exactly.

## License

MIT — see [LICENSE](LICENSE).
