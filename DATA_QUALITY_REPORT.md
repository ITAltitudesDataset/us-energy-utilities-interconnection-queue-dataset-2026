# Data Quality Report

**Dataset:** US Interconnection Queue & Project Pipeline Dataset  
**Source edition:** LBNL/GridTracker *Queued Up: 2026 Edition*  
**Source coverage:** Queue requests through 2025-12-31

## Structural checks

| Check | Result |
|---|---:|
| Source records | 38,201 |
| Original source fields | 30 |
| Exact duplicate full rows | 0 |
| Repeated `entity` + `q_id` pairs | 135 pairs |
| Rows covered by repeated key pairs | 270 |
| Unique transmission entities | 57 |
| Unique state/area codes | 52 |
| Regions | 9 |
| Queue-entry year range | 1995–2025 |
| Distinct queue status values | 5 |

## Status distribution

| Queue status | Records |
|---|---:|
| Withdrawn | 24,221 |
| Active | 8,513 |
| Operational | 4,789 |
| Suspended | 668 |
| Unknown | 10 |
| **Total** | **38,201** |

## Selected missingness

| Field | Missing records (%) |
|---|---:|
| `project_name` | 65.7% |
| `developer` | 77.8% |
| `project_type` | 3.2% |
| `q_date` | 1.7% |
| `prop_date` | 13.8% |
| `mw_2` | 97.1% |
| `mw_3` | 99.9% |

## Interpretation

- The 135 repeated `entity` + `q_id` pairs (270 rows) conflict with the source codebook's suggested unique-key assumption for this extract. These records were retained rather than automatically removed.
- Repeated key values are not, by themselves, evidence of exact duplicate rows.
- Missing project and developer values are source-coverage limitations; they have not been imputed.
- The source cautions that proposed online dates may be revised and that some hybrid/co-located storage capacity fields may be missing.
- These are structural checks on the supplied source workbook. They are not independent verification of project facts, legal status, current queue status or engineering characteristics.

## Recommended buyer checks

Before operational, financial, investment, procurement or permitting use, reconcile repeated identifiers with the source and confirm material project facts with the relevant transmission provider and primary documents.
