# Test Series 02

Status: Completed

## Setups
The setups use different numbers of rare flowers. The goal is to see which pattern creates the most mixes per rare flower.

3x3 Fields:
* X Pattern:              5 copies, 5 rare flowers
* Plus Pattern - 1 Rare:  5 copies, 5 rare flowers
* Plus Pattern - 2 Rare:  5 copies, 10 rare flowers
* Y Pattern - 3 Rare:     5 copies, 15 rare flowers

Rows:
* X Pattern:              1 row, 10 rare flowers
* Simple Lines:           1 row, 10 rare flowers
* Alternating Pattern:    1 row, 10 rare flowers
* T Pattern:              1 row, 10 rare flowers
* Plus Pattern:           1 row, 10 rare flowers

## Test Conditions

* Species and colors: TBD
* Watering: 1 extra watering per day by an alt account, for all setups
* Caps are not measured as there are additional setups present on the planet.
* Start: Dec 24
* End: Jan 2

## Amount of Data

* Days: 10 (Dec 24 - Jan 2)
* Offspring: 172 (85 Mixes, 87 Clones)

## Results

Rates are per rare flower-day.

| Pattern | Rare flowers | Mixes | Clones | Mix rate | Clone rate |
|---|---|---|---|---|---|
| 3x3: Plus - 1 Rare | 5 | 8 | 11 | 0.16 | 0.22 |
| 3x3: X | 5 | 6 | 10 | 0.12 | 0.20 |
| 3x3: Plus - 2 Rare | 10 | 10 | 10 | 0.10 | 0.10 |
| 3x3: Y - 3 Rare | 15 | 7 | 11 | 0.05 | 0.07 |
| Rows: X | 10 | 16 | 12 | 0.16 | 0.12 |
| Rows: Simple Lines | 10 | 10 | 5 | 0.10 | 0.05 |
| Rows: Alternating | 10 | 8 | 12 | 0.08 | 0.12 |
| Rows: T | 10 | 10 | 11 | 0.10 | 0.11 |
| Rows: Plus | 10 | 10 | 5 | 0.10 | 0.05 |

The mix rates of the nine patterns do not differ significantly (p = 0.25). This does not prove that they are equal.

## Significance for KPI

Ratios compare the mix rates. The brackets show the 95% range. A range that includes 1 means that there may be no difference.

### Proven

* Mixed contacts, diagonal: Diagonal contacts are enough to create mixes. X and X rows have no orthogonal contacts, but created 22 mixes.
* Free tiles touching both colors: Not required. Simple Lines has none, but still created 10 mixes. This confirms Test Series 01.
* Same-color contacts: Not required for clones. X has none, but still created 10 clones. This confirms Test Series 01.

### Lacking Data Quality

* Number of rare flowers per field: More rare flowers do not seem to create more mixes. With 5 copies each, 1, 2 and 3 rare flowers created 8, 10 and 7 mixes. Plus - 1 Rare is likely better per rare flower than Y: 3.4x (1.2 - 9.5).
* Mixed contacts, orthogonal vs. diagonal: No difference visible. X vs. Plus - 1 Rare: 0.75x (0.3 - 2.2).
* Mixed contacts, number: No benefit visible. Alternating (4) vs. Simple Lines (3): 0.8x (0.3 - 2.0). The difference in contacts is too small for a good test.
* Same-color contacts: No additional clones visible. Plus - 1 Rare (4 O-O) created 11 clones, X (no O-O) created 10.
* Free tiles: No benefit visible. Plus rows (3) vs. Simple Lines (2): 1.0x (0.4 - 2.4).
* Free tile overlap and filler flowers: No effect visible. X (1.8 overlap, 4 filler) vs. X rows (4.57 overlap, 2 filler): 0.75x (0.3 - 1.9).
* Total offspring: May depend on the number of flowers, not on their arrangement. All patterns created 0.06 - 0.10 offspring per planted flower per day (rare and filler). Test Series 01 does not fit this: Pair (2 flowers) and Enclosed (9 flowers) created 10 and 11 offspring.

Free tiles and filler flowers mostly increase together in these patterns, so their effects cannot be separated.

### Not Answered

* Rule: A rare flower can create more than one offspring per day. The results were counted per pattern, not per copy. X created 3 mixes on Dec 28, but they may come from different copies.

## Next Step

[Test Series 03](Test_Series_03.md) compares the number of parents and free tiles with fewer patterns and more copies.
