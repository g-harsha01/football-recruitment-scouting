# Dataset notes

## Source

The project uses a consolidated Football Manager 2027 player export from a user's save.

Football Manager 2027 is the source of the current demonstration dataset, but the recruitment application is designed on a real-world football basis. The workflow—market analysis, position and role-based screening, per-90 performance comparison, adjustable thresholds and shortlist support—can be applied by a real recruitment department when populated with appropriate real-world player data. The project is therefore not limited to evaluating Football Manager players; the FM27 export is a practical proxy used to develop and demonstrate a transferable scouting analytics process.

The current FM27 data should not be treated as official real-world player data or as a guarantee of recruitment success. Real-world use requires replacing it with appropriately licensed, current data and adding contextual checks such as video scouting, tactical fit, availability, contract status, wages, injuries and live performance context.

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

To reproduce the analysis, create your own compatible export and replace the placeholder path in [`PowerBI/FMProject.SemanticModel/definition/expressions.tmdl`](../PowerBI/FMProject.SemanticModel/definition/expressions.tmdl), then adjust the Power Query transformations as needed.

## Known source/model caveats

- `Transfer Value` and `Wage` are text fields in the current model.
- Metric availability is determined by the export. Do not infer missing statistics.
- This is a single-season snapshot and does not support historical trend or consistency analysis.
