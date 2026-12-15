# Project methodology and development notes

## Business framing

The project simulates a football club recruitment analytics workflow. The dashboard is intended to support market exploration, position-level evaluation and role-based candidate screening.

## Development approach

The project is being built incrementally in Power BI Desktop. Concepts are introduced when they are required by the report rather than taught as disconnected exercises.

### Data preparation and modelling

- Started with one consolidated FM27 export.
- Removed 28 rows with blank player names.
- Retained 4,291 player records.
- Created a staging query and separate player, club, league, position and player-statistics tables.
- Created surrogate keys and model relationships.
- Kept the role-to-position table disconnected for DAX-driven mapping.

### DAX and analytics

Measures were created for market size, playing time, per-90 performance, rankings, percentiles and dynamic metric selection.

A 900-minute eligibility threshold is used in selected ranking and recruitment logic to reduce the effect of small samples.

### Visualisation

The report uses a dark Blaugrana-inspired theme:

| Element | Hex |
|---|---|
| Page background | `#10131D` |
| Visual/card background | `#1B2030` |
| Garnet | `#A50044` |
| Blue | `#004D98` |
| Gold | `#EDBB00` |
| Main text | `#F4F5F8` |
| Secondary text | `#AAB2C5` |

Canvas ratio: 16:9.

## Current report pages

### 01 - Recruitment Overview

Purpose: provide a market-level overview.

Confirmed components:
- Total Players: 4,291
- Total Clubs: 95
- Total Leagues: 5
- Average Player Age: 23.08
- Player distribution by position, league and age
- Top 10 standout players table using eligible goals ranking

### 02 - Position Analysis

Purpose: compare players within a selected position.

Confirmed components:
- Position slicer
- Dynamic metric slicer with 12 metrics
- Ranked player table
- Dynamic metric percentile and rank
- Goals versus xG scatter plot
- Key passes versus xA scatter plot

Players below 900 minutes remain visible in the scatter plots, with minutes available as tooltip context. Ranking and percentile logic uses the relevant eligibility rules.

### 03 - Role-Based Recruitment

Purpose: compare Barcelona's reference players with external recruitment candidates.

Confirmed components:
- Role slicer
- Disconnected role-position mapping
- Barcelona reference table
- Recruitment Candidates table
- What-if threshold parameters
- Key-pass threshold test successfully applied to the candidate table

The unified multi-role threshold measure is the intended next implementation and should be tested in the report before release.

## Known limitations

- Current-season-only data.
- No historical performance consistency analysis.
- Transfer Value and Wage are text.
- Role definitions are manually specified.
- The report is not a complete transfer decision system; it is a statistical screening and analysis tool.

## Next development milestones

1. Complete and test the unified role-threshold measure.
2. Improve threshold slicer visibility by role.
3. Complete Page 3 layout and validation.
4. Build Player Comparison.
5. Build Individual Scouting Profile.
6. Build Recruitment Shortlist.
7. Capture final screenshots and validate all interactions.
8. Save and add PBIP files.
9. Update documentation and repository.
