# NBA weekly review

Updated 2026-12-13. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 7 picks (small sample: noise until ~100+)
- Projection boosts: 4/7 beat their average (57%); model said +3.3, got +0.5 per pick
NBA (model 2026-11-02-under-filter): 47 picks (small sample: noise until ~100+)
- Projection boosts: 20/28 beat their average (71%); model said +3.2, got +3.1 per pick
- Prop lines: 6-9 (40%), -3.5 units at -110 (break-even 52.4%)
- Game spreads (model 4+ pts off the line): 2-2 (50%), -0.2 units at -110; vs the close: our way 2, against 0, avg +0.5

NBA by tag: 49 graded picks with tags logged (small sample: noise until ~100+)
- no tags (4): props 1-3 -2.1u
- teammate out (w/o) (35): props 3-3 -0.3u; boosts 19/29 beat avg (66%), said +3.3 got +2.7
- 2+ days rest (38): props 6-8 -2.5u; boosts 17/24 beat avg (71%), said +3.1 got +2.1
- soft D vs position (bottom 3) (3): boosts 2/3 beat avg (67%), said +2.7 got +5.3
- tough D vs position (top 3) (4): props 1-0 +0.9u; boosts 0/3 beat avg (0%), said +2.1 got -4.5
- D vs position: bottom half (19): props 0-3 -3.0u; boosts 14/16 beat avg (88%), said +3.3 got +5.3
- D vs position: top half (23): props 6-5 +0.5u; boosts 6/12 beat avg (50%), said +3.1 got +0.2
- high team total (30): props 1-4 -3.1u; boosts 17/25 beat avg (68%), said +3.2 got +1.8
- blowout risk (3): boosts 0/3 beat avg (0%), said +2.1 got -4.5
- 8+ pt underdog (14): props 3-1 +1.7u; boosts 4/10 beat avg (40%), said +2.6 got -0.8
- cold H2H (5+ PRA under avg vs this opp) (1): props 0-1 -1.0u
- hot H2H (5+ PRA over avg vs this opp) (6): props 0-1 -1.0u; boosts 4/5 beat avg (80%), said +3.5 got +8.4
- PRA picks (26): props 6-8 -2.5u; boosts 8/12 beat avg (67%), said +4.8 got +5.0
- PRA board (top 10 of the slate) (12): props 5-7 -2.5u
- PRA board: your book softer than the market (💰) (1): props 0-1 -1.0u
- PRA board: market agrees (its chance 50%+) (6): props 1-5 -4.1u
- PRA board: market disagrees (under 50%) (6): props 4-2 +1.6u
- PRA over, star (avg 30+) (1): props 1-0 +0.9u
- PRA over, role player (avg < 20) (6): props 4-2 +1.6u
- sent < 2h before tip (30): props 6-8 -2.5u; boosts 13/16 beat avg (81%), said +3.3 got +2.7
- sent 2h+ before tip (19): boosts 11/19 beat avg (58%), said +3.2 got +2.5
- Model vs market on 12 picks (log loss, lower = better): market only 0.714, 25% model 0.729, 50% model 0.752, 75% model 0.782, model only 0.822; best market only (small sample)
- Minutes: projected 23.7, played 24.7 (avg miss 6.2, 6 picks 8+ min short); per-minute rate 81% of projected
- Didn't play (void): 1/50 (2%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 144 picks
- Projection boosts: 96/144 beat their average (67%); model said +2.8, got +3.0 per pick
NBA (model 2026-11-02-under-filter): 687 picks
- Projection boosts: 185/320 beat their average (58%); model said +3.1, got +2.1 per pick
- Prop lines: 163-153 (52%), -4.8 units at -110 (break-even 52.4%)
  - Closing line: close our way 13, against 9 of 23 (line avg +0.5, price -0.2 pts of implied chance on 9) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Held-back unders (not sent): 16-14 (53%). Under 52.4% means cutting them helped.
- 🎯 Parlays: 1-1, +11.4 units (promised chance 8% a parlay); legs won 7/9
- Game spreads (model 4+ pts off the line): 20-29 (41%), -10.8 units at -110; vs the close: our way 13, against 9, avg +0.2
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

NBA by tag: 860 graded picks with tags logged
- no tags (60): props 11-20 -10.0u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 8/14 beat avg (57%), said +2.1 got +2.3
- teammate out (w/o) (646): props 138-118 +7.4u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 253/390 beat avg (65%), said +3.0 got +2.7
- b2b 2nd night (135): props 42-29 +9.2u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 36/64 beat avg (56%), said +3.1 got +1.4
- 2+ days rest (197): props 48-34 +9.6u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 76/115 beat avg (66%), said +3.0 got +2.5
- soft D vs position (bottom 3) (77): props 18-11 +5.4u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 29/48 beat avg (60%), said +3.2 got +2.1
- tough D vs position (top 3) (35): props 13-6 +5.8u; boosts 9/16 beat avg (56%), said +2.7 got +3.5
- D vs position: bottom half (282): props 66-58 +2.0u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 97/158 beat avg (61%), said +3.2 got +2.5
- D vs position: top half (206): props 56-45 +5.9u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 58/105 beat avg (55%), said +3.0 got +2.4
- high team total (419): props 80-69 +3.7u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 148/270 beat avg (55%), said +3.1 got +1.8
- blowout risk (124): props 26-20 +3.6u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 38/78 beat avg (49%), said +3.2 got +1.1
- 8+ pt underdog (218): props 44-33 +7.0u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 74/141 beat avg (52%), said +3.2 got +2.2
- cold H2H (5+ PRA under avg vs this opp) (62): props 19-17 +0.3u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (77): props 24-24 -2.2u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 18/29 beat avg (62%), said +3.6 got +3.6
- PRA picks (520): props 182-167 -1.6u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 102/156 beat avg (65%), said +4.5 got +3.9
- PRA board (top 10 of the slate) (279): props 149-130 +5.4u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (56): props 34-22 +8.9u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (162): props 89-73 +7.9u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (109): props 57-52 -0.2u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (26): props 14-12 +0.7u
- PRA under, star (avg 30+) (36): props 20-16 +2.2u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (57): props 26-31 -7.4u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (70): props 36-34 -1.3u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (18): props 5-6 -1.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (5): props 3-2 +0.7u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (16): props 5-9 -4.5u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (495): props 100-98 -7.1u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 173/282 beat avg (61%), said +2.9 got +1.9
- sent 2h+ before tip (365): props 94-77 +8.4u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 122/194 beat avg (63%), said +3.2 got +3.3
- Model vs market on 271 picks (log loss, lower = better): market only 0.691, 25% model 0.692, 50% model 0.702, 75% model 0.723, model only 0.759; best market only
- Minutes: projected 24.5, played 25.2 (avg miss 5.2, 68 picks 8+ min short); per-minute rate 95% of projected
- Didn't play (void): 25/885 (3%); on a b2b 2nd night 10/145 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 1108 graded, 8 pending, 27 void.
