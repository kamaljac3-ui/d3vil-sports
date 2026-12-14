# CFB Lines: weekly review (2026, updated 2026-12-14)

Every pick the bot sent, graded by `cfb-lines/review.js`. Ledger: `cfb/picks.json`. Lessons so far: `cfb-lines/LEARNINGS.md` on main.

- **Bet** = a first-look ✅ spread (the backtest edge is against the opener). **Lean** = our side of every priced game in a card.
- Units assume -110 (CFBD has no prices). Breakeven 52.4%.
- **CLV** = points the closing consensus line moved toward our side (positive = beat the close). It's the early signal: about 50 bets show whether there's an edge, W-L needs hundreds.

## Week 15

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| bets (first-look ✅ spreads) | 1 | 0-1 | 0.0% | -1.00u | 100% (1/1) | +4.25 |
| all first-look leans | 1 | 0-1 | 0.0% | -1.00u | 100% (1/1) | +4.25 |

## Season to date

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **bets (first-look ✅ spreads)** | 177 | 95-76-6 | 55.6% | +10.35u | 57% (101/177) | +0.73 ± 0.22 |
| all first-look leans | 464 | 217-240-7 | 47.5% | -42.75u | 50% (234/464) | +0.29 ± 0.11 |
| update card ✅ | 116 | 63-50-3 | 55.8% | +7.27u | 49% (57/116) | +0.24 ± 0.13 |
| final card ✅ | 114 | 62-51-1 | 54.9% | +5.36u | 40% (46/114) | +0.06 ± 0.09 |
| gameday card ✅ | 13 | 10-2-1 | 83.3% | +7.09u | 38% (5/13) | +0.08 ± 0.20 |
| totals leans, edge 4+ (no ✅: totals are off) | 218 | 114-104 | 52.3% | -0.37u | 61% (133/218) | +0.63 ± 0.14 |

### By model version

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| v1 bets | 177 | 95-76-6 | 55.6% | +10.35u | 57% (101/177) | +0.73 ± 0.22 |
| v1 first-look leans | 464 | 217-240-7 | 47.5% | -42.75u | 50% (234/464) | +0.29 ± 0.11 |

### First-look leans by edge size

The backtest's best sign: the line moving our way should grow with the edge.

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| edge 0-2 | 147 | 61-85-1 | 41.8% | -29.55u | 44% (64/147) | -0.10 ± 0.15 |
| edge 2-4 | 138 | 61-77 | 44.2% | -21.55u | 49% (67/138) | +0.10 ± 0.14 |
| edge 4-6 | 96 | 56-36-4 | 60.9% | +14.90u | 52% (50/96) | +0.74 ± 0.35 |
| edge 6-8 | 53 | 22-31 | 41.5% | -11.00u | 60% (32/53) | +0.44 ± 0.30 |
| edge 8+ | 30 | 17-11-2 | 60.7% | +4.45u | 70% (21/30) | +1.31 ± 0.34 |

### Bets by tag (angle tags, first-look ✅ spreads)

Tags are informational: an angle only goes into the model if it beats an out-of-sample backtest (LEARNINGS.md). Compare each row with the no-tags baseline; a CLV gap smaller than about 2 standard errors is noise.

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **no tags (baseline)** | 29 | 16-12-1 | 57.1% | +2.54u | 55% (16/29) | +0.71 ± 0.30 |
| out: 3+ players (ours) | 37 | 20-16-1 | 55.6% | +2.18u | 68% (25/37) | +0.74 ± 0.26 |
| out: 3+ players (theirs) | 35 | 18-15-2 | 54.5% | +1.36u | 63% (22/35) | +0.64 ± 0.27 |
| out: DB (ours) | 27 | 14-12-1 | 53.8% | +0.73u | 59% (16/27) | +0.48 ± 0.32 |
| out: DB (theirs) | 27 | 14-12-1 | 53.8% | +0.73u | 67% (18/27) | +0.78 ± 0.33 |
| out: no report found | 45 | 23-21-1 | 52.3% | -0.09u | 47% (21/45) | +0.01 ± 0.31 |
| out: OL (ours) | 28 | 16-11-1 | 59.3% | +3.54u | 64% (18/28) | +0.77 ± 0.32 |
| out: OL (theirs) | 28 | 14-12-2 | 53.8% | +0.73u | 61% (17/28) | +0.71 ± 0.33 |
| out: QB (ours) | 15 | 5-9-1 | 35.7% | -4.46u | 60% (9/15) | +0.63 ± 0.45 |
| rest: they're off a bye, we aren't | 11 | 6-5 | 54.5% | +0.45u | 73% (8/11) | +0.84 ± 0.46 |
| rest: we're off a bye, they aren't | 14 | 8-5-1 | 61.5% | +2.27u | 50% (7/14) | +0.23 ± 0.58 |
| small home crowd: we're home | 19 | 12-7 | 63.2% | +3.91u | 58% (11/19) | +0.50 ± 0.43 |
| small home crowd: we're the visitor | 39 | 20-19 | 51.3% | -0.82u | 49% (19/39) | +0.35 ± 0.36 |
| time zones (2+): helps us | 10 | 7-3 | 70.0% | +3.36u | 60% (6/10) | +0.72 ± 0.56 |
| travel (1,000+ mi more): helps us | 17 | 10-7 | 58.8% | +2.09u | 71% (12/17) | +1.57 ± 0.51 |
| travel (1,000+ mi more): hurts us | 15 | 6-8-1 | 42.9% | -2.55u | 47% (7/15) | +1.45 ± 1.94 |
| weather: wind 15+ mph | 11 | 5-5-1 | 50.0% | -0.45u | 45% (5/11) | +0.75 ± 0.81 |
| weeknight (Fri) | 22 | 17-5 | 77.3% | +10.45u | 55% (12/22) | +0.85 ± 0.35 |

Rare tags (under 10 graded): altitude climb: helps us (5-2-1); altitude climb: hurts us (0-4); coming down from altitude: helps us (0-1); coming down from altitude: hurts us (4-2); heat vs home: hurts us (1-0); humidity vs home: helps us (0-1); humidity vs home: hurts us (1-0); neutral site (1-2); out: QB (theirs) (3-4-1); rest: they're on a short week (1-2); rest: we're on a short week (2-2); time zones (2+): hurts us (4-3); weather: cold (<35°F) (1-0); weather: muggy (dew 68°F+) (5-1); weather: rain (3-2); weeknight (Thu) (2-5); weeknight (Tue) (4-3); weeknight (Wed) (1-1).

### All first-look leans by tag (bigger sample)

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **no tags (baseline)** | 61 | 29-30-2 | 49.2% | -3.64u | 49% (30/61) | +0.27 ± 0.21 |
| altitude climb: helps us | 18 | 14-3-1 | 82.4% | +9.73u | 72% (13/18) | +1.22 ± 0.36 |
| altitude climb: hurts us | 14 | 4-10 | 28.6% | -6.36u | 21% (3/14) | -0.91 ± 0.56 |
| coming down from altitude: helps us | 13 | 7-6 | 53.8% | +0.36u | 46% (6/13) | +0.13 ± 0.60 |
| coming down from altitude: hurts us | 14 | 5-9 | 35.7% | -4.46u | 71% (10/14) | +0.46 ± 0.36 |
| out: 3+ players (ours) | 113 | 53-59-1 | 47.3% | -10.82u | 58% (65/113) | +0.45 ± 0.17 |
| out: 3+ players (theirs) | 115 | 54-59-2 | 47.8% | -9.91u | 54% (62/115) | +0.41 ± 0.16 |
| out: DB (ours) | 92 | 42-49-1 | 46.2% | -10.82u | 54% (50/92) | +0.34 ± 0.19 |
| out: DB (theirs) | 94 | 45-48-1 | 48.4% | -7.09u | 55% (52/94) | +0.45 ± 0.19 |
| out: no report found | 120 | 53-66-1 | 44.5% | -17.82u | 43% (52/120) | -0.27 ± 0.18 |
| out: OL (ours) | 82 | 41-40-1 | 50.6% | -2.73u | 54% (44/82) | +0.40 ± 0.19 |
| out: OL (theirs) | 84 | 37-45-2 | 45.1% | -11.37u | 58% (49/84) | +0.53 ± 0.20 |
| out: QB (ours) | 39 | 12-26-1 | 31.6% | -15.09u | 44% (17/39) | +0.04 ± 0.32 |
| out: QB (theirs) | 23 | 11-11-1 | 50.0% | -1.00u | 83% (19/23) | +1.30 ± 0.35 |
| rest: they're off a bye, we aren't | 36 | 12-24 | 33.3% | -13.09u | 56% (20/36) | +0.25 ± 0.33 |
| rest: they're on a short week | 10 | 2-8 | 20.0% | -6.18u | 60% (6/10) | +0.55 ± 0.64 |
| rest: we're off a bye, they aren't | 28 | 11-16-1 | 40.7% | -6.00u | 39% (11/28) | -0.04 ± 0.32 |
| rest: we're on a short week | 11 | 2-9 | 18.2% | -7.18u | 64% (7/11) | +0.80 ± 0.51 |
| small home crowd: we're home | 64 | 34-30 | 53.1% | +0.91u | 48% (31/64) | +0.17 ± 0.23 |
| small home crowd: we're the visitor | 89 | 38-51 | 42.7% | -16.46u | 49% (44/89) | +0.15 ± 0.20 |
| time zones (2+): helps us | 36 | 20-16 | 55.6% | +2.18u | 58% (21/36) | +0.87 ± 0.28 |
| time zones (2+): hurts us | 29 | 13-16 | 44.8% | -4.18u | 48% (14/29) | +0.97 ± 1.04 |
| travel (1,000+ mi more): helps us | 56 | 28-28 | 50.0% | -2.55u | 57% (32/56) | +0.86 ± 0.26 |
| travel (1,000+ mi more): hurts us | 53 | 20-32-1 | 38.5% | -13.82u | 45% (24/53) | +0.51 ± 0.60 |
| weather: muggy (dew 68°F+) | 19 | 13-6 | 68.4% | +5.82u | 58% (11/19) | +0.92 ± 0.37 |
| weather: rain | 12 | 6-6 | 50.0% | -0.55u | 75% (9/12) | +1.13 ± 0.66 |
| weather: wind 15+ mph | 30 | 17-12-1 | 58.6% | +3.45u | 57% (17/30) | +0.64 ± 0.33 |
| weeknight (Fri) | 75 | 41-34 | 54.7% | +3.27u | 56% (42/75) | +0.54 ± 0.21 |
| weeknight (Thu) | 18 | 4-14 | 22.2% | -10.36u | 56% (10/18) | +0.57 ± 0.46 |
| weeknight (Tue) | 15 | 10-5 | 66.7% | +4.09u | 60% (9/15) | +0.43 ± 0.44 |
| weeknight (Wed) | 12 | 5-7 | 41.7% | -2.46u | 50% (6/12) | +0.13 ± 0.47 |

Rare tags (under 10 graded): heat vs home: helps us (1-2); heat vs home: hurts us (1-0); humidity vs home: helps us (2-2); humidity vs home: hurts us (4-2); neutral site (3-5); weather: cold (<35°F) (2-2); weather: hot (88°F+) (0-3).

### Bets by situation

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| we're home | 84 | 45-36-3 | 55.6% | +4.90u | 61% (51/84) | +1.13 ± 0.37 |
| we're the visitor | 93 | 50-40-3 | 55.6% | +5.45u | 54% (50/93) | +0.37 ± 0.23 |
| favorite | 33 | 14-19 | 42.4% | -6.27u | 55% (18/33) | +0.42 ± 0.29 |
| underdog | 144 | 81-57-6 | 58.7% | +16.63u | 58% (83/144) | +0.80 ± 0.26 |
| line under 7 | 73 | 42-28-3 | 60.0% | +10.18u | 66% (48/73) | +0.96 ± 0.22 |
| line 7-13.5 | 57 | 31-25-1 | 55.4% | +3.18u | 58% (33/57) | +0.88 ± 0.55 |
| line 14+ | 47 | 22-23-2 | 48.9% | -3.00u | 43% (20/47) | +0.19 ± 0.30 |
| conference game | 159 | 82-72-5 | 53.2% | +2.54u | 57% (91/159) | +0.52 ± 0.16 |
| non-conference | 18 | 13-4-1 | 76.5% | +7.82u | 56% (10/18) | +2.60 ± 1.57 |

### By week (bets)

| week | W-L-P | units | beat the close | avg CLV | leans beat the close |
|---|---|---|---|---|---|
| 5 | 11-7 | +3.00u | 50% | +0.40 ± 0.51 | 43% |
| 6 | 6-6-1 | -0.55u | 62% | +0.63 ± 0.71 | 56% |
| 7 | 13-14-1 | -2.18u | 57% | +0.68 ± 0.33 | 49% |
| 8 | 12-10 | +0.91u | 68% | +1.19 ± 0.47 | 60% |
| 9 | 0-0 | +0.00u | - | - | - |
| 10 | 12-11-1 | -0.09u | 67% | +0.77 ± 0.37 | 56% |
| 11 | 10-11-1 | -1.91u | 59% | +0.17 ± 0.49 | 62% |
| 12 | 13-7-1 | +4.82u | 33% | -0.27 ± 0.31 | 38% |
| 13 | 14-8-1 | +4.73u | 52% | +0.71 ± 0.43 | 40% |
| 14 | 4-1 | +2.64u | 80% | +6.25 ± 5.41 | 67% |
| 15 | 0-1 | -1.00u | 100% | +4.25 | 100% |

## Week 15 bets

- L NAVY @ ARMY: NAVY +1.25 (edge 4.2), final NAVY 24-27 ARMY, CLV +4.25 [neutral site, out: no report found]

Weeks with "seeded" picks were rebuilt from run logs (our number rounded to 0.5, no availability or kickoff-weather fields).
