# nfl-lines: what we've learned

Read this before changing the model, adding a tag or testing an angle, so nothing gets re-tested or forgotten.
The weekly review (scheduled task `nfl-bots-weekly-review`) updates it every Tuesday.

## The rule

An angle goes **into the model** only if it beats an **out-of-sample** backtest: tuned on one stretch, then tested on
games it never saw (e.g. fit 1999–2012, hold out 2013–2025; or fit through 2025, hold out 2026). Otherwise it can be
an informational ⚠️ tag at most. Tags never change the numbers or flag a ✅.

Grade game lines on **closing-line value** first: did the close move toward the pick? CLV shows an edge, or the lack
of one, in about 50 picks. Win-loss needs hundreds.

## Model versions

Logged as `ctx.model_version` on every pick since Oct 25, 2026 (`nfl-props/context.js`).

| Version | Date | What changed |
|---|---|---|
| (before versioning) | Sep 26 – Oct 24, 2026 | Port of nfl-edge-finder's rating model; ✅ edges on |
| `lines-2026.10.24` | Oct 24, 2026 | ✅ model edges OFF (`MODEL_EDGES=0`); game-day window 80→10 min |

## The rating model (margin-based power ratings, nfl-edge-finder port)

| Test | Result | Status |
|---|---|---|
| Backtest vs closing lines 2023/2024/2025 wk 4–18 | Spread 3+ pts off: 48.9% / 54.4% / 50.4% (about 51% overall; break-even 52.4%). ML: −6% / +0.4% / +19.6% ROI. Totals 4+ off: 42% / 32% / 47% | No edge |
| `RATING=srs` (schedule-adjusted) | 50.0% / 51.3% / 50.8% | Rejected |
| Live 2026 ✅ picks | Spreads 9-11-1, ML 12-11-1 (−4.2u). The close moved against 21 of 24 ML picks | ✅ **off since Oct 24**; numbers shown as info only |
| Totals model | Runs about a point above the market every season; big "overs" miss | Totals edges off |
| Re-check Dec 22: 2026 wk 4–15 | Spread 3+ pts off 55-63-2 (46.6%), every game 76-96-4 (44.2%), ML 6+ pts 65-57-2 (−14.7u), totals 84-92. Margin error 10.56 vs closing spread 9.05 (176 games) | Still no edge; ✅ stays off |
| Re-check Dec 15: 2026 wk 4–14 | Spread 3+ pts off 50-57-2 (46.7%; week 14 alone 4-3), every game 69-87-4 (44.2%), ML 6+ pts 59-54-1 (−20.8u), totals 79-81. Margin error 10.62 vs closing spread 9.12 (160 games) | Still no edge; ✅ stays off |
| Re-check Dec 8: 2026 wk 4–13 | Spread 3+ pts off 46-54-2 (46.0%; week 13 alone 3-8), every game 63-78-4 (44.7%), ML 6+ pts 54-50-1 (−19.6u; week 13 2-10), totals 71-74. Margin error 10.53 vs closing spread 8.97 (145 games) | Still no edge, getting worse; ✅ stays off |
| Re-check Dec 1: 2026 wk 4–12 | Spread 3+ pts off 43-46-2 (48.3%), every game 60-67-4, ML 6+ pts 52-40-1 (−10.3u), totals 64-67. Margin error 10.19 vs closing spread 8.91 (131 games) | Still no edge; ✅ stays off |
| Re-check Nov 24: 2026 wk 4–11 | Spread 3+ pts off 38-40-2 (48.7%), every game 55-57-3, ML 6+ pts 45-37-1 (−10.0u), totals 58-57. Margin error 10.12 vs closing spread 9.01 (115 games) | Still no edge; ✅ stays off |
| Re-check Nov 17: 2026 wk 4–10 | Spread 3+ pts off 32-35-2 (47.8%), every game 49-50-3, ML 6+ pts 39-33-1 (−9.0u), totals 52-50. Margin error 10.20 vs closing spread 9.17 (102 games) | Still no edge; ✅ stays off |
| Re-check Nov 10: 2026 wk 4–9 | Spread 3+ pts off 27-30-2 (47.4%; week 9 alone 8-2, noise), every game 41-44-3, ML 6+ pts 33-29-1 (−7.1u), totals 44-44. Margin error 10.2 vs closing spread 9.0 | Still no edge; ✅ stays off |
| Re-check Nov 3: 2026 wk 4–8 | Spread 3+ pts off 19-28-2 (40.4%), every game 31-39-3, ML 6+ pts 24-27-1, totals 33-40. Margin error 11.0 vs closing spread 9.0 | Still no edge; ✅ stays off |
| Re-check Oct 27: 2026 wk 4–7 | Spread 3+ pts off 14-23-2 (37.8%), every game 24-32-3, ML 6+ pts 18-22-1, totals 26-33. Model margin error 11.2 vs closing spread 8.6 | Confirms ✅ off |

## Situational angles (research scripts in `research/`, vs. closing lines)

| Angle | Result | Out of sample? | Status |
|---|---|---|---|
| Altitude: visitors at Denver | Denver's home edge is real (+1.4 pts) but priced in: visitors cover 52.3% (230 games) | — | Rejected |
| Coming down from altitude; week after Denver | 48.6% / 50.6% | — | Rejected |
| Dry-climate teams in humidity | Only DEN/LV qualify, 22 games | — | Too few to test |
| Warm/dome visitor outdoors Dec–Jan | 45.6% ATS (668 games). 1999–2011: 43.2%; **2012–2025: 47.6% (about break-even to fade)** | Era split: fading in the recent era | ⚠️ tag only |
| Freezing temperature beyond time of year; cold or muggy totals | Nothing | — | Rejected |
| Division underdogs / primetime / Thursday | 52.1% / ~50% / nothing; primetime unders 53.5% since 2012 but overs before | Era-inconsistent | Rejected |
| Team or QB records in division or primetime games | First-half vs second-half correlation ≈ 0 (0.03, −0.04, 0.02) | Yes (split-half) | Rejected |
| Defense missing a starting CB | Offenses 54.2% ATS in 2020–25 (650 games) but 48.1% in 2013–19. **2026: 13-16 (44.8%)** as of week 8 | Fails on 2013–19 and on 2026 so far (**31-34, 47.7%** at week 15; 30-30 at week 14) | ⚠️ tag only; moves a game or two either side of 50% each week: decide at season's end |
| Offense missing 2+ starting O-linemen | Covered 43.9% (364): 45.2% in 2013–19, 42.9% in 2020–25; −9 pass yds, +0.2 sacks | Holds in both eras and in 2026 (**9-18, 33.3%** as of week 15) | ⚠️ tag. Strongest angle, but measured with hindsight (who actually missed the game) and picked from ~20 situations: needs alert-time closing-line evidence first |
| Defense missing a DL/LB vs a run-heavy offense | Offense +8 rush yds, +1.4 pts over the implied team total (507 games), 49.3% ATS. 2026: 18-18 ATS (week 15) | Era split not checked for the team-total effect | ⚠️ tag (team-total angle) |
| Single missing O-lineman, safety, WR, TE or RB; DL alone | Small or era-inconsistent | — | Rejected |
| Wind (`research/wind-direction.js`): unders at 12+ mph | 55–58% unders; **crosswind 16+ 64.1% (66 games)** | ⚠️ Measured on actual wind (ERA5), not the forecast: partly hindsight | ⚠️ tag |
| 💰 Stale prices vs Pinnacle's no-vig price | Live 2026: 9 lines picks (2-7, +1.50u), 5 beat the close. Week 15: PHI +570 (L, beat it), MIA +700 (L, flat), NE +520 (W, beat it). The profit is one long shot (NE, +5.20u); without it −3.70u | Not enough picks | Kept: the sound idea |

## Open questions for the weekly review

1. **Tags by side:** 6 tagged game-line picks, all on a tagged team: 1-5 (NE +520 won). Missing own CB: 0-4, all big moneyline underdogs,
   closes flat. Grade at 30+ tagged picks.
2. **Missing-CB tag:** 31-34 (47.7%) at 65 games. Hovering around 50%; decide at season's end, not week by week.
3. **O-line tag:** 9-18 (33.3%) in 2026; week 15 went 2-0 against the fade. 27 games (under 50 = watch). Next step: log the line at alert time
   for every tagged game (info only), so the fade can be graded on closing-line value rather than hindsight.
4. **💰 stale prices:** 9 lines picks (2-7, +1.50u), 5 beat the close (one by 3 points, four by under 1% win probability). Don't loosen `MIN_EV`.
5. **Delivery:** week 15 **8/8 slots**, all at 80 min, with no change on our side: GitHub simply started the cron 4–5×/day on Dec 17–20 (1–2×/day the
   week before). The next bad week will look like week 14. Week 16 has **11 slots** over 5 days (Dec 24–28). Replay of that slate on the
   real start times of weeks 11 / 12 / 13 / 14 / 15 (lines bot): 9, 9, 6, 3, 11 of 11 slots; with an 18 h relay **11 of 11 every time**. The replay
   reproduces actual delivery in weeks 11–15. Relay proposed since Nov 24. Week 15–16 kickoffs match ESPN (32 games); 4 week-17 games
   (DEN@NE, KC@LAC, LA@TB, WAS@JAX) have no set time on ESPN yet: re-check.
