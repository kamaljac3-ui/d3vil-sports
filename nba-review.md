# NBA weekly review

Updated 2026-12-02. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 10 picks (small sample: noise until ~100+)
- Projection boosts: 6/10 beat their average (60%); model said +2.8, got +1.2 per pick
NBA (model 2026-11-02-under-filter): 121 picks
- Projection boosts: 39/64 beat their average (61%); model said +3.2, got +1.9 per pick
- Prop lines: 21-28 (43%), -8.9 units at -110 (break-even 52.4%)
- Game spreads (model 4+ pts off the line): 4-4 (50%), -0.4 units at -110; vs the close: our way 2, against 0, avg +0.4
NBA (model 0.7067402685049488): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet
NBA (model 0.5386256889658758): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet

NBA by tag: 125 graded picks with tags logged
- no tags (7): props 1-4 -3.1u; 💰 1-1 (50%), -0.1 units at the prices taken, promised +7.3% EV a bet
- teammate out (w/o) (102): props 15-23 -9.4u; boosts 39/64 beat avg (61%), said +3.2 got +1.6
- b2b 2nd night (11): props 4-3 +0.6u; boosts 2/4 beat avg (50%), said +2.6 got +0.0
- 2+ days rest (36): props 7-7 -0.6u; boosts 12/22 beat avg (55%), said +3.1 got +2.7
- soft D vs position (bottom 3) (27): props 3-3 -0.3u; boosts 14/21 beat avg (67%), said +3.0 got +2.3
- tough D vs position (top 3) (6): props 1-2 -1.1u; boosts 3/3 beat avg (100%), said +2.7 got +8.2
- D vs position: bottom half (76): props 16-17 -2.5u; boosts 29/43 beat avg (67%), said +3.4 got +2.3
- D vs position: top half (37): props 5-11 -6.5u; boosts 10/21 beat avg (48%), said +2.8 got +1.2
- high team total (81): props 14-16 -3.3u; boosts 31/51 beat avg (61%), said +3.3 got +2.0
- blowout risk (16): props 5-3 +1.5u; boosts 3/8 beat avg (38%), said +4.3 got -0.8
- 8+ pt underdog (23): props 4-6 -2.4u; boosts 6/13 beat avg (46%), said +3.8 got +0.5
- cold H2H (5+ PRA under avg vs this opp) (7): props 3-1 +1.7u; boosts 0/3 beat avg (0%), said +3.0 got -4.5
- hot H2H (5+ PRA over avg vs this opp) (11): props 3-2 +0.7u; boosts 3/6 beat avg (50%), said +3.0 got +0.1
- PRA picks (73): props 21-28 -8.9u; 💰 1-1 (50%), -0.1 units at the prices taken, promised +7.3% EV a bet; boosts 12/22 beat avg (55%), said +4.9 got +2.5
- PRA board (top 10 of the slate) (39): props 19-20 -2.7u
- PRA board: your book softer than the market (💰) (5): props 3-2 +0.7u
- PRA board: market agrees (its chance 50%+) (23): props 9-14 -5.8u
- PRA board: market disagrees (under 50%) (16): props 10-6 +3.1u
- PRA over, star (avg 30+) (6): props 3-3 -0.3u
- PRA under, star (avg 30+) (1): props 1-0 +0.9u
- PRA over, role player (avg < 20) (11): props 4-7 -3.4u
- PRA under, role player (avg < 20) (13): props 3-10 -7.3u
- listed questionable / day-to-day / probable (2): props 0-2 -2.0u
- first game back (2): props 1-1 -0.1u
- star teammate back (5): props 2-3 -1.2u
- sent < 2h before tip (90): props 10-17 -7.9u; 💰 1-1 (50%), -0.1 units at the prices taken, promised +7.3% EV a bet; boosts 32/61 beat avg (52%), said +3.1 got +0.8
- sent 2h+ before tip (35): props 11-11 -1.0u; boosts 13/13 beat avg (100%), said +3.5 got +6.5
- Model vs market on 39 picks (log loss, lower = better): market only 0.700, 25% model 0.705, 50% model 0.720, 75% model 0.747, model only 0.789; best market only (small sample)
- Minutes: projected 24.1, played 24.3 (avg miss 4.6, 9 picks 8+ min short); per-minute rate 95% of projected
- Didn't play (void): 3/128 (2%); on a b2b 2nd night 0/11 (0%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 114 picks
- Projection boosts: 77/114 beat their average (68%); model said +2.8, got +2.8 per pick
NBA (model 2026-11-02-under-filter): 600 picks
- Projection boosts: 152/266 beat their average (57%); model said +3.1, got +2.2 per pick
- Prop lines: 151-138 (52%), -0.7 units at -110 (break-even 52.4%)
  - Closing line: close our way 13, against 9 of 23 (line avg +0.5, price -0.2 pts of implied chance on 9) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Held-back unders (not sent): 16-14 (53%). Under 52.4% means cutting them helped.
- 🎯 Parlays: 1-1, +11.4 units (promised chance 8% a parlay); legs won 7/9
- Game spreads (model 4+ pts off the line): 17-26 (40%), -10.5 units at -110; vs the close: our way 11, against 9, avg +0.2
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

NBA by tag: 753 graded picks with tags logged
- no tags (51): props 10-16 -6.9u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 8/10 beat avg (80%), said +2.3 got +4.6
- teammate out (w/o) (559): props 131-111 +8.1u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 207/317 beat avg (65%), said +3.0 got +2.7
- b2b 2nd night (131): props 42-29 +9.2u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 33/60 beat avg (55%), said +3.1 got +1.3
- 2+ days rest (151): props 41-25 +12.3u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 53/85 beat avg (62%), said +2.9 got +2.3
- soft D vs position (bottom 3) (74): props 18-11 +5.4u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 27/45 beat avg (60%), said +3.3 got +1.9
- tough D vs position (top 3) (27): props 11-6 +4.0u; boosts 6/10 beat avg (60%), said +2.7 got +4.8
- D vs position: bottom half (250): props 65-53 +6.1u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 83/132 beat avg (63%), said +3.2 got +2.7
- D vs position: top half (161): props 47-37 +5.7u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 39/77 beat avg (51%), said +3.0 got +2.6
- high team total (364): props 78-62 +8.9u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 122/224 beat avg (54%), said +3.1 got +2.0
- blowout risk (113): props 26-20 +3.6u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 30/67 beat avg (45%), said +3.3 got +0.6
- 8+ pt underdog (185): props 41-32 +5.3u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 59/112 beat avg (53%), said +3.2 got +2.3
- cold H2H (5+ PRA under avg vs this opp) (61): props 19-16 +1.3u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (66): props 23-23 -2.1u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 12/20 beat avg (60%), said +3.6 got +3.5
- PRA picks (469): props 172-154 +2.3u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 85/128 beat avg (66%), said +4.5 got +3.9
- PRA board (top 10 of the slate) (259): props 140-119 +8.3u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (52): props 33-19 +11.0u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (150): props 85-65 +12.3u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (101): props 52-49 -1.7u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (24): props 13-11 +0.8u
- PRA under, star (avg 30+) (33): props 18-15 +1.4u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (48): props 21-27 -7.9u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (70): props 36-34 -1.3u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (18): props 5-6 -1.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (5): props 3-2 +0.7u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (16): props 5-9 -4.5u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (449): props 91-87 -4.3u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 157/256 beat avg (61%), said +2.9 got +1.9
- sent 2h+ before tip (304): props 93-75 +9.5u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 86/136 beat avg (63%), said +3.2 got +3.5
- Model vs market on 251 picks (log loss, lower = better): market only 0.690, 25% model 0.690, 50% model 0.699, 75% model 0.720, model only 0.756; best 25% model
- Minutes: projected 24.6, played 25.3 (avg miss 5.1, 57 picks 8+ min short); per-minute rate 96% of projected
- Didn't play (void): 23/776 (3%); on a b2b 2nd night 10/141 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 991 graded, 0 pending, 25 void.
