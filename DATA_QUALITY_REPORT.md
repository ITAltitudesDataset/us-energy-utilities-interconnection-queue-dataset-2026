# Data Quality Report

This report summarizes validation checks on the prepared 38,201-row U.S. generation interconnection queue extract.

## Coverage snapshot

- Records: 38,201
- Original source fields: 30
- Transmission-provider entities: 57
- State/area codes: 52
- Regions: 9
- Queue-entry years: 1995–2025

## Completeness observations

Two descriptive fields are notably sparse in the prepared extract:

- `project_name`: approximately 65.7% missing.
- `developer`: approximately 77.8% missing.

Missing values should be handled explicitly in analysis. Do not interpret an absent project or developer name as evidence that a project does not exist.

## Duplicate checks

- No exact duplicate full rows were identified.
- 135 repeated `entity + q_id` key pairs were observed, involving 270 rows.
- These repeated key pairs were retained in the prepared extract and were not automatically deduplicated.

Users should inspect the source context before treating repeated keys as errors or independent projects.

## Interpretation cautions

Queue records are requests, not completed facilities. Status values and other source fields should be interpreted using the original source definitions. This is a historical snapshot, not a live queue feed.

## Recommended handling

1. Preserve original source field values when building reproducible analyses.
2. Profile missingness before filtering records.
3. Do not collapse repeated `entity + q_id` keys without a documented rule.
4. Validate current project status with primary sources before operational or investment use.

Prepared by IT Altitudes Inc. based on the cited LBNL/GridTracker source extract.