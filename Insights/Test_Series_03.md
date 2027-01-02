# Test Series 03

Status: Planned

## Goal

Find out if a rare flower creates more mixes when it has more parents (filler flowers touching it) or more free tiles around the pattern.

## Setups
See [Pattern.md](../Goal/Pattern.md) for the patterns. All of them use one rare flower per copy.

There are two sets of setups. The blue setups produce blue rarity mixes, the stellar setups produce stellar rarity mixes.

"Free tiles, orthogonal" counts the free tiles that are side by side with at least one flower of the pattern.

### Blue Setups

* Rare flower (X): grey
* Filler flower (O): grey
* Mixes: blue
* Clones: grey

| Setup | Copies | Rare flowers | Filler flowers | Parents touching X | Free tiles, orthogonal | Free tiles, all |
|---|---|---|---|---|---|---|
| Pair | 12 | 12 | 12 | 1 | 6 | 10 |
| X Pattern | 12 | 12 | 48 | 4 | 12 | 20 |
| X Pattern - Walled | 12 | 12 | 48 | 4 | 6 | 14 |

What we want to learn:
* Pair vs. X Pattern: Do more parents and more free tiles together create more mixes?
* Pair vs. X Pattern - Walled: Do more parents create more mixes?
* X Pattern vs. X Pattern - Walled: Do more free tiles create more mixes?

Order:
* Step 1: Compare Pair and X Pattern.
* Step 2: Add X Pattern - Walled, only if X Pattern creates clearly more mixes than Pair. Keep the other two setups running, so that all three are compared on the same days.

### Stellar Setups

* Rare flower (X): purple
* Filler flower (O): grey
* Mixes: stellar
* Clones: purple (rare) or grey (filler)

| Setup | Copies | Rare flowers | Filler flowers | Parents touching X | Free tiles, orthogonal | Free tiles, all |
|---|---|---|---|---|---|---|
| Pair | 10 | 10 | 10 | 1 | 6 | 10 |
| X Pattern | 10 | 10 | 40 | 4 | 12 | 20 |

What we want to learn:
* Pair vs. X Pattern: Is the result the same as in the blue setups? Purple and stellar flowers seem to be less affected by the caps.
* Stellar vs. blue setups: Does a higher rarity of the rare flower change the share of mixes?
* Caps: Is the cap separate for each tier? Only the blue setups create blue flowers, but both sets create grey ones.

Order:
* Both setups start together with step 1 of the blue setups.

## Test Conditions

* Blue setups: The same species for all setups, both parents are grey. Species: TBD
* Blue setups, colors: Every pattern uses the same colors. Start with 5 copies orange (X) and white (O), 5 white and orange, 1 red and white, 1 white and red. Color changes are planned, see the tracking file.
* Stellar setups: Skye Blue (X, purple) and White (O, grey). Species: TBD
* Stellar setups: Remove new flowers every day, so that there are always 20 purple flowers. Do not change the layout during the series.
* Watering: 1 extra watering per day by an alt account, for all setups
* Copies do not touch each other and do not share free tiles.
* Only count days on which all flowers are mature.

## What to Record

For each day and each copy:
* Number of mixes
* Number of clones: rare and filler
* Check whether there is any diagonal offspring
* Check whether there is ever more than one offspring per pattern

For each day on the whole planet:
* Number of new grey, blue, purple and stellar flowers, to compare with the caps in [Rules.md](Rules.md)

Rules we might learn about:
* A rare flower can create more than one offspring per day: Shown if one copy creates 2 or more mixes on the same day.
* New flowers can appear diagonally: Shown if an offspring is only diagonal to the flowers of its copy, for example at a corner of a Pair.
* Each flower can only be used in one spawn.

## How to Read the Results

Compare the mixes per rare flower-day. Evaluate the blue setups and the stellar setups separately.

Use the clones with care: Grey clones of all setups, including the stellar setups, count towards the same grey cap.
On days with 10 blue flowers, the blue setups compete for the same cap. Their mixes can still be compared with each other, but the rates are too low.
On days with 5 stellar flowers, the same may apply to the stellar setups.

Step 1:
* Pair and X Pattern are about the same: Neither more parents nor more free tiles help noticeably. Pair is the better pattern, because it needs less filler and space.
* X Pattern is better: Parents or free tiles help. Continue with step 2.

Step 2:
* X Pattern - Walled is better than Pair: More parents help. The orthogonal free tiles are the same.
* X Pattern is better than X Pattern - Walled: More free tiles help. The parents are the same.

## Amount of Data

* Planned: At least 15 days. This should show a 4x difference in mixes. A 2x difference needs about 4 weeks.
* Days: TBD
* Offspring: TBD

## Results

TBD

## Significance for KPI

### Proven

TBD

### Lacking Data Quality

TBD
