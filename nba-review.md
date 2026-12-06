# NBA weekly review

Updated 2026-12-06. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 23 picks (small sample: noise until ~100+)
- Projection boosts: 15/23 beat their average (65%); model said +2.9, got +4.7 per pick
NBA (model 2026-11-02-under-filter): 77 picks (small sample: noise until ~100+)
- Projection boosts: 26/48 beat their average (54%); model said +3.1, got +0.6 per pick
- Prop lines: 11-14 (44%), -4.0 units at -110 (break-even 52.4%)
- Game spreads (model 4+ pts off the line): 2-2 (50%), -0.2 units at -110; vs the close: our way 1, against 0, avg +0.5
NBA (model 0.7067402685049488): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet

NBA by tag: 94 graded picks with tags logged (small sample: noise until ~100+)
- no tags (8): props 0-3 -3.0u; 💰 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet; boosts 0/4 beat avg (0%), said +1.9 got -3.6
- teammate out (w/o) (80): props 8-9 -1.7u; boosts 39/63 beat avg (62%), said +3.1 got +2.4
- b2b 2nd night (9): props 1-1 -0.1u; boosts 4/7 beat avg (57%), said +2.6 got +1.7
- 2+ days rest (8): props 1-1 -0.1u; boosts 6/6 beat avg (100%), said +3.1 got +6.9
- soft D vs position (bottom 3) (9): props 1-1 -0.1u; boosts 3/7 beat avg (43%), said +3.6 got -1.2
- tough D vs position (top 3) (4): props 1-0 +0.9u; boosts 3/3 beat avg (100%), said +3.3 got +7.2
- D vs position: bottom half (35): props 4-8 -4.4u; boosts 9/23 beat avg (39%), said +3.1 got -1.1
- D vs position: top half (35): props 5-5 -0.5u; boosts 17/25 beat avg (68%), said +3.1 got +2.1
- high team total (46): props 5-8 -3.5u; boosts 15/33 beat avg (45%), said +3.4 got -0.3
- blowout risk (15): props 1-1 -0.1u; boosts 10/13 beat avg (77%), said +3.3 got +4.5
- 8+ pt underdog (25): props 0-1 -1.0u; boosts 13/24 beat avg (54%), said +3.3 got +2.2
- cold H2H (5+ PRA under avg vs this opp) (3): props 2-1 +0.8u
- hot H2H (5+ PRA over avg vs this opp) (10): props 1-1 -0.1u; boosts 5/8 beat avg (63%), said +3.7 got -0.1
- PRA picks (46): props 9-13 -4.8u; 💰 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet; boosts 13/23 beat avg (57%), said +4.6 got +3.0
- PRA board (top 10 of the slate) (18): props 8-10 -2.7u
- PRA board: your book softer than the market (💰) (4): props 1-3 -2.1u
- PRA board: market agrees (its chance 50%+) (13): props 5-8 -3.5u
- PRA board: market disagrees (under 50%) (5): props 3-2 +0.7u
- PRA over, star (avg 30+) (3): props 1-2 -1.1u
- PRA under, star (avg 30+) (3): props 2-1 +0.8u
- PRA over, role player (avg < 20) (5): props 1-4 -3.1u
- PRA under, role player (avg < 20) (3): props 1-2 -1.1u
- listed questionable / day-to-day / probable (1): props 0-1 -1.0u
- first game back (2): props 1-1 -0.1u
- star teammate back (5): props 2-3 -1.2u
- sent < 2h before tip (40): props 6-7 -1.5u; 💰 0-1 (0%), -1.0 units at the prices taken, promised +9.5% EV a bet; boosts 10/26 beat avg (38%), said +2.9 got -0.1
- sent 2h+ before tip (54): props 3-6 -3.3u; boosts 31/45 beat avg (69%), said +3.1 got +3.1
- Model vs market on 18 picks (log loss, lower = better): market only 0.705, 25% model 0.709, 50% model 0.720, 75% model 0.739, model only 0.765; best market only (small sample)
- Minutes: projected 24.0, played 23.8 (avg miss 5.4, 10 picks 8+ min short); per-minute rate 89% of projected
- Didn't play (void): 1/95 (1%); on a b2b 2nd night 0/9 (0%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 137 picks
- Projection boosts: 92/137 beat their average (67%); model said +2.8, got +3.1 per pick
NBA (model 2026-11-02-under-filter): 640 picks
- Projection boosts: 165/292 beat their average (57%); model said +3.0, got +2.0 per pick
- Prop lines: 157-144 (52%), -1.3 units at -110 (break-even 52.4%)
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

NBA by tag: 811 graded picks with tags logged
- no tags (56): props 10-17 -7.9u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 8/14 beat avg (57%), said +2.1 got +2.3
- teammate out (w/o) (611): props 135-115 +7.7u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 234/361 beat avg (65%), said +3.0 got +2.7
- b2b 2nd night (135): props 42-29 +9.2u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 36/64 beat avg (56%), said +3.1 got +1.4
- 2+ days rest (159): props 42-26 +12.2u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 59/91 beat avg (65%), said +3.0 got +2.6
- soft D vs position (bottom 3) (74): props 18-11 +5.4u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 27/45 beat avg (60%), said +3.3 got +1.9
- tough D vs position (top 3) (31): props 12-6 +4.9u; boosts 9/13 beat avg (69%), said +2.9 got +5.3
- D vs position: bottom half (263): props 66-55 +5.0u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 83/142 beat avg (58%), said +3.2 got +2.2
- D vs position: top half (183): props 50-40 +5.5u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 52/93 beat avg (56%), said +3.0 got +2.7
- high team total (389): props 79-65 +6.8u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 131/245 beat avg (53%), said +3.1 got +1.8
- blowout risk (121): props 26-20 +3.6u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 38/75 beat avg (51%), said +3.2 got +1.4
- 8+ pt underdog (204): props 41-32 +5.3u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 70/131 beat avg (53%), said +3.2 got +2.4
- cold H2H (5+ PRA under avg vs this opp) (61): props 19-16 +1.3u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (71): props 24-23 -1.2u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 14/24 beat avg (58%), said +3.7 got +2.6
- PRA picks (494): props 176-159 +1.0u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 94/144 beat avg (65%), said +4.5 got +3.8
- PRA board (top 10 of the slate) (267): props 144-123 +7.9u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (55): props 34-21 +9.9u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (156): props 88-68 +12.0u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (103): props 53-50 -1.8u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (25): props 13-12 -0.2u
- PRA under, star (avg 30+) (36): props 20-16 +2.2u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (51): props 22-29 -9.0u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (70): props 36-34 -1.3u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (18): props 5-6 -1.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (5): props 3-2 +0.7u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (16): props 5-9 -4.5u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (465): props 94-90 -4.6u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 160/266 beat avg (60%), said +2.8 got +1.9
- sent 2h+ before tip (346): props 94-77 +8.4u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 111/175 beat avg (63%), said +3.2 got +3.4
- Model vs market on 259 picks (log loss, lower = better): market only 0.690, 25% model 0.690, 50% model 0.700, 75% model 0.721, model only 0.756; best 25% model
- Minutes: projected 24.5, played 25.3 (avg miss 5.1, 62 picks 8+ min short); per-minute rate 96% of projected
- Didn't play (void): 24/835 (3%); on a b2b 2nd night 10/145 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 1054 graded, 0 pending, 26 void.
