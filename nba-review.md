# NBA weekly review

Updated 2026-11-29. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 20 picks (small sample: noise until ~100+)
- Projection boosts: 14/20 beat their average (70%); model said +2.6, got +2.4 per pick
NBA (model 2026-11-02-under-filter): 122 picks
- Projection boosts: 34/55 beat their average (62%); model said +3.2, got +3.7 per pick
- Prop lines: 30-30 (50%), -2.7 units at -110 (break-even 52.4%)
- Held-back unders (not sent): 0-1 (0%). Under 52.4% means cutting them helped.
- Game spreads (model 4+ pts off the line): 3-4 (43%), -1.3 units at -110; vs the close: our way 1, against 1, avg +0.0
NBA (model 0.5386256889658758): 1 picks (small sample: noise until ~100+)
- 💰 Stale prices (your book vs the sharp no-vig line): 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet

NBA by tag: 136 graded picks with tags logged
- no tags (6): props 1-2 -1.1u; 💰 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet; boosts 2/2 beat avg (100%), said +2.8 got +2.1
- teammate out (w/o) (105): props 19-23 -5.7u; boosts 38/63 beat avg (60%), said +3.1 got +2.1
- b2b 2nd night (16): props 6-4 +1.5u; boosts 3/6 beat avg (50%), said +3.1 got -0.8
- 2+ days rest (39): props 8-7 +0.3u; boosts 14/24 beat avg (58%), said +3.1 got +2.7
- soft D vs position (bottom 3) (23): props 6-3 +2.5u; boosts 11/14 beat avg (79%), said +2.8 got +4.1
- tough D vs position (top 3) (10): props 3-3 -0.3u; boosts 4/4 beat avg (100%), said +3.1 got +12.4
- D vs position: bottom half (78): props 20-18 +0.2u; boosts 25/40 beat avg (63%), said +3.3 got +3.8
- D vs position: top half (37): props 10-12 -2.9u; boosts 9/15 beat avg (60%), said +2.9 got +3.5
- high team total (96): props 18-18 -1.6u; boosts 39/60 beat avg (65%), said +3.1 got +3.9
- blowout risk (17): props 6-3 +2.5u; boosts 3/8 beat avg (38%), said +3.7 got -0.9
- 8+ pt underdog (33): props 9-8 +0.2u; boosts 7/16 beat avg (44%), said +3.6 got +1.7
- cold H2H (5+ PRA under avg vs this opp) (10): props 4-3 +0.6u; boosts 0/3 beat avg (0%), said +3.0 got -4.5
- hot H2H (5+ PRA over avg vs this opp) (9): props 4-3 +0.6u; boosts 0/2 beat avg (0%), said +2.5 got -3.1
- PRA picks (83): props 30-30 -2.7u; 💰 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet; boosts 12/22 beat avg (55%), said +4.8 got +3.9
- PRA board (top 10 of the slate) (52): props 29-23 +3.4u
- PRA board: your book softer than the market (💰) (10): props 8-2 +5.3u
- PRA board: market agrees (its chance 50%+) (29): props 15-14 -0.4u
- PRA board: market disagrees (under 50%) (21): props 12-9 +1.9u
- PRA over, star (avg 30+) (10): props 6-4 +1.5u
- PRA under, star (avg 30+) (1): props 1-0 +0.9u
- PRA over, role player (avg < 20) (10): props 4-6 -2.4u
- PRA under, role player (avg < 20) (17): props 6-11 -5.5u
- listed questionable / day-to-day / probable (3): props 2-1 +0.8u
- sent < 2h before tip (99): props 17-19 -3.5u; 💰 1-0 (100%), +0.9 units at the prices taken, promised +5.0% EV a bet; boosts 37/62 beat avg (60%), said +2.9 got +1.5
- sent 2h+ before tip (37): props 13-11 +0.8u; boosts 11/13 beat avg (85%), said +3.6 got +12.3
- Model vs market on 50 picks (log loss, lower = better): market only 0.690, 25% model 0.694, 50% model 0.709, 75% model 0.737, model only 0.781; best market only (small sample)
- Minutes: projected 25.3, played 26.4 (avg miss 4.4, 4 picks 8+ min short); per-minute rate 102% of projected
- Didn't play (void): 7/143 (5%); on a b2b 2nd night 1/17 (6%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 114 picks
- Projection boosts: 77/114 beat their average (68%); model said +2.8, got +2.8 per pick
NBA (model 2026-11-02-under-filter): 563 picks
- Projection boosts: 139/244 beat their average (57%); model said +3.0, got +2.3 per pick
- Prop lines: 146-130 (53%), +2.7 units at -110 (break-even 52.4%)
  - Closing line: close our way 13, against 9 of 23 (line avg +0.5, price -0.2 pts of implied chance on 9) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Held-back unders (not sent): 16-14 (53%). Under 52.4% means cutting them helped.
- 🎯 Parlays: 1-1, +11.4 units (promised chance 8% a parlay); legs won 7/9
- Game spreads (model 4+ pts off the line): 16-25 (39%), -10.5 units at -110; vs the close: our way 10, against 9, avg +0.2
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

NBA by tag: 717 graded picks with tags logged
- no tags (48): props 10-14 -4.9u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-10 (29%), -6.5 units at the prices taken, promised +4.7% EV a bet; boosts 8/10 beat avg (80%), said +2.3 got +4.6
- teammate out (w/o) (531): props 127-106 +9.4u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 195/298 beat avg (65%), said +3.0 got +2.8
- b2b 2nd night (126): props 41-28 +9.3u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 32/57 beat avg (56%), said +3.1 got +1.4
- 2+ days rest (151): props 41-25 +12.3u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 53/85 beat avg (62%), said +2.9 got +2.3
- soft D vs position (bottom 3) (65): props 17-10 +5.5u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 24/38 beat avg (63%), said +3.2 got +2.4
- tough D vs position (top 3) (27): props 11-6 +4.0u; boosts 6/10 beat avg (60%), said +2.7 got +4.8
- D vs position: bottom half (228): props 62-47 +9.4u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 74/119 beat avg (62%), said +3.2 got +2.8
- D vs position: top half (148): props 45-35 +5.9u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 35/68 beat avg (51%), said +3.0 got +2.9
- high team total (343): props 74-57 +10.3u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 116/212 beat avg (55%), said +3.1 got +2.1
- blowout risk (106): props 25-19 +3.7u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 28/62 beat avg (45%), said +3.2 got +0.7
- 8+ pt underdog (179): props 41-31 +6.3u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 57/107 beat avg (53%), said +3.2 got +2.5
- cold H2H (5+ PRA under avg vs this opp) (58): props 17-15 +0.5u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (61): props 23-22 -1.1u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 9/16 beat avg (56%), said +3.6 got +4.0
- PRA picks (448): props 167-146 +5.8u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-10 (29%), -6.5 units at the prices taken, promised +4.7% EV a bet; boosts 81/121 beat avg (67%), said +4.4 got +4.0
- PRA board (top 10 of the slate) (249): props 136-113 +10.6u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (51): props 33-18 +12.0u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (143): props 83-60 +15.4u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (98): props 50-48 -2.5u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (22): props 12-10 +0.9u
- PRA under, star (avg 30+) (33): props 18-15 +1.4u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (46): props 21-25 -5.9u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (67): props 35-32 -0.2u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (17): props 5-5 -0.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (3): props 2-1 +0.8u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (11): props 3-6 -3.3u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (425): props 88-83 -3.0u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-10 (29%), -6.5 units at the prices taken, promised +4.7% EV a bet; boosts 150/240 beat avg (63%), said +2.8 got +2.1
- sent 2h+ before tip (292): props 91-71 +11.7u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 80/130 beat avg (62%), said +3.2 got +3.5
- Model vs market on 241 picks (log loss, lower = better): market only 0.689, 25% model 0.689, 50% model 0.698, 75% model 0.719, model only 0.755; best 25% model
- Minutes: projected 24.6, played 25.5 (avg miss 5.1, 52 picks 8+ min short); per-minute rate 96% of projected
- Didn't play (void): 23/740 (3%); on a b2b 2nd night 10/136 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 953 graded, 0 pending, 25 void.
