# nfl-props: what we've learned

Read this before changing the model or testing an angle, so nothing gets re-tested or forgotten. The weekly review
(scheduled task `nfl-bots-weekly-review`) updates it every Tuesday.

## The rule

An angle goes **into the model** only if it beats an **out-of-sample** backtest: tuned on one stretch, then tested on
games it never saw. In practice that means fitting on 2025 and holding out 2026 to date, or the reverse. Otherwise it
can be an informational tag at most. Win-loss on live picks needs hundreds of picks to mean anything.

Props have no free closing lines, so they can't be graded on closing-line value. Grade them on the projection's miss
(MAE) and on the share of edge calls that landed on the right side. Live W-L counts only once a group has 100+ picks.

## Model versions

Logged as `ctx.model_version` on every pick since Oct 25, 2026 (`nfl-props/context.js`). Bump it whenever the numbers change.

| Version | Date | What changed |
|---|---|---|
| (before versioning) | Sep 26 – Oct 24, 2026 | First model, plus the fixes below |
| `props-2026.10.24` | Oct 24, 2026 | League baselines follow the current season within about 2 weeks (`LG_PRIOR_GAMES=64`); game-day window 80→10 min; lines and prices from your book only |

## Angles tested

| Angle | Test | Result | Out of sample? | Status |
|---|---|---|---|---|
| Opportunity (snap share × share per snap) × matchup × environment | Backtest 2025 wk 4–18 | Beat last-4-game average MAE on every stat (rec yds 20.4 vs 21.8, rush 21.4 vs 23.1, pass 60.4 vs 67.1) | 2026 wk 4–7: still beats it (rec yds 22.7 vs 24.3) | **In model** |
| Teammate out → usage redistribution (85% to teammates, same position first, only if he played in the last 1–2 games, team cap 95%) | Backtest 2025 | Fixed a +8 yd overshoot from redistributing long-gone players | Held on 2026 (bias ≈ −1 yd) | **In model** |
| Probability calibration (pull halfway to 50%, `PROB_CAL=0.5`) | 2025 calibration buckets | Raw probabilities were about 2× overconfident | 2026 buckets roughly calibrated (0.58–0.70 → 64%) | **In model** |
| Lognormal outcome distribution | 2025 | Medians sit below means; normal overstated overs | — | **In model** |
| Prior-season weight (`PRIOR_W` 0.35 vs 0.2 vs 0.1) | 2025 + 2026 | No meaningful difference | Both seasons | Left at 0.35 |
| League baseline follows current season (`LG_PRIOR_GAMES=64`) | 2026 passing ran +10 yds/team-game over 2025 | Pass-yds bias −12.4 → −11.6 (2026), 2025 unchanged | Tested on both, but the gain is small | **In model** (weak) |
| Wind threshold 8 mph, 0.9%/mph (was 12 mph, 1.2%/mph) | 2025 backtest with recorded wind | Slightly better on every stat | Oct 27 review, 2026 wk 4–7: the old 12 mph / 1.2% setting did as well or slightly better (pass yds MAE 62.1 vs 62.5, rec yds 22.47 vs 22.48). **Not confirmed out of sample**; the difference is noise | In model; **not confirmed**: watch. Revert to 12 mph if 2026 keeps favouring it |
| Wind direction multiplier (crosswind 1.3×, along-field 0.8× at 12+ mph) | `nfl-lines/research/wind-direction.js`, 1999–2025 passing yards | Crosswind −43 vs along −26 combined pass yds at 12+ mph (~2 SE) | ❌ **Not backtested in the props model** (the backtest's recorded weather has no direction, so turning it off changes no backtest number) | **In model: breaks the rule.** Oct 27 review proposed turning it off (`DIR_CROSS=1`, `DIR_ALONG=1`) unless an ERA5 backtest supports it |
| Man/zone coverage split (2025 participation) | Built in | Effects are tiny (mz ≈ 1.00) | — | In model; contributes almost nothing |
| Defense missing a starting CB → opposing top WR/TE | `nfl-lines/research/cb-replacement.js` | +2 yds over baseline, noise | — | **Rejected** for props |
| Probability calibration by side (open question 2) | 2026 wk 4–7 backtest buckets | P(over) 0.30–0.42 → 34.7% overs; 0.58–0.70 → 64.8%. Calibrated on both sides | 2026 is out of sample for the calibration | The under lean is structural (skewed stats: medians sit below means), not miscalibration. Keep |
| Drop injury-shortened games (snap share under half his median) from the snap-share average (Nov 3 review, after McConkey 39% projected → 90% actual) | Test switch `PARTIAL_SNAP=0.5`, all players and starters-only (median 60%+) | Worse on changed players in 2025 wk 4–18 (rec yds MAE 13.51 → 14.01; starters 15.57 → 16.11) | 2026 wk 4–8 also worse or flat (15.74 → 16.02; starters 18.79 → 18.96) | **Rejected** as a model change: partial games carry real role information. Proposed as a ⚠️ "snap dip" tag (info only) |
| Players with fewer than 2 games this season (Nov 10 review, after Tank Dell U1.5 rec: projected 0.65 with no 2026 snap history, caught 4) | Throwaway backtest dump: projection error as % of the player's average, <2 games vs 2+ games | 2025 wk 4–18: rec yds 86% vs 62%, rec 93% vs 50%, rush 73% vs 50%, pass 36% vs 28% (n 12–32) | 2026 wk 4–9: 75% vs 62%, 53% vs 50%, 56% vs 54%, 54% vs 28% (n 7–24). Worse in both seasons; direction of the miss not consistent | **Proposed** as a pick filter (`MIN_PICK_GAMES=2` in `run.js` `evaluate()` for line-priced picks; the backtest never grades these players). Not applied yet |
| Live model picks vs FanDuel's own price (Nov 17 review) | 176 FanDuel-priced picks, once per game, weeks 4–10 | Won 48.3% vs 54.8% the prices imply; model said 63.7%; −21.24u (−12% ROI). Edge <8 pts 51.4%, 8–15 pts 47.1%, 15+ pts 41.2%: bigger claimed edge, worse result | Every live pick is out of sample. Short in both halves (wk ≤9 51.4% vs 54.2%; wk 10 43.3% vs 55.8%) | **No edge vs FanDuel.** The backtest's 62–71% edge-call rate is vs the recent average, not the book. Proposed: model picks info-only (`MODEL_PICKS=0`), log as shadow |
| Two or more picks on one player in a game (Nov 17) | Live FanDuel picks; backtest edge calls with 2+ calls on one player vs 1 | Live: multi 23-46 (−26.75u, 36 players: 8 all won, 19 all lost) vs single 62-45 (+5.50u) | Backtest shows no difference: 2025 wk 4–18 67.3% vs 67.3%; 2026 wk 4–10 65.9% vs 63.4%. Fails as a model property | **Watch** (36 independent players). Likely the market knows a role change the model doesn't; paired bets double the hit |
| Wind 12 mph / 1.2% vs 8 mph / 0.9% re-check (Nov 17) | 2026 wk 4–10 | Pass yds MAE 64.73 vs 64.93, rec yds 22.40 vs 22.40, rush 21.65 vs 21.66 | 2nd 2026 check slightly favouring the old setting; gap is noise | Watch (8 mph stays) |
| Live model picks vs FanDuel, fresh week (Nov 24 review) | Week 11 only: 36 picks nobody had seen when "no edge" was concluded on Nov 17 | 15-21 (41.7%) vs 54.1% needed, −8.08u. Season 100-112 (47.2%) vs 54.7%, model said 63.9%, −29.33u. Edge <8 / 8–15 / 15+ pts: 49.4% / 46.8% / 40.0% | Third stretch below the price (wk ≤9 51.4%, wk 10 43.3%, wk 11 41.7%) | **No edge confirmed.** `MODEL_PICKS=0` re-proposed |
| Pass-yds bias: faster baselines (`LG_PRIOR_GAMES` 16 / 32 vs 64, Nov 24) | 2026 wk 4–11 and 2025 wk 4–18 | 2026 pass bias −4.89 → −4.47 / −4.63, MAE 63.13 → 63.11; 2025 MAE 60.43 → 60.44 | No gain in either season | **Rejected**; stay at 64 |
| Passing-yards bias split into attempts vs yards per dropback (Dec 1, open question 5: season bias passed −5) | Throwaway backtest dump, team level (projected team dropbacks and yards per dropback vs actual, every team-game with a projected QB, no filter on who finished the game) | 2026 wk 4–12: team passing bias −2.2 yds (dropbacks 35.0 vs 35.0; yds/dropback 6.67 vs 6.76). 2025 wk 4–18: −0.4 (34.4 vs 34.2; 6.58 vs 6.67). Halves swing ±5 with no pattern | Both seasons: the team projection is on target. Full-game starters alone show −11 to −13, but that group is picked by outcome (benched QBs drop out), so it isn't a fair test | **No change.** The QB-row −5 comes from how passing splits between QBs in games with a change, not from attempts or efficiency. Question closed |
| Two or more picks on one player, decision at 50 players (Dec 15) | Live FanDuel picks, latest alert per bet: 51 players | Multi 35-62 (36.1% vs 54.1% needed, −32.41u); singles 83-66 (55.7% vs 55.2% needed, +1.46u) | The backtest shows no such gap in 2025 or 2026 wk 4–10 (Nov 17 row), and the singles only break even | **No change.** Not a model property; a one-pick cap would cut losses, not make an edge. Closed unless `MODEL_PICKS` stays on |
| Bengals running backs had no snap share (Dec 22, found through Chase Brown's empty `proj_snap`) | nflverse's snap file labels CIN backs `HB`; `SKILL` in `data.js` has no `HB`, so every CIN back's snaps were dropped and he fell back to usage shares. Fix: add `HB:"RB"` | CIN RB rush MAE 2025 18.87 → 18.72, 2026 22.39 → 22.08; rec 1.25 → 1.20, 1.58 → 1.52. League-wide unchanged (rush 21.38 → 21.40, 21.67 → 21.68) | **Bug, fix tested, waiting for a yes.** Bump `VERSIONS` with it. Only CIN is affected |
| Bengals HB fix re-tested on identical player rows (Dec 29) | Same fix, comparing only rows both versions project | CIN back rush MAE 2025 18.74 → 18.95 (31 rows), 2026 24.19 → 24.62 (27); rec 1.25 → 1.23, 1.57 → 1.57; rec yds 10.05 → 9.76, 12.32 → 12.38 | **Corrects the Dec 22 row:** that gain came from 3 extra rows per season entering the average. No accuracy gain in either season. The label is still wrong: optional tidy-up, not an improvement |
| Quarterback with no history gets 0 rushing yards (Dec 29, after Will Howard U17.5 at "75%", projected 0) | `projectTeam` gives a no-history depth-chart QB `cShare:0`, so `rushYds` is 0. Debut QBs with 80+ pass yds | 3 in 2025 averaged 1.3 rush yds, 7 in 2026 averaged 8.6 (10 together: 6.4) | Too few to fit a number. Live 2-0 (Howard, Beck). Covered by the queued `MIN_PICK_GAMES=2` filter |
| 💰 stale props, Overs vs Unders, decision at 50 (Dec 29) | 51 graded: Overs 11-18, Unders 16-6 | Overs 2-9 through week 10, when the gap was first noted, then **9-9** on new picks. Unders 10-4, then 6-2 | The Overs gap did not hold on new picks. **Keep both sides**; re-check at 50 Overs |
| Wind 12 mph / 1.2% vs 8 mph / 0.9%, 3rd check (Dec 29) | 2026 wk 4–16 | Pass yds MAE 61.47 vs 61.58; rec yds, rec and rush identical | Slightly favours the old setting again; still noise. 8 mph stays; final check at season's end |
| A CB who got torched the last 2 games | 2023–25 proxy (PBU/tackler) | Regresses almost fully next game (58.5 → 28.3 vs 26.0 average) | — | **Rejected** |

## Live record (graded by `nfl-lines/grade.js`, ledger `bot-results:nfl/`)

As of Oct 24, 2026, model picks vs a real FanDuel line went 23-20 (−0.66u). Unders 20-15, overs 3-5. 💰 stale props 1-3.
Note that picks before Oct 24 were priced at the best book pulled, sometimes a sharp book, so those prices are not FanDuel's.

**Oct 27 review (through week 7):** the ledger says 35-28 (+2.84u), but that counts a pick twice when the Friday alert
and the game-day alert repeat it. Counted once per game: **29-25 (+0.57u)**. Unders 23-18, overs 6-7. By the book on the
pick: FanDuel 13-14 (−2.76u), BetOnline 8-7, Pinnacle 8-4 (+3.54u): the profit so far sits on prices he can't bet.
Week 7 game-day picks were still priced at BetOnline/Pinnacle because game day reuses Friday's stored lines, and
Friday's (Oct 23) were saved before the your-book fix; `evaluate()` treats a missing `atMyBook` as yours.
No pick has `ctx` yet (context logging went live Oct 25 23:27 UTC, after the Sunday games).

Backtest 2026 wk 4–7 (Oct 27): rec yds MAE 22.5 vs 24.2 recent avg, rec 1.57 vs 1.63, rush 21.9 vs 22.7, pass 62.5 vs
67.0. Pass-yds bias −6.8 (was −11.6 on Oct 24): improving as the baselines catch up. Edge-call hit rates 60–64%
(vs the recent average, not real lines).

**Nov 3 review (week 8, first week with `ctx`):** ledger 24-23 (−2.77u), counted once per game **22-19 (−0.48u)**.
Season once per game **51-44 (+0.09u)**; FanDuel-priced only **35-33 (−3.24u)**. Every week-8 model pick showed FanDuel.
Unders 16-15, overs 6-4. Role misreads (snap share off 15+ points) 7-8, the rest 15-11. Tags (game day): teammate_out
7-6 (overs on the gaining player 5-4, unders 2-4), questionable 2-3, no tags 14-11. 💰 stale props 1-5 (season 4-10): the
fair price may now come from SportsGameOdds' own consensus (no Pinnacle on SGO since Oct 29); the ledger doesn't keep
which. Mayfield 0 pass yds / Godwin 0 rec were real (TB threw 3 passes).

Backtest 2026 wk 4–8 (Nov 3): rec yds 22.45 vs 23.98, rec 1.56 vs 1.63, rush 22.41 vs 23.42 (bias +0.2), pass 63.9 vs
69.8 (bias **−2.7**, was −6.8). Edge-call hit rates 63–78%. Buckets still calibrated (0.58–0.70 → 62.8%).

**Nov 10 review (week 9):** ledger 24-21 (−0.70u) but that includes the Sunday parlay and 3 Friday repeats; counted once
per game **21-20 (−2.34u)**. A Friday pick flipped on game day (Singletary Under → Over after two teammates were ruled
out) and the ledger logged both sides. Season once per game **72-64 (−2.24u)**; FanDuel-priced only **56-53 (−5.58u)**.
Pass-yds Unders 0-5 this week (season 4-6 on 10 picks). Rec yds 9-5. Tags (season, deduped): teammate_out 15-10 (Overs 9-8,
Unders 6-2), no tags 27-27. Role misreads (snap share off 15+) 9-12 vs the rest 34-26. 💰 stale props 5-1 (season 9-11:
Unders 7-4, Overs 2-7).

Backtest 2026 wk 4–9 (Nov 10): rec yds 22.05 vs 23.55, rec 1.52 vs 1.60, rush 22.08 vs 22.99 (bias **+1.14**; week 9
alone +5.9), pass 63.6 vs 67.2 (bias −2.6). Edge-call hit rates 62–73%. Buckets calibrated (0.58–0.70 → 62.4%).

**Nov 17 review (week 10):** worst week: 29-38 once per game (−15.66u), all FanDuel. No Friday model picks. The 1 PM batch
(48 picks) went out 34 min before kickoff (GitHub cron gap). Season once per game **101-102 (−17.91u)**; FanDuel-priced only
**85-91 (−21.24u)**, won 48.3% vs 54.8% the prices need while the model claimed 63.7% (see the angle row). Overs 25-31,
Unders 76-71. Thin-data picks (no snap projection) 2-7. Snap 15+ more than projected: Unders 7-12. Two-plus picks on one
player 23-46. Tags: teammate_out alone 15-11, qb_changed+teammate_out 5-9, no tags 44-45. 💰 stale props 12-13 (Unders 10-4, Overs 2-9).

Backtest 2026 wk 4–10 (Nov 17): rec yds 22.40 vs 23.97, rec 1.53 vs 1.61, rush 21.66 vs 22.82 (bias +1.23), pass 64.93 vs
68.61 (bias **−3.72**, was −2.57). Edge-call hit rates 62–71%. Buckets calibrated vs recent average (0.58–0.70 → 60.9%).

**Nov 24 review (week 11):** once per game **15-21 (−8.08u)**, all FanDuel (ledger row 15-24 also holds the parlay and 2
Friday repeats). Season once per game 116-123 (−25.99u); FanDuel only 100-112 (−29.33u). Overs 25-35, Unders 75-77. Two-plus
picks on one player: 8-8 this week, season 29-52 (40 players: 9 all won, 20 all lost); singles 71-60 (−1.92u, 7-13 this week),
so the single/multi gap shrank. Thin-data 2-8. Snap 15+ over projection: Unders 8-14. Tags: teammate_out alone 15-13, no tags
55-57, questionable 2-7. 💰 stale props 15-16 (Unders 11-5, Overs 4-11). Parlay legs 11-7 vs 10.6 expected (18 legs).

**Found Nov 24: game-day picks use old prices.** `gameday()` calls `attachLines([x],false)`, so it prices off stored lines:
Friday 5 PM for 1 PM games, the Sunday 11:45 AM parlay pull for later Sunday games. Games outside Friday's pull have no line
at all (week 11: all 36 picks came from the 6 games Friday priced). The fresh prices are already downloaded at that moment
(`eventIds()` pulls the whole SGO slate) and then ignored. So live W-L is on quoted prices he may not have been able to get.
That muddies the size of the loss but is unlikely to rescue the model (later Sunday games, on same-day lines, did no better).

**Found Nov 24: wrong kickoffs.** nflverse's schedule had JAX@NYG (13:00) and PIT@PHI (16:25) swapped until about 12:46 PM ET
Sunday. JAX@NYG's "game-day" alert went 4 h 45 min early (before its inactives; its 2 picks lost and their
`mins_to_kick` 79 is wrong) and PIT@PHI got no check. As of Nov 24 every 2026 game in weeks 4–14 matches ESPN.

Backtest 2026 wk 4–11 (Nov 24): rec yds 22.12 vs 23.75 (bias −0.26), rec 1.52 vs 1.60, rush 21.63 vs 23.14 (+1.03), pass
63.13 vs 66.49 (bias **−4.89**; week 10 −12.0, week 11 −14.4 on 23 QBs each). Edge-call hit rates 64–69%. Buckets
calibrated vs the recent average (0.58–0.70 → 61.0%). 2025 wk 4–18 reference unchanged.

**Dec 1 review (week 12, Thanksgiving week):** model picks once per game **4-5 (−1.45u)**, all FanDuel, all Unders; ledger row 4-7
also holds the parlay and one Friday repeat (Cameron). Only 3 of 16 games produced picks (NO@CIN, TEN@JAX, LV@CLE): the 5
Thanksgiving-week games and every Sunday game Friday's pull didn't price had no line at game day (the Nov 24 old-prices bug,
now costing whole slates). Season once per game 121-128 (−26.57u); **FanDuel only 105-117 (47.3% vs 54.6% needed, model said
64.0%), −29.91u**. Overs 25-35, Unders 80-82; rush-yds Unders 16-11 (+3.09u, 27 picks) is the only group in the black. Two-plus
picks on one player: 45 players, 32-55 (−27.74u) vs singles 73-62 (−2.16u, 54.1% vs 55.1% needed). Snap 15+ over projection
13-18 (Unders 9-15). Thin-data 2-8. Questionable tag 4-8: Tee Higgins (status Q) got two game-day Under picks 80 min out and
then didn't play (void): Sleeper's status at 11:40 AM hadn't caught the inactive list, and Chase's projection assumed Higgins
played. 💰 stale props 2-2 (season 17-18: Unders 11-5, Overs 6-13). Delivery: props game-day checks 12/16: the 4:05/4:25 PM
Sunday games (NE@LAC, WAS@ARI, SEA@SF) and MNF got no check (no props run 18:00–21:56 UTC Sunday, 16:15 UTC Mon – 07:19 UTC Tue).

Backtest 2026 wk 4–12 (Dec 1): rec yds 21.59 vs 23.48 (bias −0.19), rec 1.50 vs 1.59, rush 21.77 vs 23.01 (+0.13), pass
62.74 vs 67.15 (bias **−5.06**; team-level split shows no real bias, see angle row). Edge-call hit rates 64–72%. Buckets
calibrated vs the recent average (0.58–0.70 → 65.5%).

**Dec 8 review (week 13):** model picks once per game **10-7 (+1.25u, 58.8% vs 54.5% needed)**, all FanDuel; the ledger row
11-10 (−1.25u) double-counts 4 Friday repeats and holds the parlay (L). First week above the price since week 9, but one week
of 17 picks is noise: season FanDuel once per game **115-124 (48.1% vs 54.6% needed, model said 64.0%), −28.65u** on 239.
Losses clustered in two games: CIN@CLE (Burrow U241.5 projected 150 Fri / 182 game day in 15–18 mph crosswind, threw 306;
Chase U6.5 rec / U74.5 yds, 12 catches for 172) and GB@NO (Golden and Watson, both status Q, Unders on yards lost by 30–60).
**Tee Higgins voided again:** status still "q" in Sleeper 80 min out, two Under picks, didn't play: second week running, and
Chase's projection again assumed Higgins played (role misread on the alpha WR, both Chase picks lost). Questionable tag once
per game **4-12 (25%, −8.69u, 16 picks)**: watch, now the worst tag. Two-plus picks on one player **47 players, 35-60
(−30.16u)** vs singles **80-64 (55.6% vs 55.1% needed, +1.52u)**. Rush-yds Unders 18-11 (+4.86u, 29). Snap 15+ over projection
14-18. Edge buckets <8 / 8–15 / 15+ pts: 49.4% / 48.0% / 44.0% (bigger claimed edge still does worse). Wind-tagged picks 9-10.
💰 stale props 2-0 (season 19-18: Unders 12-5, Overs 7-13). Every alert that went out landed at 80 min (Friday 2,640).
Delivery: props game-day checks **8/14**: the 4:05/4:25 PM Sunday games and MNF missed again (props runs Sunday 13:58 → 22:05
UTC and Monday 16:24 → Tuesday 05:27 UTC; the 2-hourly cron fired about twice a day all week).

Backtest 2026 wk 4–13 (Dec 8): rec yds 21.55 vs 23.32 (bias −0.43), rec 1.49 vs 1.58 (+0.04), rush 22.08 vs 23.52 (+0.31),
pass 64.35 vs 67.64 (bias −3.13, was −5.06). Edge-call hit rates 64.5–69.1% (vs the recent average, not the book). Buckets
calibrated (0.58–0.70 → 65.6%). No drift.

**Dec 15 review (week 14):** model picks once per game **4-4 (−1.43u; 50.0% vs 58.4% needed)**, all FanDuel: 2 Friday (1-1), 6 game day
(3-3, all BUF@GB). 1 void (Kaleb Johnson). 💰 stale props **0-3**, all Friday Overs (Watson O72.5, Henry O60.5, Higgins O59.5). Season 💰
19-21: Unders 12-5, **Overs 7-16**. Season FanDuel **118-128 (48.0% vs 54.7% needed, model said 64.0%), −30.95u** on 246. (Counting
rule: one bet per player, stat and game, latest alert. The Dec 8 figure 115-124 also counted the winning Friday side of the
Singletary flip; on this rule it was 114-124, −29.52u.) All books: Unders 103-102, Overs 31-37. FanDuel rush-yds Unders 17-12 (+2.98u). Edge <8 / 8–15 / 15+
pts: 50.5% / 48.0% / 38.5%. Questionable 5-13 (−9.06u, 18 picks). teammate_out 23-27, no tags 63-64. Snap 15+ over projection 14-18.
Misses: Emmett Johnson O9.5 rush (projected 60% of snaps, played 19%: Kenneth Walker III returned in week 13 and the snap average
still held Johnson's lead-back games); DJ Moore U4.5/U51.5 (7 for 98) and Jacobs U53.5 (76) were model misses, roles read right.

**Delivery week 14: props game-day checks 1/15**, only BUF@GB. The Sunday 5-leg parlay never went out (no run between 06:38 and 22:19 UTC).
**Small bug found:** when a late run finds fewer than 5 parlay games left, it retries every 5 minutes until the last one is about to start (34
full reloads on Dec 13; odds usage went from 230 on Friday to 364 of 2,500). Fix: stop trying once fewer than `PARLAY_LEGS` Sunday games remain.

Backtest 2026 wk 4–14 (Dec 15): rec yds 21.31 vs 23.09 (bias −0.58), rec 1.48 vs 1.57 (+0.01), rush 22.02 vs 23.39 (+0.11), pass
63.03 vs 67.18 (bias −3.64, was −3.13). Edge-call hit rates 64.2–69.2% (vs the recent average, not the book). Buckets calibrated
(0.58–0.70 → 66.9%). No drift. 2025 wk 4–18 reference unchanged.

**Dec 22 review (week 15):** best week so far. Model picks once per bet **22-11 (+6.28u, 66.7% vs 55.8% needed)**, all FanDuel, all game day (4 Friday
picks were repeated or replaced on Sunday). Ledger row 24-14 (+4.72u) also counts 2 Friday repeats that won, the losing Friday side of two
flips (Sean Tucker and Gibbs: Friday Under, game-day Over once Irving / Vaki and Pacheco were out) and the parlay (L, 1 of 5 legs). 1 void (Boutte). A
no-edge bettor wins 22+ of these 33 about 9% of the time, so this proves nothing alone. **Season FanDuel 140-139 (50.2% vs 54.9% needed, model
said 63.8%), −24.67u** on 279 bets in 73 games; resampling whole games gives −56u to +6u, above zero 5.5% of the time. Unders 106-100, Overs
34-39. Edge <8 / 8–15 / 15+ pts: 53.6% / 49.3% / 40.7%. Rush-yds Unders 19-14 (+2.74u). Multi 37-66 (2-4 this week), singles 103-73 (20-7).
Tags: no tags 74-69, teammate_out 27-27 (4-0 this week, all Overs but Collins), qb_changed 16-20 (3-6), questionable 5-13 (none this week), any wind 14-11.
Snap 15+ over projection 18-21; no projected snap 2-9 (Chase Brown was the HB bug above). Misses: Bowers U5.5/U63.5 (9 for 110) and Nix U233.5
(326) in one game; Corum U93.5 (149, 81% of snaps vs 51% projected). 💰 stale props **5-1 (+3.15u)**; season **24-22 (−0.48u)**: Unders 15-6,
Overs 9-16. Parlay retry bug didn't fire (sent on the first try).

**Delivery week 15: 16/16 games**, all 80 min out (see nfl-lines question 5). **Old prices again:** the 11:40 AM Sunday and 6:55 PM Monday alerts downloaded the
whole FanDuel slate, then priced off Friday's: Downs U4.5 −180, Flowers U80.5 −114 and Williams U21.5 −114 match Friday's quotes exactly.

Backtest 2026 wk 4–15 (Dec 22): rec yds 21.31 vs 23.08 (bias −0.61), rec 1.48 vs 1.56 (−0.01), rush 21.67 vs 23.07 (−0.24), pass 62.26 vs
67.33 (bias −3.50, was −3.64). Edge-call hit rates 64.7–70.3% (vs the recent average, not the book). Buckets calibrated (0.58–0.70 → 67.4%). No drift.
2025 wk 4–18 reference unchanged.

**Dec 29 review (week 16):** model picks once per bet **18-7 (+7.84u, 72.0% vs 55.5% needed)**, all FanDuel; 2 voids (Cooks). Ledger row 21-10 (+7.48u) also
holds 5 Friday repeats (3-2) and the parlay (L, 1 of 5 legs). Weeks 15–16 together 40-18 (+14.12u): the best two of 13 weeks, with no model change. **Season FanDuel 158-146
(52.0% vs 54.9% needed, model said 63.8%), −16.83u** on 304 bets in 80 games; resampling whole games gives −49u to +15u, above zero 14.9% of the time. Unders
118-104, Overs 40-42. Edge <8 / 8–15 / 15+ pts: 53.2% / 52.0% / 46.9%. Rush-yds Unders 23-15 (+5.27u, 38). Multi 45-66, singles 113-80. Tags: no tags 84-72,
teammate_out 33-29, qb_changed 20-22, questionable 5-13, any wind 14-11. Snap 15+ over projection 21-22; no projected snap 3-9. Misses: Richardson U49.5 rush (83),
Ridley U2.5 rec (43% of snaps projected, 87% played), Cameron O16.5 (61% → 11%), K. Allen, Pittman, Rodriguez, Kelce (6 vs 5.5). 💰 stale props 3-2, season
27-24 (+0.16u). Parlay legs 16-22 against 22.3 expected (38 legs, 0 of 8 parlays).

**Old prices, clearest proof yet:** the Sunday 11:40 AM alert quoted Howard U17.5 −114 (Friday's line); the parlay priced live at 11:45 AM had U18.5 −113. HOU@PHI, GB@CHI and
BUF@DEN were played before Friday's pull and got no model picks. Delivery 16/16, all 79–80 min out.

Backtest 2026 wk 4–16 (Dec 29): rec yds 21.19 vs 22.91 (bias −0.22), rec 1.47 vs 1.55 (−0.00), rush 21.49 vs 23.00 (−0.35), pass 61.58 vs 67.25 (bias −0.56, was
−3.50). Edge-call hit rates 65.6–71.9% (vs the recent average, not the book). Buckets calibrated (0.58–0.70 → 67.5%). No drift. 2025 wk 4–18 reference unchanged.

## Open questions for the weekly review

1. **Live edge vs FanDuel (most important):** 304 FanDuel picks, 52.0% vs 54.9% needed, −16.83u. Week 16 held above the price (18-7), so `MODEL_PICKS=0` was withdrawn
   for now. **Rule fixed Dec 29:** if the season is still below the price after week 18, propose information only for the playoffs.
2. **Fresh game-day prices** (`ODDS_ON_GAMEDAY=1`, proposed since Nov 24). Still off; see the Howard example (Dec 29). Needs a dry run on GitHub.
3. **Delivery:** 16/16 in weeks 15 and 16 on GitHub's luck; week 17 replays at 2 to 16 of 16 games without the relay, 16 of 16 with it. See nfl-lines question 5.
4. ~~Two picks on one player~~ closed Dec 15 (see angle row).
5. ~~Passing yards~~ closed Dec 1. Team-level re-open bar ±8; QB-row bias −0.56.
6. **Reporting fixes** (once per bet, flips keep the latest side, parlay row, FanDuel-only row, keep `sharp`): waiting since Nov 10; dedupe by hand.
7. **Thin-data picks:** `MIN_PICK_GAMES=2` waiting since Nov 10 (no projected snap: live 3-9). Also covers no-history quarterbacks.
8. **Role reads:** snap 15+ over projection 21-22 on 43. "Snap dip" tag (Nov 3) waiting. Grade at 50+.
9. **Questionable / inactive players at game day:** 5-13 on 18 picks, none in weeks 15–16. ESPN's game roster can't be tested afterwards: log actives live at the
   80-minute check first.
10. **💰 stale props:** decided Dec 29: keep both sides (see angle row). Re-check at 50 Overs (29 now).
11. **Wind:** direction multiplier proposal (Oct 27) waiting. 8 vs 12 mph: final check at season's end.
12. **Rushing yards:** bias −0.35, live Unders 23-15. Settled unless the bias passes ±2.
13. **HB label** (Bengals backs): no accuracy gain on identical rows (Dec 29). Optional tidy-up.
14. **Parlay legs:** 16-22 on 38 against 22.3 expected. Decide at 50 legs whether the blended leg chances are too high.

- **🎯 Parlays (2026-10-29):** Sunday 5-leg props parlay at 11:45 AM ET. Legs are treated as independent (one per game). Grade on the legs first (do the legs win at their blended chance?) and on the price: a parlay only pays if each leg's edge beats the book's cut five times over. Under ~50 parlays the W-L is pure luck (a fair 5-leg hits ~5-10%); judge the legs, not the tickets.
