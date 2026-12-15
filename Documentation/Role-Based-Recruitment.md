# Role-Based Recruitment

## Purpose

This page is designed as a simple analyst-controlled recruitment screening workflow. It does not calculate a weighted player score.

1. Select a tactical role.
2. Review Barcelona players mapped to that role and their statistics.
3. Adjust minimum thresholds for the role's relevant performance metrics.
4. View external players who meet every selected threshold.

The Barcelona table acts as a reference group. The candidate table excludes Barcelona and applies the same selected-role mapping.

## Role-to-position definitions

| Role | Included positions |
|---|---|
| Creative Midfielder | M(C), AM(C) |
| Attacking Winger | AM(R), AM(L) |
| Creative Winger | AM(L), AM(R) |
| Target forward | ST |

These are analyst-defined mappings from the export's Best Pos field. They are a practical screening definition, not a definitive statement of a player's tactical role.

## Initial threshold criteria

| Role | Metric | Initial minimum |
|---|---|---:|
| Creative Midfielder | Key Passes per 90 | 2.0 |
| | xA per 90 | 0.25 |
| | Progressive Passes per 90 | 5.0 |
| Attacking Winger | Goals per 90 | 0.30 |
| | xG per 90 | 0.30 |
| | Dribbles per 90 | 2.5 |
| Creative Winger | Key Passes per 90 | 1.5 |
| | xA per 90 | 0.20 |
| | Dribbles per 90 | 2.5 |
| Target forward | Goals per 90 | 0.30 |
| | xG per 90 | 0.30 |
| | Aerial Win % | 55 |

These values are initial configurable examples. They should be evaluated against the actual player distribution and the recruitment question. They are not externally validated benchmarks.

## What-if parameters

The page uses numeric What-if parameters to let an analyst adjust minimum thresholds. The current parameter set is:

| Parameter | Minimum | Maximum | Step | Initial value |
|---|---:|---:|---:|---:|
| Min Key Passes | 0 | 10 | 0.1 | 0 |
| Min xA per 90 | 0 | 1 | 0.05 | 0.25 |
| Min Progressive Passes | 0 | 15 | 0.5 | 5 |
| Min Dribbles per 90 | 0 | 10 | 0.1 | 2.5 |
| Min Goals per 90 | 0 | 1.5 | 0.05 | 0.30 |
| Min xG per 90 | 0 | 1.5 | 0.05 | 0.30 |
| Min Aerial Win % | 0 | 100 | 1 | 55 |

The key-pass parameter was created first with a default of zero and later intended to be adjusted to 2.0 for the Creative Midfielder test. Confirm the saved report's actual defaults before publication.

## Candidate eligibility

- Candidate must match a position mapped to the selected role.
- Candidate must not belong to Barcelona.
- Candidate must satisfy all three metric thresholds for the selected role.
- Candidate must have at least 900 minutes played.

The thresholds are combined with AND logic. Raising a threshold should never increase the candidate pool, assuming the rest of the filter context remains unchanged.

## Interpretation and limitations

This is a first-stage statistical screen. It does not account for age preference, contract status, transfer fee, wage budget, injuries, tactical video review or league-strength adjustment. Those could be added later if the data supports them and the page remains usable.

Per-90 metrics can be volatile for players with limited minutes. The 900-minute floor reduces but does not eliminate sample-size risk.
