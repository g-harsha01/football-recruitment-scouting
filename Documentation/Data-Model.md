# Data model

## Design overview

The original consolidated player export was transformed into separate logical tables to reduce repeated descriptive attributes and make filtering and analysis easier to manage.

## Tables and grain

| Table | Rows | Grain | Purpose |
|---|---:|---|---|
| `Stg_FM27Players` | 4,291 | One exported player row | Staging/query preparation; load disabled |
| `DimPlayer` | 4,291 | One row per player | Player attributes and surrogate `PlayerKey` |
| `FactPlayerSeasonStats` | 4,291 | One player in the current-season export | Performance statistics and dimension keys |
| `DimClub` | 95 | One row per club | Club lookup |
| `DimLeague` | 5 | One row per league | League lookup |
| `DimPosition` | 14 | One row per exported best position | Position lookup |
| `DimRolePosition` | 7 | One role-position mapping | Disconnected mapping used by role recruitment logic |

## Relationships

| One side | Many/one side | Cardinality | Direction |
|---|---|---|---|
| `DimPlayer[PlayerKey]` | `FactPlayerSeasonStats[PlayerKey]` | 1:1 | Both (Power BI enforces bidirectional filtering for this 1:1 relationship in this model) |
| `DimClub[ClubKey]` | `FactPlayerSeasonStats[ClubKey]` | 1:* | Single |
| `DimPosition[PositionKey]` | `FactPlayerSeasonStats[PositionKey]` | 1:* | Single |
| `DimLeague[LeagueKey]` | `DimClub[LeagueKey]` | 1:* | Single |

The intended league filter path is:

`DimLeague` → `DimClub` → `FactPlayerSeasonStats`

`DimRolePosition` is intentionally disconnected. DAX measures read the selected role and map its position keys to the current player's position.

## Keys

- `PlayerKey` is a surrogate key created for the player dimension.
- `ClubKey`, `LeagueKey` and `PositionKey` support the corresponding lookup relationships.
- `DimRolePosition[PositionKey]` maps role rows to `DimPosition[PositionKey]`; it is not a relationship key in the model.

## Position key mapping

| Best position | PositionKey |
|---|---:|
| AM (L) | 1 |
| AM (R) | 2 |
| D (L) | 3 |
| D (C) | 4 |
| DM | 5 |
| GK | 6 |
| D (R) | 7 |
| WB (L) | 8 |
| ST (C) | 9 |
| M (C) | 10 |
| M (R) | 11 |
| AM (C) | 12 |
| WB (R) | 13 |
| M (L) | 14 |

## Data model considerations

- The current extract has one player record per player, so the player dimension and player-season fact table both contain 4,291 rows.
- The player-to-fact relationship is 1:1 in this particular snapshot. If the project later incorporates multiple seasons, the fact grain and relationship design should be revisited.
- The league is connected through club rather than directly to the player fact table.
- The role mapping table remains disconnected so a role slicer can drive custom DAX logic without introducing an ambiguous physical relationship.
