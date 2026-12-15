# Data dictionary

This document records the confirmed model tables, key fields and analytical fields referenced by the report. It is not a complete column-by-column inventory of the original export; the exact source CSV is not included in this repository snapshot.

## `DimPlayer`

| Field | Description |
|---|---|
| `PlayerKey` | Surrogate player key used to relate player attributes to the fact table |
| `Age` | Player age used in age analysis |
| Player name field | Player display name; exact field name should be confirmed against the PBIP model before final publication |

## `FactPlayerSeasonStats`

| Field | Description |
|---|---|
| `PlayerKey` | Foreign key to `DimPlayer` |
| `ClubKey` | Foreign key to `DimClub` |
| `PositionKey` | Foreign key to `DimPosition` |
| `Minutes` | Playing time used for per-90 context and eligibility rules |
| `Goals per 90 minutes` | Exported goals-per-90 metric |
| `xG/90` | Expected goals per 90 |
| `Asts/90` | Assists per 90 |
| `OP-KP/90` | Open-play key passes per 90 |
| `xA/90` | Expected assists per 90 |
| `Drb/90` | Dribbles per 90 |
| `Pr passes/90` | Progressive passes per 90 |
| `OP-Crs A/90` | Open-play crosses attempted per 90 |
| `Tck R` | Tackles won per 90 field used by the model |
| `Poss Won/90` | Possession won per 90 |
| `Hdr %` | Aerial win percentage, stored as whole percentage values |
| `Shot/90` | Shots per 90 |
| `Transfer Value` | Text field in the current model |
| `Wage` | Text field in the current model |

## `DimClub`

Contains 95 club records. `ClubKey` is used as the club relationship key. The club display-name field is used to identify Barcelona in the role-based recruitment page; verify the exact column name in the final model.

## `DimLeague`

Contains 5 league records. `LeagueKey` is used to connect leagues to clubs.

## `DimPosition`

Contains 14 position records. `PositionKey` and the best-position label support position analysis and role mapping.

## `DimRolePosition`

Disconnected table with these role-to-position mappings:

| Role | Best Pos label | PositionKey |
|---|---|---:|
| Creative Midfielder | M(C) | 10 |
| Creative Midfielder | AM(C) | 12 |
| Attacking Winger | AM(R) | 2 |
| Attacking Winger | AM(L) | 1 |
| Creative Winger | AM(L) | 1 |
| Creative Winger | AM(R) | 2 |
| Target forward | ST | 9 |

The labels shown above are the values used in the entered mapping table. The role name `Target forward` is capitalised as entered in the model.

## Units and interpretation

- Per-90 fields are rates, not season totals.
- `Hdr %` stores whole percentage values such as 65, not decimal fractions such as 0.65. Do not multiply by 100 again.
- `Minutes` is the playing-time context for evaluating rates.
- `Transfer Value` and `Wage` remain text and should not be used in numeric aggregations until parsed and validated.
