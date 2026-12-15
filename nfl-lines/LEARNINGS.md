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
| Defense missing a starting CB | Offenses 54.2% ATS in 2020–25 (650 games) but 48.1% in 2013–19. **2026: 13-16 (44.8%)** as of week 8 | Fails on 2013–19 and on 2026 so far (**30-30, 50.0%** at week 14; was 27-29 at week 13) | ⚠️ tag only; back at exactly 50%, so no longer below the drop bar: removal withdrawn Dec 15, watch |
| Offense missing 2+ starting O-linemen | Covered 43.9% (364): 45.2% in 2013–19, 42.9% in 2020–25; −9 pass yds, +0.2 sacks | Holds in both eras and in 2026 (**7-18, 28.0%** as of week 14) | ⚠️ tag. Strongest angle, but measured with hindsight (who actually missed the game) and picked from ~20 situations: needs alert-time closing-line evidence first |
| Defense missing a DL/LB vs a run-heavy offense | Offense +8 rush yds, +1.4 pts over the implied team total (507 games), 49.3% ATS. 2026: 16-16 ATS (week 14) | Era split not checked for the team-total effect | ⚠️ tag (team-total angle) |
| Single missing O-lineman, safety, WR, TE or RB; DL alone | Small or era-inconsistent | — | Rejected |
| Wind (`research/wind-direction.js`): unders at 12+ mph | 55–58% unders; **crosswind 16+ 64.1% (66 games)** | ⚠️ Measured on actual wind (ERA5), not the forecast: partly hindsight | ⚠️ tag |
| 💰 Stale prices vs Pinnacle's no-vig price | Live 2026: 6 lines picks (1-5, −1.70u), 3 beat the close (week 13 ATL +6.5: close flat, lost) | Not enough picks | Kept: the sound idea |

## Open questions for the weekly review

1. **Tags by side:** still three tagged game-line picks all season, all lost, closes flat (none in week 14). Grade at 30+ tagged picks.
2. **Missing-CB tag:** 30-30 (50.0%) at 60 games. Not below 50% any more, so the removal proposal is withdrawn. Re-check at season's end.
3. **O-line tag:** 7-18 (28.0%) in 2026; the fade keeps holding on 25 games (under 50 = watch). Next step once delivery works: log the
   line at alert time for every tagged game (info only), so the fade can be graded on closing-line value rather than hindsight.
4. **💰 stale prices:** 6 lines picks all season (1-5), 3 beat the close; none in week 14 (only one slot was sent). Don't loosen `MIN_EV`.
5. **Delivery (urgent):** week 14 **1/6 slots** (only Sunday night). GitHub started the 2-hourly cron 4–5×/day in late October, about 3×/day
   in mid-November and 1–2×/day in December (Dec 10, 12, 14: once). Every run that started worked; most exited at once because no
   window fell inside their 5.75 h. **Replay** of the real start times (weeks 10–14) reproduces the actual delivery in weeks 11–14 (week 10 is off by one slot). A
   relay (a finishing run starts the next one when a window is due soon) gives: 12 h look-ahead 9/10 w12, 6/6 w13, 5/6 w14; **18 h
   look-ahead every slot in weeks 10–14**, about 4 more short or sleeping runs a week. `GD_MIN=5` alone fixes only one slot (w11).
   Proposed Nov 24, Dec 1, Dec 8 and Dec 15 (now with 18 h instead of 12 h). Week 14–15 kickoffs all match ESPN (31 games).
