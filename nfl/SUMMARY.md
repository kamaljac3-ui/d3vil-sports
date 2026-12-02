# NFL bots: season review (updated 2026-12-02)

Ledger: `nfl/picks.json` (every graded pick), `nfl/delivery.json` (alerts sent per week). Graded by `nfl-lines/grade.js`.

## Week 12

| pick type | record | win % | units | closing line |
|---|---|---|---|---|
| Props model | 4-7 | 36.4% | -3.45u |  |
| Props 💰 stale | 2-2 | 50.0% | -0.25u |  |
| Lines 💰 stale | 0-1 | 0.0% | -1.00u | 0/1 beat close |
| Lines model ✅ | 0-0 | - | +0.00u |  |

Alerts delivered: lines 8/10 slots, props game-day checks 12/16 games.

## Season to date

| pick type | record | win % | units | closing line |
|---|---|---|---|---|
| Props model | 131-142 | 48.0% | -31.84u |  |
| Props 💰 stale | 17-18 | 48.6% | -2.48u |  |
| Lines 💰 stale | 1-4 | 20.0% | -0.70u | 3/5 beat close |
| Lines model ✅ | 21-22-2 | 48.8% | -4.21u | 5/45 beat close |

## By week

| week | Props model | Props 💰 stale | Lines 💰 stale | Lines model ✅ | lines alerts |
|---|---|---|---|---|---|
| 3 |  |  | 1-0 (+3.3u) |  | 1/5 |
| 4 | 1-4 (-3.1u) | 1-3 (-1.5u) |  | 9-2 (+6.2u) | 2/7 |
| 5 | 12-10 (-0.1u) |  |  | 6-11-2 (-5.8u) | 4/7 |
| 6 | 10-6 (+2.5u) |  | 0-2 (-2.0u) | 6-9 (-4.6u) | 7/7 |
| 7 | 12-8 (+3.5u) | 2-2 (-0.2u) |  |  | 7/7 |
| 8 | 24-23 (-2.8u) | 1-5 (-4.1u) |  |  | 6/6 |
| 9 | 24-21 (-0.7u) | 5-1 (+3.4u) |  |  | 7/7 |
| 10 | 29-39 (-16.7u) | 3-2 (+0.6u) |  |  | 7/7 |
| 11 | 15-24 (-11.1u) | 3-3 (-0.4u) | 0-1 (-1.0u) |  | 5/6 |
| 12 | 4-7 (-3.5u) | 2-2 (-0.2u) | 0-1 (-1.0u) |  | 8/10 |

## Week 12 picks

- L Props model: Josh Cameron Under 43.5 recYds (FanDuel -114) -1.00u
- L Props 💰 stale: Xavier Hutchinson Over 28.5 recYds (fanduel -114) -1.00u
- W Props 💰 stale: Marvin Harrison Jr. Over 25.5 recYds (fanduel -114) +0.88u
- void Props 💰 stale: Josh Cuevas Under 11.5 recYds (fanduel -114)
- void Props 💰 stale: Tee Higgins Over 4.5 rec (fanduel -122)
- L Props 💰 stale: Devaughn Vele Over 3.5 rec (fanduel +158) -1.00u
- W Props 💰 stale: Nico Collins Over 57.5 recYds (fanduel -114) +0.88u
- W Props model: Ja'Marr Chase Under 7.5 rec (FanDuel -110) +0.91u
- W Props model: Joe Burrow Under 284.5 passYds (FanDuel -114) +0.88u
- void Props model: Tee Higgins Under 67.5 recYds (FanDuel -114)
- void Props model: Tee Higgins Under 4.5 rec (FanDuel -108)
- W Props model: Ja'Marr Chase Under 91.5 recYds (FanDuel -114) +0.88u
- L Props model: Josh Cameron Under 43.5 recYds (FanDuel -114) -1.00u
- L Props model: 5-leg parlay +3057 -1.00u
- L Lines 💰 stale: TEN ML +700 (fanduel +700) -1.00u
- L Props model: Jerry Jeudy Under 2.5 rec (FanDuel -122) -1.00u
- L Props model: Harold Fannin Jr. Under 50.5 recYds (FanDuel -113) -1.00u
- L Props model: Harold Fannin Jr. Under 4.5 rec (FanDuel +104) -1.00u
- W Props model: Quinshon Judkins Under 60.5 rushYds (FanDuel -113) +0.88u
- L Props model: Deshaun Watson Under 206.5 passYds (FanDuel -113) -1.00u

## By tag (season, excluding the retired lines ✅ picks)

Every pick logs its situation since Oct 25, 2026 (nfl-props/context.js), tagged or not, so each angle has a "without" group. Closing-line value only exists for game lines (props have no free closing data).

| tag | picks | record | units | beat close | avg CLV (pts) | avg CLV (win prob) |
|---|---|---|---|---|---|---|
| cb_missing | 2 | 0-2 | -2.00u | 50% of 2 |  | 0.001 |
| qb_changed | 24 | 10-14 | -5.88u |  |  |  |
| questionable | 12 | 4-8 | -4.78u |  |  |  |
| teammate_out | 51 | 23-28 | -9.20u |  |  |  |
| wind_12_16 | 1 | 0-1 | -1.00u |  |  |  |
| wind_along_12 | 9 | 3-6 | -3.37u |  |  |  |
| wind_cross_12 | 5 | 3-2 | +0.75u |  |  |  |
| no tags (baseline) | 151 | 74-77 | -14.66u |  |  |  |
| logged before context (pre Oct 25) | 79 | 39-40 | -2.63u | 67% of 3 | 3.00 | 0.001 |

## By model version

| version | picks | record | units | beat close | avg CLV (pts) | avg CLV (win prob) |
|---|---|---|---|---|---|---|
| before versioning | 74 | 39-35 | +2.37u | 67% of 3 | 3.00 | 0.001 |
| lines-2026.10.24 | 2 | 0-2 | -2.00u | 50% of 2 |  | 0.001 |
| props-2026.10.24 | 237 | 110-127 | -35.40u |  |  |  |

Props snap share: projected 66% vs actual 69% on 195 picks; role misreads (off by 15+ points): 49.
