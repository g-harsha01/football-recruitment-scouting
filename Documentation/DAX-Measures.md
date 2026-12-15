# DAX measure catalogue

This catalogue documents the measures created during the project. Field names and formulas should be compared with the current PBIP semantic model before publishing a final release.

## Market and playing-time measures

```dax
Total Players =
DISTINCTCOUNT(FactPlayerSeasonStats[PlayerKey])

Total Clubs =
DISTINCTCOUNT(FactPlayerSeasonStats[ClubKey])

Total Leagues =
COUNTROWS(DimLeague)

Average Player Age =
AVERAGE(DimPlayer[Age])

Average Minutes Played =
AVERAGE(FactPlayerSeasonStats[Minutes])

Players with 900+ Minutes =
CALCULATE(
    DISTINCTCOUNT(FactPlayerSeasonStats[PlayerKey]),
    FactPlayerSeasonStats[Minutes] >= 900
)

Players 900+ Minutes % =
DIVIDE([Players with 900+ Minutes], [Total Players], 0)
```

## Attacking and creative measures

```dax
Average Goals per 90 =
AVERAGE(FactPlayerSeasonStats[Goals per 90 minutes])

Average xG per 90 =
AVERAGE(FactPlayerSeasonStats[xG/90])

Average Assists per 90 =
AVERAGE(FactPlayerSeasonStats[Asts/90])

Average Key Passes per 90 =
AVERAGE(FactPlayerSeasonStats[OP-KP/90])

Average xA per 90 =
AVERAGE(FactPlayerSeasonStats[xA/90])

Average Dribbles per 90 =
AVERAGE(FactPlayerSeasonStats[Drb/90])

Average Shots per 90 =
AVERAGE(FactPlayerSeasonStats[Shot/90])

Average Progressive Passes per 90 =
AVERAGE(FactPlayerSeasonStats[Pr passes/90])

Average Crosses Attempted per 90 =
AVERAGE(FactPlayerSeasonStats[OP-Crs A/90])

Goals vs xG Difference =
[Average Goals per 90] - [Average xG per 90]
```

## Defensive and physical measures

```dax
Average Tackles Won per 90 =
AVERAGE(FactPlayerSeasonStats[Tck R])

Average Possession Won per 90 =
AVERAGE(FactPlayerSeasonStats[Poss Won/90])

Average Aerial Win % =
AVERAGE(FactPlayerSeasonStats[Hdr %])
```

`Average Aerial Win %` returns whole percentage values because the source field is stored as values such as 65. It should not be multiplied by 100.

## Weighted rate

```dax
Weighted Goals per 90 =
DIVIDE(
    SUMX(
        FactPlayerSeasonStats,
        FactPlayerSeasonStats[Goals per 90 minutes]
            * FactPlayerSeasonStats[Minutes]
    ),
    SUM(FactPlayerSeasonStats[Minutes])
)
```

This weights the per-90 rate by minutes rather than taking a simple average of player rates.

## High-scoring player measures

```dax
High Scoring Players =
CALCULATE(
    DISTINCTCOUNT(FactPlayerSeasonStats[PlayerKey]),
    FactPlayerSeasonStats[Minutes] >= 900,
    FactPlayerSeasonStats[Goals per 90 minutes] >= 0.30
)

High Scoring Players % =
DIVIDE([High Scoring Players], [Total Players], 0)
```

## Ranking and dynamic analysis

The report includes:
- `Player Goals Rank`
- `Eligible Player Goals Rank`
- `Striker Goals Rank`
- `Dynamic Position Goals Rank`
- `Selected Performance Metric`
- `Selected Metric Percentile`
- `Dynamic Metric Rank`
- `Position Goals 75th Percentile`
- `Player A Goals per 90`
- `Player B Goals per 90`

The ranking measures use `RANKX`, `ALLSELECTED`, eligibility filters and the selected metric to rank players within the relevant report context. The selected metric measure switches between the 12 metrics below.

### Dynamic metric selector values

1. Goals per 90
2. xG per 90
3. Shots per 90
4. Assists per 90
5. Key Passes per 90
6. xA per 90
7. Dribbles per 90
8. Progressive Passes per 90
9. Crosses Attempted per 90
10. Tackles Won per 90
11. Possession Won per 90
12. Aerial Win %

## Role matching

```dax
Selected Role Position Match =
VAR SelectedRole =
    SELECTEDVALUE(DimRolePosition[Role])

VAR CurrentPositionKey =
    VALUE(
        SELECTEDVALUE(FactPlayerSeasonStats[PositionKey])
    )

VAR MatchingPositions =
    CALCULATE(
        COUNTROWS(DimRolePosition),
        DimRolePosition[Role] = SelectedRole,
        DimRolePosition[PositionKey] = CurrentPositionKey
    )

RETURN
IF(
    NOT ISBLANK(SelectedRole)
        && MatchingPositions > 0,
    1,
    0
)
```

This measure checks whether the current player's position key is mapped to the selected role. The role mapping table is disconnected, so the measure performs the match explicitly.

## Role-based threshold logic

The report uses What-if parameters for minimum acceptable values. The initial criteria are documented in `Role-Based-Recruitment.md`.

The planned unified measure checks:
- selected role,
- the role's three applicable metric thresholds,
- a minimum playing-time requirement of 900 minutes.

It returns 1 for eligible candidates and 0 otherwise. Confirm the exact final DAX and generated What-if parameter measure names against the PBIP file before treating this as a validated release.
