# CFB Lines: weekly review (2026, updated 2026-11-30)

Every pick the bot sent, graded by `cfb-lines/review.js`. Ledger: `cfb/picks.json`. Lessons so far: `cfb-lines/LEARNINGS.md` on main.

- **Bet** = a first-look ✅ spread (the backtest edge is against the opener). **Lean** = our side of every priced game in a card.
- Units assume -110 (CFBD has no prices). Breakeven 52.4%.
- **CLV** = points the closing consensus line moved toward our side (positive = beat the close). It's the early signal: about 50 bets show whether there's an edge, W-L needs hundreds.

## Week 13

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| bets (first-look ✅ spreads) | 23 | 14-8-1 | 63.6% | +4.73u | 52% (12/23) | +0.71 ± 0.43 |
| all first-look leans | 68 | 34-33-1 | 50.7% | -2.09u | 40% (27/68) | -0.03 ± 0.24 |
| update card ✅ | 27 | 15-11-1 | 57.7% | +2.64u | 52% (14/27) | +0.33 ± 0.24 |
| final card ✅ | 26 | 14-11-1 | 56.0% | +1.73u | 38% (10/26) | -0.13 ± 0.18 |
| gameday card ✅ | 3 | 1-1-1 | 50.0% | -0.09u | 0% (0/3) | -0.33 ± 0.17 |

## Season to date

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **bets (first-look ✅ spreads)** | 171 | 91-74-6 | 55.2% | +8.72u | 56% (96/171) | +0.55 ± 0.15 |
| all first-look leans | 454 | 211-236-7 | 47.2% | -44.20u | 50% (227/454) | +0.21 ± 0.09 |
| update card ✅ | 111 | 59-49-3 | 54.6% | +4.63u | 49% (54/111) | +0.22 ± 0.13 |
| final card ✅ | 110 | 59-50-1 | 54.1% | +3.63u | 41% (45/110) | +0.06 ± 0.10 |
| gameday card ✅ | 13 | 10-2-1 | 83.3% | +7.09u | 38% (5/13) | +0.08 ± 0.20 |
| totals leans, edge 4+ (no ✅: totals are off) | 214 | 112-102 | 52.3% | -0.19u | 61% (131/214) | +0.62 ± 0.14 |

### By model version

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| v1 bets | 171 | 91-74-6 | 55.2% | +8.72u | 56% (96/171) | +0.55 ± 0.15 |
| v1 first-look leans | 454 | 211-236-7 | 47.2% | -44.20u | 50% (227/454) | +0.21 ± 0.09 |

### First-look leans by edge size

The backtest's best sign: the line moving our way should grow with the edge.

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| edge 0-2 | 144 | 59-84-1 | 41.3% | -30.37u | 44% (63/144) | -0.10 ± 0.16 |
| edge 2-4 | 137 | 61-76 | 44.5% | -20.55u | 48% (66/137) | +0.09 ± 0.15 |
| edge 4-6 | 91 | 53-34-4 | 60.9% | +14.18u | 51% (46/91) | +0.43 ± 0.20 |
| edge 6-8 | 53 | 22-31 | 41.5% | -11.00u | 60% (32/53) | +0.44 ± 0.30 |
| edge 8+ | 29 | 16-11-2 | 59.3% | +3.54u | 69% (20/29) | +1.25 ± 0.35 |

### Bets by tag (angle tags, first-look ✅ spreads)

Tags are informational: an angle only goes into the model if it beats an out-of-sample backtest (LEARNINGS.md). Compare each row with the no-tags baseline; a CLV gap smaller than about 2 standard errors is noise.

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **no tags (baseline)** | 28 | 15-12-1 | 55.6% | +1.64u | 54% (15/28) | +0.63 ± 0.30 |
| out: 3+ players (ours) | 37 | 20-16-1 | 55.6% | +2.18u | 68% (25/37) | +0.74 ± 0.26 |
| out: 3+ players (theirs) | 35 | 18-15-2 | 54.5% | +1.36u | 63% (22/35) | +0.64 ± 0.27 |
| out: DB (ours) | 27 | 14-12-1 | 53.8% | +0.73u | 59% (16/27) | +0.48 ± 0.32 |
| out: DB (theirs) | 27 | 14-12-1 | 53.8% | +0.73u | 67% (18/27) | +0.78 ± 0.33 |
| out: no report found | 44 | 23-20-1 | 53.5% | +0.91u | 45% (20/44) | -0.09 ± 0.30 |
| out: OL (ours) | 28 | 16-11-1 | 59.3% | +3.54u | 64% (18/28) | +0.77 ± 0.32 |
| out: OL (theirs) | 28 | 14-12-2 | 53.8% | +0.73u | 61% (17/28) | +0.71 ± 0.33 |
| out: QB (ours) | 15 | 5-9-1 | 35.7% | -4.46u | 60% (9/15) | +0.63 ± 0.45 |
| rest: they're off a bye, we aren't | 11 | 6-5 | 54.5% | +0.45u | 73% (8/11) | +0.84 ± 0.46 |
| rest: we're off a bye, they aren't | 14 | 8-5-1 | 61.5% | +2.27u | 50% (7/14) | +0.23 ± 0.58 |
| small home crowd: we're home | 19 | 12-7 | 63.2% | +3.91u | 58% (11/19) | +0.50 ± 0.43 |
| small home crowd: we're the visitor | 38 | 19-19 | 50.0% | -1.73u | 47% (18/38) | +0.34 ± 0.37 |
| time zones (2+): helps us | 10 | 7-3 | 70.0% | +3.36u | 60% (6/10) | +0.72 ± 0.56 |
| travel (1,000+ mi more): helps us | 17 | 10-7 | 58.8% | +2.09u | 71% (12/17) | +1.57 ± 0.51 |
| travel (1,000+ mi more): hurts us | 14 | 5-8-1 | 38.5% | -3.46u | 43% (6/14) | -0.43 ± 0.51 |
| weather: wind 15+ mph | 11 | 5-5-1 | 50.0% | -0.45u | 45% (5/11) | +0.75 ± 0.81 |
| weeknight (Fri) | 20 | 15-5 | 75.0% | +8.63u | 55% (11/20) | +0.95 ± 0.37 |

Rare tags (under 10 graded): altitude climb: helps us (5-2-1); altitude climb: hurts us (0-4); coming down from altitude: helps us (0-1); coming down from altitude: hurts us (4-2); heat vs home: hurts us (1-0); humidity vs home: helps us (0-1); humidity vs home: hurts us (1-0); out: QB (theirs) (3-4-1); rest: they're on a short week (1-2); rest: we're on a short week (2-2); time zones (2+): hurts us (3-3); weather: cold (<35°F) (1-0); weather: muggy (dew 68°F+) (5-1); weather: rain (3-2); weeknight (Thu) (2-5); weeknight (Tue) (4-3); weeknight (Wed) (1-1).

### All first-look leans by tag (bigger sample)

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| **no tags (baseline)** | 60 | 28-30-2 | 48.3% | -4.55u | 48% (29/60) | +0.22 ± 0.20 |
| altitude climb: helps us | 18 | 14-3-1 | 82.4% | +9.73u | 72% (13/18) | +1.22 ± 0.36 |
| altitude climb: hurts us | 14 | 4-10 | 28.6% | -6.36u | 21% (3/14) | -0.91 ± 0.56 |
| coming down from altitude: helps us | 13 | 7-6 | 53.8% | +0.36u | 46% (6/13) | +0.13 ± 0.60 |
| coming down from altitude: hurts us | 13 | 5-8 | 38.5% | -3.46u | 77% (10/13) | +0.60 ± 0.36 |
| out: 3+ players (ours) | 113 | 53-59-1 | 47.3% | -10.82u | 58% (65/113) | +0.45 ± 0.17 |
| out: 3+ players (theirs) | 115 | 54-59-2 | 47.8% | -9.91u | 54% (62/115) | +0.41 ± 0.16 |
| out: DB (ours) | 92 | 42-49-1 | 46.2% | -10.82u | 54% (50/92) | +0.34 ± 0.19 |
| out: DB (theirs) | 94 | 45-48-1 | 48.4% | -7.09u | 55% (52/94) | +0.45 ± 0.19 |
| out: no report found | 119 | 53-65-1 | 44.9% | -16.82u | 43% (51/119) | -0.31 ± 0.18 |
| out: OL (ours) | 82 | 41-40-1 | 50.6% | -2.73u | 54% (44/82) | +0.40 ± 0.19 |
| out: OL (theirs) | 84 | 37-45-2 | 45.1% | -11.37u | 58% (49/84) | +0.53 ± 0.20 |
| out: QB (ours) | 39 | 12-26-1 | 31.6% | -15.09u | 44% (17/39) | +0.04 ± 0.32 |
| out: QB (theirs) | 23 | 11-11-1 | 50.0% | -1.00u | 83% (19/23) | +1.30 ± 0.35 |
| rest: they're off a bye, we aren't | 36 | 12-24 | 33.3% | -13.09u | 56% (20/36) | +0.25 ± 0.33 |
| rest: they're on a short week | 10 | 2-8 | 20.0% | -6.18u | 60% (6/10) | +0.55 ± 0.64 |
| rest: we're off a bye, they aren't | 28 | 11-16-1 | 40.7% | -6.00u | 39% (11/28) | -0.04 ± 0.32 |
| rest: we're on a short week | 11 | 2-9 | 18.2% | -7.18u | 64% (7/11) | +0.80 ± 0.51 |
| small home crowd: we're home | 63 | 33-30 | 52.4% | -0.00u | 48% (30/63) | +0.17 ± 0.24 |
| small home crowd: we're the visitor | 88 | 37-51 | 42.0% | -17.37u | 49% (43/88) | +0.14 ± 0.21 |
| time zones (2+): helps us | 36 | 20-16 | 55.6% | +2.18u | 58% (21/36) | +0.87 ± 0.28 |
| time zones (2+): hurts us | 28 | 12-16 | 42.9% | -5.09u | 46% (13/28) | +0.02 ± 0.42 |
| travel (1,000+ mi more): helps us | 56 | 28-28 | 50.0% | -2.55u | 57% (32/56) | +0.86 ± 0.26 |
| travel (1,000+ mi more): hurts us | 52 | 19-32-1 | 37.3% | -14.73u | 44% (23/52) | -0.01 ± 0.29 |
| weather: muggy (dew 68°F+) | 18 | 12-6 | 66.7% | +4.91u | 56% (10/18) | +0.96 ± 0.39 |
| weather: rain | 12 | 6-6 | 50.0% | -0.55u | 75% (9/12) | +1.13 ± 0.66 |
| weather: wind 15+ mph | 30 | 17-12-1 | 58.6% | +3.45u | 57% (17/30) | +0.64 ± 0.33 |
| weeknight (Fri) | 71 | 38-33 | 53.5% | +1.54u | 56% (40/71) | +0.59 ± 0.21 |
| weeknight (Thu) | 18 | 4-14 | 22.2% | -10.36u | 56% (10/18) | +0.57 ± 0.46 |
| weeknight (Tue) | 15 | 10-5 | 66.7% | +4.09u | 60% (9/15) | +0.43 ± 0.44 |
| weeknight (Wed) | 12 | 5-7 | 41.7% | -2.46u | 50% (6/12) | +0.13 ± 0.47 |

Rare tags (under 10 graded): heat vs home: helps us (1-2); heat vs home: hurts us (1-0); humidity vs home: helps us (2-2); humidity vs home: hurts us (4-2); neutral site (1-1); weather: cold (<35°F) (2-2); weather: hot (88°F+) (0-3).

### Bets by situation

| | graded | W-L-P | win % | units (-110) | beat the close | avg CLV (pts) |
|---|---|---|---|---|---|---|
| we're home | 83 | 44-36-3 | 55.0% | +4.00u | 60% (50/83) | +0.81 ± 0.19 |
| we're the visitor | 88 | 47-38-3 | 55.3% | +4.72u | 52% (46/88) | +0.30 ± 0.24 |
| favorite | 32 | 14-18 | 43.8% | -5.27u | 53% (17/32) | +0.41 ± 0.30 |
| underdog | 139 | 77-56-6 | 57.9% | +13.99u | 57% (79/139) | +0.58 ± 0.18 |
| line under 7 | 72 | 42-27-3 | 60.9% | +11.18u | 65% (47/72) | +0.91 ± 0.21 |
| line 7-13.5 | 53 | 28-24-1 | 53.8% | +1.45u | 55% (29/53) | +0.34 ± 0.29 |
| line 14+ | 46 | 21-23-2 | 47.7% | -3.91u | 43% (20/46) | +0.21 ± 0.31 |
| conference game | 158 | 82-71-5 | 53.6% | +3.54u | 57% (90/158) | +0.49 ± 0.16 |
| non-conference | 13 | 9-3-1 | 75.0% | +5.18u | 46% (6/13) | +1.19 ± 0.68 |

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

## Week 13 bets

- W M-OH @ WMU: M-OH +7.5 (edge 9.2), final M-OH 28-24 WMU, CLV +3.25 [small home crowd: we're the visitor, weather: cold (<35°F), out: no report found, weeknight (Tue)]
- W MICH @ OSU: OSU -10.5 (edge 8.9), final MICH 0-45 OSU, CLV -0.25 [out: QB (ours), out: OL (ours), out: DB (ours), out: 3+ players (ours), out: OL (theirs), out: 3+ players (theirs)]
- P BOIS @ CSU: CSU +21 (edge 8.9), final BOIS 49-28 CSU, CLV -0.5 [altitude climb: helps us, weather: wind 15+ mph]
- L USC @ UCLA: UCLA +7 (edge 7.6), final USC 45-10 UCLA, CLV +2.75 [out: QB (ours), out: OL (ours), out: 3+ players (ours), out: OL (theirs), out: DB (theirs), out: 3+ players (theirs)]
- L SHSU @ FIU: SHSU +11.5 (edge 7.5), final SHSU 16-28 FIU, CLV -0.75 [travel (1,000+ mi more): hurts us, small home crowd: we're the visitor, out: no report found]
- L ARMY @ RICE: RICE +6.5 (edge 7.3), final ARMY 35-17 RICE, CLV +2 [travel (1,000+ mi more): helps us, out: no report found]
- L GT @ UGA: GT +35.5 (edge 7.1), final GT 0-63 UGA, CLV -2
- W TEX @ TA&M: TA&M +11.5 (edge 6.9), final TEX 16-6 TA&M, CLV +1.5 [out: OL (ours), out: DB (ours), out: 3+ players (ours), out: OL (theirs), out: DB (theirs), out: 3+ players (theirs), weeknight (Fri)]
- L MSST @ MISS: MSST +19.5 (edge 6.8), final MSST 17-41 MISS, CLV +2.25 [out: QB (ours), out: DB (ours), out: 3+ players (ours), out: OL (theirs), out: DB (theirs), out: 3+ players (theirs), weeknight (Fri)]
- W KU @ OKST: KU +6.5 (edge 6.7), final KU 47-49 OKST, CLV +0.75 [out: 3+ players (ours)]
- W BUF @ AKR: AKR +8.5 (edge 6.1), final BUF 17-9 AKR, CLV +1 [small home crowd: we're home, out: no report found, weeknight (Fri)]
- W NDSU @ SJSU: SJSU +12.5 (edge 6), final NDSU 38-31 SJSU, CLV +2.5 [travel (1,000+ mi more): helps us, time zones (2+): helps us, small home crowd: we're home, weeknight (Fri)]
- L APP @ USA: APP +3 (edge 5.9), final APP 13-20 USA, CLV -0.5 [small home crowd: we're the visitor, out: no report found, weeknight (Fri)]
- W UL @ GAST: GAST +6 (edge 5.6), final UL 40-38 GAST, CLV +1.75 [small home crowd: we're home, out: no report found]
- W ORST @ FRES: ORST +1.5 (edge 5.4), final ORST 38-10 FRES, CLV +0
- W SAC @ HAW: SAC +13.5 (edge 5.4), final SAC 13-16 HAW, CLV +0 [rest: we're off a bye, they aren't, humidity vs home: hurts us, travel (1,000+ mi more): hurts us, time zones (2+): hurts us, small home crowd: we're the visitor]
- W PSU @ MD: MD +7.5 (edge 5), final PSU 27-26 MD, CLV -2 [out: OL (ours), out: DB (ours), out: 3+ players (ours), out: OL (theirs), out: DB (theirs), out: 3+ players (theirs)]
- W UAB @ UNT: UNT -4.5 (edge 5), final UAB 8-23 UNT, CLV -1.75 [small home crowd: we're home, weather: wind 15+ mph, out: no report found]
- W JXST @ DEL: JXST +2.5 (edge 4.8), final JXST 28-14 DEL, CLV -0.5 [small home crowd: we're the visitor, out: no report found]
- L CMU @ BALL: BALL +5.5 (edge 4.5), final CMU 17-10 BALL, CLV +2 [small home crowd: we're home, out: no report found]
- W MASS @ BGSU: MASS +1.5 (edge 4.4), final MASS 16-13 BGSU, CLV -2.25 [small home crowd: we're the visitor, out: no report found]
- W SDSU @ WSU: WSU +3 (edge 4.2), final SDSU 14-20 WSU, CLV +6.5 [travel (1,000+ mi more): helps us]
- L FAU @ ECU: ECU -2.5 (edge 4.1), final FAU 42-16 ECU, CLV +0.5 [out: no report found]

Weeks with "seeded" picks were rebuilt from run logs (our number rounded to 0.5, no availability or kickoff-weather fields).
