# Football Recruitment & Scouting Analytics

**Power BI portfolio project | Football data analytics | Recruitment decision support**

An interactive Power BI solution designed to help a football recruitment department explore the player market, evaluate players within positions, and identify potential recruitment candidates using transparent, role-specific performance criteria.

> **Project status:** Initial portfolio documentation and dashboard build snapshot. Recruitment Overview and Position Analysis are complete. Role-Based Recruitment is being developed. Further report pages and refinements will be added in later updates.

## Business problem

Recruitment teams need to identify players who fit a tactical requirement, not simply select the players with the largest raw totals. This project turns a consolidated Football Manager 2027 player export into a relational Power BI model and an interactive scouting report.

The report is designed to help answer questions such as:

- What does the available player market look like?
- Who performs well within a selected position?
- Which players meet a set of role-specific recruitment requirements?
- How do two players compare across relevant performance measures?
- What does an individual player's statistical profile reveal?

## Current dashboard

| Page | Purpose | Status |
|---|---|---|
| 01 - Recruitment Overview | Market overview, player distribution and standout performers | Complete |
| 02 - Position Analysis | Position-filtered rankings, percentiles and performance relationships | Complete |
| 03 - Role-Based Recruitment | Compare club reference players and filter external candidates using adjustable thresholds | In development |
| 04 - Player Comparison | Side-by-side player evaluation | Planned |
| 05 - Individual Scouting Profile | Detailed player profile | Planned |
| 06 - Recruitment Shortlist | Narrow down and retain recruitment targets | Planned |

Screenshots will be added to [`Screenshots/`](Screenshots/) as pages are finalised.

## Technology and methods

- Microsoft Power BI Desktop
- Power Query for data preparation
- DAX for measures, ranking, percentiles and dynamic calculations
- Relational data modelling with fact and dimension tables
- What-if parameters for adjustable recruitment thresholds
- Git and GitHub for version control and project documentation

## Data source and scope

The source is a Football Manager 2027 player export. The current extract represents the current save and current-season statistics. It is a single-season snapshot, not a multi-season historical dataset.

The transformed model contains 4,291 player records after removing 28 rows with blank player names from the initial 4,319-row export.

The original game export is not redistributed in this repository. Users should create their own export and check applicable game/data terms before sharing source data. The dashboard's results depend on the save, export scope and season data used.

## Data model

The model separates player, club, league and position attributes from player-season performance statistics.

| Table | Rows | Role |
|---|---:|---|
| `DimPlayer` | 4,291 | Player attributes and player key |
| `FactPlayerSeasonStats` | 4,291 | Player-season performance statistics and foreign keys |
| `DimClub` | 95 | Club lookup |
| `DimLeague` | 5 | League lookup |
| `DimPosition` | 14 | Position lookup |
| `Stg_FM27Players` | 4,291 | Staging query; load disabled |
| `DimRolePosition` | 7 mapping rows | Disconnected role-to-position mapping for recruitment logic |

The player fact table has one row per player in this current export. The player dimension and fact table are linked 1:1 on `PlayerKey`. Club, position and league filters flow through the model as documented in [`Documentation/Data-Model.md`](Documentation/Data-Model.md).

## Analytical approach

The project uses per-90 measures to make player output more comparable across different playing-time totals. It also applies a 900-minute eligibility threshold in selected rankings and recruitment candidate logic to reduce the influence of very small samples.

The Role-Based Recruitment page uses transparent threshold logic rather than a weighted composite score. A user selects a tactical role, reviews the club's reference players, and adjusts minimum values for the metrics relevant to that role. Candidates must meet all applicable thresholds and the playing-time requirement.

The initial role definitions and threshold values are documented in [`Documentation/Role-Based-Recruitment.md`](Documentation/Role-Based-Recruitment.md). These are analyst-configurable starting points, not universal scouting standards.

## Important analytical limitations

- The dataset represents one current-season snapshot. It cannot establish multi-season consistency, development trends or long-term performance stability.
- Per-90 rates do not remove all sample-size risk. The report uses a minimum-minutes rule in selected analyses, but scouting decisions still require context.
- Tactical role labels are analyst-defined mappings from the exported best-position field. They are not an objective classification of a player's full tactical ability.
- Statistical suitability is a screening aid, not a final recruitment recommendation. Video scouting, tactical fit, availability, contract, wages, injuries and other contextual information are outside the current dataset unless added separately.
- The current export's `Transfer Value` and `Wage` fields are text in the source model and should not be treated as clean numeric financial measures without additional parsing and validation.

## Repository structure

```text
football-recruitment-scouting/
├── README.md
├── .gitignore
├── PowerBI/
│   └── (Power BI PBIP project files to be added)
├── Screenshots/
│   └── (Final page screenshots to be added)
├── Dataset/
│   └── README.md
└── Documentation/
    ├── Data-Model.md
    ├── Data-Dictionary.md
    ├── DAX-Measures.md
    ├── Role-Based-Recruitment.md
    └── Project-Methodology.md
```

## How to explore

1. Review the screenshots and documentation.
2. Obtain or create a compatible FM27 player export.
3. Open the Power BI project once the PBIP files are added.
4. Refresh the model using your own source data, if the query paths and schema match.
5. Explore the report pages and interact with the role and metric slicers.

## Planned improvements

- Complete and validate the Role-Based Recruitment page.
- Add player comparison and individual scouting pages.
- Add a recruitment shortlist workflow.
- Add final report screenshots and a model diagram.
- Expand the data dictionary from the exact source export schema.
- Add PBIP report and semantic-model files.
- Complete final validation, documentation and presentation polish.

## Disclaimer

This is an independent portfolio and learning project. It is not affiliated with Sports Interactive or SEGA. Player ratings and statistics are derived from the user's own Football Manager save export and should not be interpreted as official real-world scouting data.
