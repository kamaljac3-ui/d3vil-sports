# NBA weekly review

Updated 2026-12-08. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 25 picks (small sample: noise until ~100+)
- Projection boosts: 17/25 beat their average (68%); model said +3.0, got +4.8 per pick
NBA (model 2026-11-02-under-filter): 68 picks (small sample: noise until ~100+)
- Projection boosts: 26/43 beat their average (60%); model said +3.0, got +1.0 per pick
- Prop lines: 9-13 (41%), -4.8 units at -110 (break-even 52.4%)
- Game spreads (model 4+ pts off the line): 1-2 (33%), -1.1 units at -110; vs the close: our way 1, against 0, avg +0.7

NBA by tag: 87 graded picks with tags logged (small sample: noise until ~100+)
- no tags (9): props 1-4 -3.1u; boosts 0/4 beat avg (0%), said +1.9 got -3.6
- teammate out (w/o) (69): props 4-6 -2.4u; boosts 39/59 beat avg (66%), said +3.1 got +2.8
- b2b 2nd night (4): boosts 3/4 beat avg (75%), said +2.5 got +3.1
- 2+ days rest (29): props 4-8 -4.4u; boosts 13/17 beat avg (76%), said +3.0 got +3.0
- tough D vs position (top 3) (8): props 2-0 +1.8u; boosts 3/6 beat avg (50%), said +2.7 got +1.3
- D vs position: bottom half (29): props 1-4 -3.1u; boosts 13/24 beat avg (54%), said +3.1 got +0.3
- D vs position: top half (33): props 6-8 -2.5u; boosts 13/19 beat avg (68%), said +3.0 got +2.0
- high team total (46): props 2-7 -5.2u; boosts 21/37 beat avg (57%), said +3.3 got +0.5
- blowout risk (11): boosts 8/11 beat avg (73%), said +2.5 got +4.5
- 8+ pt underdog (23): props 1-0 +0.9u; boosts 11/22 beat avg (50%), said +3.0 got +2.0
- cold H2H (5+ PRA under avg vs this opp) (1): props 0-1 -1.0u
- hot H2H (5+ PRA over avg vs this opp) (9): props 1-1 -0.1u; boosts 5/7 beat avg (71%), said +3.8 got +0.1
- PRA picks (42): props 7-12 -5.6u; boosts 14/23 beat avg (61%), said +4.6 got +3.6
- PRA board (top 10 of the slate) (18): props 7-11 -4.6u
- PRA board: your book softer than the market (💰) (4): props 1-3 -2.1u
- PRA board: market agrees (its chance 50%+) (11): props 3-8 -5.3u
- PRA board: market disagrees (under 50%) (7): props 4-3 +0.6u
- PRA over, star (avg 30+) (2): props 1-1 -0.1u
- PRA under, star (avg 30+) (3): props 2-1 +0.8u
- PRA over, role player (avg < 20) (6): props 3-3 -0.3u
- sent < 2h before tip (36): props 6-10 -4.5u; boosts 12/20 beat avg (60%), said +3.0 got +1.9
- sent 2h+ before tip (51): props 1-2 -1.1u; boosts 31/48 beat avg (65%), said +3.1 got +2.6
- Model vs market on 18 picks (log loss, lower = better): market only 0.710, 25% model 0.730, 50% model 0.756, 75% model 0.789, model only 0.830; best market only (small sample)
- Minutes: projected 23.8, played 24.2 (avg miss 5.8, 10 picks 8+ min short); per-minute rate 87% of projected
- Didn't play (void): 1/88 (1%); on a b2b 2nd night 0/4 (0%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 139 picks
- Projection boosts: 94/139 beat their average (68%); model said +2.8, got +3.1 per pick
NBA (model 2026-11-02-under-filter): 661 picks
- Projection boosts: 172/303 beat their average (57%); model said +3.0, got +2.0 per pick
- Prop lines: 160-151 (51%), -5.6 units at -110 (break-even 52.4%)
  - Closing line: close our way 13, against 9 of 23 (line avg +0.5, price -0.2 pts of implied chance on 9) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Held-back unders (not sent): 16-14 (53%). Under 52.4% means cutting them helped.
- 🎯 Parlays: 1-1, +11.4 units (promised chance 8% a parlay); legs won 7/9
- Game spreads (model 4+ pts off the line): 18-27 (40%), -10.6 units at -110; vs the close: our way 11, against 9, avg +0.2
NBA (model 2026-10-29-market): 70 picks (small sample: noise until ~100+)
- Projection boosts: 16/22 beat their average (73%); model said +2.8, got +2.3 per pick
- Prop lines: 24-18 (57%), +3.8 units at -110 (break-even 52.4%)
  - Closing line: close our way 2, against 0 of 5 (line avg +0.2, price +1.3 pts of implied chance on 1) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Game spreads (model 4+ pts off the line): 4-2 (67%), +1.6 units at -110; vs the close: our way 0, against 1, avg -0.2
NBA (model 2026-10-24-rosters): 32 picks (small sample: noise until ~100+)
- Projection boosts: 2/4 beat their average (50%); model said +1.8, got +0.7 per pick
- Prop lines: 12-8 (60%), +2.9 units at -110 (break-even 52.4%)
  - Closing line: close our way 0, against 0 of 16 (line avg +0.0) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Game spreads (model 4+ pts off the line): 3-5 (38%), -2.3 units at -110; vs the close: our way 3, against 0, avg +0.6
NBA (model 0.7067402685049488): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet
NBA (model 0.6336694322992042): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +5.1% EV a bet
NBA (model 0.6082723306078905): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +4.9% EV a bet
NBA (model 0.5892718894367803): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +4.1% EV a bet
NBA (model 0.5386256889658758): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet
NBA (model 0.5153998164839513): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +4.6% EV a bet
NBA (model 0.4824548054317205): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +3.6% EV a bet
NBA (model 0.45941922446554406): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.8 units at the prices taken, promised +3.3% EV a bet
NBA (model 0.45810050912781486): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.8 units at the prices taken, promised +3.4% EV a bet
NBA (model 0.4504403090272906): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +3.5% EV a bet
NBA (model 0.45015554988665296): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.9 units at the prices taken, promised +6.6% EV a bet
NBA (model 0.44579088789569354): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +3.1% EV a bet
NBA (model 0.4141709695873458): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +4.1% EV a bet
NBA (model 0.3960964439401262): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +10.7% EV a bet
NBA (model 0.34970852170479616): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +3.2% EV a bet

NBA by tag: 834 graded picks with tags logged
- no tags (60): props 11-20 -10.0u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 8/14 beat avg (57%), said +2.1 got +2.3
- teammate out (w/o) (622): props 135-117 +5.7u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 240/370 beat avg (65%), said +3.0 got +2.7
- b2b 2nd night (135): props 42-29 +9.2u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 36/64 beat avg (56%), said +3.1 got +1.4
- 2+ days rest (180): props 45-33 +7.9u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 66/102 beat avg (65%), said +3.0 got +2.4
- soft D vs position (bottom 3) (74): props 18-11 +5.4u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 27/45 beat avg (60%), said +3.3 got +1.9
- tough D vs position (top 3) (35): props 13-6 +5.8u; boosts 9/16 beat avg (56%), said +2.7 got +3.5
- D vs position: bottom half (273): props 66-57 +3.0u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 90/150 beat avg (60%), said +3.2 got +2.2
- D vs position: top half (194): props 53-45 +3.2u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 52/96 beat avg (54%), said +3.0 got +2.4
- high team total (407): props 80-69 +3.7u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 140/258 beat avg (54%), said +3.1 got +1.8
- blowout risk (124): props 26-20 +3.6u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 38/78 beat avg (49%), said +3.2 got +1.1
- 8+ pt underdog (208): props 42-32 +6.2u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 70/134 beat avg (52%), said +3.2 got +2.3
- cold H2H (5+ PRA under avg vs this opp) (62): props 19-17 +0.3u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (72): props 24-24 -2.2u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 14/24 beat avg (58%), said +3.7 got +2.6
- PRA picks (509): props 179-166 -3.3u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 97/149 beat avg (65%), said +4.5 got +3.8
- PRA board (top 10 of the slate) (277): props 147-130 +3.6u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (56): props 34-22 +8.9u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (161): props 88-73 +7.0u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (108): props 56-52 -1.1u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (26): props 14-12 +0.7u
- PRA under, star (avg 30+) (36): props 20-16 +2.2u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (54): props 24-30 -8.2u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (70): props 36-34 -1.3u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (18): props 5-6 -1.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (5): props 3-2 +0.7u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (16): props 5-9 -4.5u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (485): props 97-97 -8.8u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 169/276 beat avg (61%), said +2.9 got +1.9
- sent 2h+ before tip (349): props 94-77 +8.4u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 111/178 beat avg (62%), said +3.2 got +3.3
- Model vs market on 269 picks (log loss, lower = better): market only 0.691, 25% model 0.692, 50% model 0.703, 75% model 0.725, model only 0.761; best market only
- Minutes: projected 24.5, played 25.2 (avg miss 5.2, 67 picks 8+ min short); per-minute rate 95% of projected
- Didn't play (void): 24/858 (3%); on a b2b 2nd night 10/145 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 1077 graded, 0 pending, 26 void.
