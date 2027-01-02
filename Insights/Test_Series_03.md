# Test Series 03

Status: Planned

## Goal

Find out if a rare flower creates more mixes when it has more parents (filler flowers touching it) or more free tiles around the pattern.

## Setups

See [Pattern.md](../Goal/Pattern.md) for the patterns. All of them use one rare flower per copy.

| Setup | Step | Copies | Rare flowers | Filler flowers | Parents touching X | Free tiles, orthogonal | Free tiles, all |
|---|---|---|---|---|---|---|---|
| Pair | 1 | 15 | 15 | 15 | 1 | 6 | 10 |
| X Pattern | 1 | 15 | 15 | 60 | 4 | 12 | 20 |
| X Pattern - Walled | 2 | 15 | 15 | 60 | 4 | 6 | 14 |

12 setups each.

"Free tiles, orthogonal" counts the free tiles that are side by side with at least one flower of the pattern.

* Step 1: Compare Pair and X Pattern.
* Step 2: Add X Pattern - Walled, only if X Pattern creates clearly more mixes than Pair. Keep the other two setups running, so that all three are compared on the same days.

## Test Conditions

* Species and colors: TBD, the same for all setups
* Watering: 1 extra watering per day by an alt account, for all setups
* Copies do not touch each other and do not share free tiles.
* Only count days on which all flowers are mature.

## What to Record

For each day and each copy:
* Number of mixes
* Number of clones: rare and filler
* Check whether there is any diagonal offspring
* Check whether there is ever more than one offspring per pattern

Rules we might learn about:
* A rare flower can create more than one offspring per day: Shown if one copy creates 2 or more mixes on the same day.
* New flowers can appear diagonally: Shown if an offspring is only diagonal to the flowers of its copy, for example at a corner of a Pair.
* Each flower can only be used in one spawn.

## How to Read the Results

Compare the mixes per rare flower-day.

Step 1:
* Pair and X Pattern are about the same: Neither more parents nor more free tiles help noticeably. Pair is the better pattern, because it needs less filler and space.
* X Pattern is better: Parents or free tiles help. Continue with step 2.

Step 2:
* X Pattern - Walled is better than Pair: More parents help. The orthogonal free tiles are the same.
* X Pattern is better than X Pattern - Walled: More free tiles help. The parents are the same.

## Amount of Data

* Planned: At least 15 days. This should show a 4x difference in mixes. A 2x difference needs about 3 to 4 weeks.
* Days: TBD
* Offspring: TBD

## Results

TBD

## Significance for KPI

### Proven

TBD

### Lacking Data Quality

TBD
