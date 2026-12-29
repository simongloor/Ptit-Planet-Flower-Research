# KPI

This file lists potential KPI by name and defines them.

## How to Count
* Flowers are in contact if they are next to each other, orthogonally or diagonally.
* A mixed pair is one X and one O in contact.
* A free tile is an empty tile next to at least one flower of the pattern.
* "Per rare flower" means: divide the total by the number of X. This makes 3x3 fields and infinite rows comparable.
* For infinite rows, count one repeating section and ignore the row ends.

## Pattern KPI

### Contacts
| KPI | Definition | What it tests |
|---|---|---|
| Mixed contacts, orthogonal | Mixed pairs side by side, per rare flower | Do more possible pairs create more mixes? |
| Mixed contacts, diagonal | Mixed pairs touching at a corner, per rare flower | Do diagonal contacts work as well as orthogonal ones? |
| Same-color contacts | X-X and O-O pairs, counted separately, per rare flower | Do same-color pairs add clones? Mixed pairs can also create clones. |

### Space for Offspring
| KPI | Definition | What it tests |
|---|---|---|
| Free tiles | All free tiles, per rare flower | Does more space create more offspring? |
| Free tiles touching X | Free tiles next to at least one X, per rare flower | Does the offspring need to be next to the rare flower? |
| Free tiles touching both colors | Free tiles next to both flowers of a mixed pair, per rare flower | Does the offspring need to be next to both parents? |
| Free tiles per pair | Average number of free tiles next to at least one flower of a mixed pair | Does a pair fail if it has little space? |
| Free tile overlap | Average number of mixed pairs that can use the same free tile | Do pairs compete for the same tiles? |

### Cost
| KPI | Definition | What it tests |
|---|---|---|
| Filler flowers | Number of O per rare flower | How many common flowers does the pattern need? Do they add clones? |
| Area | Flowers plus free tiles, per rare flower | How much garden space does the pattern need? |

## Result KPI

These are measured in the game. The pattern KPI should explain them.

| KPI | Definition |
|---|---|
| Mixes per rare flower-day | Mixes / (number of X * days). This is the main target. |
| Clones per rare flower-day | Clones / (number of X * days) |

## Keep Constant During Tests

These are not KPI of a pattern, but they can change the results:
* Watering, including watering by visitors
* Number of mature flowers
* Total number of offspring per day, because a daily limit may exist
