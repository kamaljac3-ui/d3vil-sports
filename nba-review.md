# NBA weekly review

Updated 2026-12-17. Ledger: `nba.json` on this branch. Read with `nba-edges/LEARNINGS.md` on main.

## Last 7 days

NBA (model nba-news): 35 picks (small sample: noise until ~100+)
- Projection boosts: 22/35 beat their average (63%); model said +2.5, got +1.3 per pick
NBA (model 2026-11-02-under-filter): 69 picks (small sample: noise until ~100+)
- Projection boosts: 33/41 beat their average (80%); model said +3.4, got +4.2 per pick
- Prop lines: 7-10 (41%), -3.6 units at -110 (break-even 52.4%)
- Held-back unders (not sent): 1-0 (100%). Under 52.4% means cutting them helped.
- Game spreads (model 4+ pts off the line): 4-7 (36%), -3.4 units at -110; vs the close: our way 3, against 4, avg +0.0

NBA by tag: 90 graded picks with tags logged (small sample: noise until ~100+)
- no tags (1): props 0-1 -1.0u
- teammate out (w/o) (78): props 4-4 -0.4u; boosts 49/70 beat avg (70%), said +3.0 got +2.8
- b2b 2nd night (5): props 1-0 +0.9u; boosts 3/4 beat avg (75%), said +2.9 got +3.0
- 2+ days rest (18): props 1-1 -0.1u; boosts 12/16 beat avg (75%), said +3.9 got +4.4
- soft D vs position (bottom 3) (4): props 1-0 +0.9u; boosts 2/3 beat avg (67%), said +2.7 got +5.3
- tough D vs position (top 3) (6): props 0-1 -1.0u; boosts 5/5 beat avg (100%), said +3.7 got +3.7
- D vs position: bottom half (22): props 2-2 -0.2u; boosts 16/18 beat avg (89%), said +3.1 got +5.2
- D vs position: top half (33): props 3-7 -4.3u; boosts 17/23 beat avg (74%), said +3.7 got +3.4
- high team total (63): props 4-5 -1.4u; boosts 35/54 beat avg (65%), said +3.1 got +2.3
- blowout risk (11): boosts 8/11 beat avg (73%), said +2.6 got +1.5
- 8+ pt underdog (16): props 0-1 -1.0u; boosts 12/15 beat avg (80%), said +3.0 got +2.9
- cold H2H (5+ PRA under avg vs this opp) (1): props 0-1 -1.0u
- hot H2H (5+ PRA over avg vs this opp) (7): props 1-1 -0.1u; boosts 4/5 beat avg (80%), said +3.5 got +8.4
- PRA picks (37): props 5-9 -4.5u; boosts 18/23 beat avg (78%), said +4.5 got +4.2
- PRA board (top 10 of the slate) (10): props 4-6 -2.4u
- PRA board: your book softer than the market (💰) (1): props 1-0 +0.9u
- PRA board: market agrees (its chance 50%+) (3): props 3-0 +2.7u
- PRA board: market disagrees (under 50%) (6): props 1-5 -4.1u
- PRA over, star (avg 30+) (3): props 1-2 -1.1u
- PRA under, star (avg 30+) (1): props 0-1 -1.0u
- PRA over, role player (avg < 20) (4): props 2-2 -0.2u
- star teammate back (1): props 0-1 -1.0u
- sent < 2h before tip (29): props 4-6 -2.4u; boosts 13/19 beat avg (68%), said +2.5 got +3.6
- sent 2h+ before tip (61): props 1-3 -2.1u; boosts 42/57 beat avg (74%), said +3.2 got +2.6
- Model vs market on 9 picks (log loss, lower = better): market only 0.677, 25% model 0.694, 50% model 0.723, 75% model 0.768, model only 0.834; best market only (small sample)
- Minutes: projected 23.1, played 24.8 (avg miss 4.8, 5 picks 8+ min short); per-minute rate 92% of projected
- Didn't play (void): 8/98 (8%); on a b2b 2nd night 0/5 (0%)

## Season (by model version when there's more than one)

NBA (model pre-2026-10-24): 130 picks
- Projection boosts: 11/19 beat their average (58%); model said +2.1, got +1.2 per pick
- Prop lines: 65-46 (59%), +13.1 units at -110 (break-even 52.4%)
NBA (model nba-news): 174 picks
- Projection boosts: 116/174 beat their average (67%); model said +2.7, got +2.8 per pick
NBA (model 2026-11-02-under-filter): 740 picks
- Projection boosts: 209/350 beat their average (60%); model said +3.1, got +2.2 per pick
- Prop lines: 170-162 (51%), -7.5 units at -110 (break-even 52.4%)
  - Closing line: close our way 13, against 9 of 23 (line avg +0.5, price -0.2 pts of implied chance on 9) (beating the close is the early sign of a real edge; closes before 2026-11-01 were taken in the same run as the pick, so they read 0)
- Held-back unders (not sent): 17-14 (55%). Under 52.4% means cutting them helped.
- 🎯 Parlays: 1-1, +11.4 units (promised chance 8% a parlay); legs won 7/9
- Game spreads (model 4+ pts off the line): 22-34 (39%), -14.0 units at -110; vs the close: our way 14, against 13, avg +0.2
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

NBA by tag: 934 graded picks with tags logged
- no tags (61): props 11-21 -11.0u, close our way 0, against 0 of 1 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 8/14 beat avg (57%), said +2.1 got +2.3
- teammate out (w/o) (710): props 142-122 +7.1u, close our way 10, against 7 of 33 (line avg +0.2, price +0.2 pts of implied chance on 7); boosts 293/446 beat avg (66%), said +3.0 got +2.7
- b2b 2nd night (140): props 43-29 +10.1u, close our way 1, against 4 of 11 (line avg -0.1, price -1.6 pts of implied chance on 2); boosts 39/68 beat avg (57%), said +3.1 got +1.5
- 2+ days rest (208): props 49-35 +9.5u, close our way 4, against 2 of 6 (line avg +0.7, price +1.3 pts of implied chance on 3); boosts 82/124 beat avg (66%), said +3.1 got +2.6
- soft D vs position (bottom 3) (78): props 19-11 +6.3u, close our way 4, against 1 of 5 (line avg +1.2, price -1.0 pts of implied chance on 2); boosts 29/48 beat avg (60%), said +3.2 got +2.1
- tough D vs position (top 3) (41): props 13-7 +4.8u; boosts 14/21 beat avg (67%), said +3.0 got +3.5
- D vs position: bottom half (296): props 68-60 +1.8u, close our way 6, against 3 of 9 (line avg +0.7, price +0.6 pts of implied chance on 4); boosts 106/168 beat avg (63%), said +3.2 got +2.5
- D vs position: top half (236): props 59-52 +1.6u, close our way 2, against 2 of 4 (line avg +0.3, price -2.2 pts of implied chance on 1); boosts 73/125 beat avg (58%), said +3.1 got +2.6
- high team total (470): props 84-74 +2.4u, close our way 4, against 4 of 11 (line avg +0.2, price -1.4 pts of implied chance on 2); boosts 175/312 beat avg (56%), said +3.1 got +1.9
- blowout risk (135): props 26-20 +3.6u, close our way 5, against 3 of 13 (line avg +0.4, price +0.2 pts of implied chance on 4); boosts 46/89 beat avg (52%), said +3.1 got +1.2
- 8+ pt underdog (233): props 44-34 +6.0u, close our way 6, against 3 of 11 (line avg +0.6, price -1.4 pts of implied chance on 4); boosts 86/155 beat avg (55%), said +3.2 got +2.3
- cold H2H (5+ PRA under avg vs this opp) (63): props 19-18 -0.7u, close our way 2, against 0 of 3 (line avg +0.3, price +1.3 pts of implied chance on 1); boosts 12/26 beat avg (46%), said +2.7 got +0.6
- hot H2H (5+ PRA over avg vs this opp) (79): props 25-25 -2.3u, close our way 1, against 1 of 3 (line avg +1.0, price -0.6 pts of implied chance on 1); boosts 18/29 beat avg (62%), said +3.6 got +3.6
- PRA picks (552): props 187-176 -6.0u, close our way 15, against 9 of 28 (line avg +0.4, price -0.1 pts of implied chance on 10); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 116/174 beat avg (67%), said +4.5 got +3.8
- PRA board (top 10 of the slate) (289): props 153-136 +3.1u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10)
- PRA board: your book softer than the market (💰) (57): props 35-22 +9.8u, close our way 3, against 2 of 6 (line avg +0.3, price -2.7 pts of implied chance on 1)
- PRA board: market-only pick (2): props 2-0 +1.8u
- PRA board: market agrees (its chance 50%+) (165): props 92-73 +10.6u, close our way 9, against 4 of 14 (line avg +0.6, price -0.8 pts of implied chance on 5)
- PRA board: market disagrees (under 50%) (115): props 58-57 -4.3u, close our way 6, against 5 of 12 (line avg +0.3, price +0.6 pts of implied chance on 5)
- PRA over, star (avg 30+) (29): props 15-14 -0.4u
- PRA under, star (avg 30+) (37): props 20-17 +1.2u, close our way 1, against 2 of 3 (line avg -0.3)
- PRA over, role player (avg < 20) (61): props 28-33 -7.5u, close our way 1, against 2 of 4 (line avg +0.3, price -0.8 pts of implied chance on 2)
- PRA under, role player (avg < 20) (70): props 36-34 -1.3u, close our way 6, against 1 of 8 (line avg +0.8, price +2.8 pts of implied chance on 2)
- listed questionable / day-to-day / probable (18): props 5-6 -1.5u; boosts 3/7 beat avg (43%), said +2.6 got -0.0
- first game back (5): props 3-2 +0.7u, close our way 1, against 0 of 1 (line avg +1.0)
- star teammate back (17): props 5-10 -5.5u; boosts 0/2 beat avg (0%), said +2.2 got -2.2
- sent < 2h before tip (524): props 104-104 -9.5u, close our way 0, against 0 of 18 (line avg +0.0); 💰 4-11 (27%), -7.5 units at the prices taken, promised +5.0% EV a bet; boosts 186/301 beat avg (62%), said +2.8 got +2.0
- sent 2h+ before tip (410): props 95-80 +6.4u, close our way 15, against 9 of 26 (line avg +0.5, price -0.1 pts of implied chance on 10); boosts 153/235 beat avg (65%), said +3.2 got +3.1
- Model vs market on 280 picks (log loss, lower = better): market only 0.691, 25% model 0.692, 50% model 0.703, 75% model 0.725, model only 0.761; best market only
- Minutes: projected 24.4, played 25.2 (avg miss 5.2, 72 picks 8+ min short); per-minute rate 95% of projected
- Didn't play (void): 32/966 (3%); on a b2b 2nd night 10/150 (7%)

## How much to trust it

- Under ~100 graded picks a group is noise. Closing-line value (did the line move our way after the alert?) settles faster than W-L: about 50 picks with a close.
- A tag only matters against the "no tags" row in the same table, and only if it holds week after week.
- 1192 graded, 0 pending, 35 void.
