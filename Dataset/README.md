# Dataset notes

## Source

The project uses a consolidated Football Manager 2027 player export from a user's save.

## Scope

- Export scope: current save
- Statistics period: current season
- Historical season data: not available in this export
- Additional export capability: no

## Record preparation

The initial export contained 4,319 rows. Twenty-eight rows with blank player names were removed, leaving 4,291 player records.

The resulting player dataset contains one record per player for this current export. The transformed Power BI model contains a player dimension and a player-season statistics fact table.

## Data redistribution

The original game export is intentionally not included. Do not assume that a source file can be redistributed merely because it was exported locally. Check the applicable game terms and data rights before publishing raw data.

To reproduce the analysis, create your own compatible export and adjust the Power Query source path and transformations as needed.

## Known source/model caveats

- `Transfer Value` and `Wage` are text fields in the current model.
- Metric availability is determined by the export. Do not infer missing statistics.
- This is a single-season snapshot and does not support historical trend or consistency analysis.
