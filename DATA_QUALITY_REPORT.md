# Data Quality Report — Full Dataset

The following checks are reported in the IT Altitudes buyer workbook for the 38,201-record queue extract. They are structural checks, not independent validation of each project.

| Check | Result |
|---|---:|
| Source records | 38,201 |
| Original source fields | 30 |
| Exact duplicate full rows | 0 |
| Repeated `entity + q_id` pairs | 135 pairs |
| Rows covered by repeated key pairs | 270 |
| Transmission entities | 57 |
| State/area codes | 52 |
| Missing `project_name` | 65.7% |
| Missing `developer` | 77.8% |
| Queue-entry year range | 1995–2025 |
| Distinct status values | 5 |

## Interpretation

The source codebook suggests `entity + q_id` as a unique identifier, but the prepared extract contains 135 repeated pairs covering 270 rows. These were retained rather than automatically deduplicated. Repeated keys are not necessarily exact duplicate records.

Project name and developer fields are substantially incomplete. Do not interpret blanks as zero or as proof that a project does not exist. The source reports five status values: active, withdrawn, operational, suspended and unknown.

## Recommended handling

1. Preserve original field values and document any type conversions.
2. Profile missingness before filtering.
3. Do not deduplicate repeated keys without a documented reconciliation rule.
4. Treat date and capacity fields according to source definitions and units.
5. Verify critical project facts with the relevant transmission provider and primary documents.

The 30-row public preview is not sufficient to reproduce all full-dataset quality metrics.
