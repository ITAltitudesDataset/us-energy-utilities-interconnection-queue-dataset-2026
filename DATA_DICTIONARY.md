# Data Dictionary — 30 Original Source Fields

The field names below are retained from the LBNL/GridTracker source extract. Consult the original LBNL codebook and source documentation for authoritative definitions, units and interpretation.

| Field | Description | Notes |
|---|---|---|
| `q_id` | Queue position / ID number | Combine with `entity` to form a source-suggested identifier; repeated pairs occur in this extract. |
| `q_status` | Current queue status | Extract contains active, withdrawn, suspended, operational and unknown values. |
| `q_date` | Interconnection request date; date project entered queue | Source date field. |
| `prop_date` | Proposed online date from interconnection application | Proposed date can be revised during the interconnection process. |
| `on_date` | Date project became operational, if applicable | May be unavailable. |
| `wd_date` | Date project withdrawn from queue, if applicable | May be unavailable. |
| `ia_date` | Date of signed interconnection agreement, if applicable | May be unavailable. |
| `IA_phase_raw` | Non-standardized interconnection study phase/status from queue | Original/raw phase description. |
| `IA_phase_clean` | Standardized interconnection study phase/status | Standardized categories include IA Executed, Withdrawn, System Impact Study, Feasibility Study, Facility Study, In Progress (unknown study), Cluster Study, IA Pending, Not Started, Construction and Suspended. The source notes that “IA Executed” is imputed when `q_status` is operational. |
| `county` | County where project is located | For requests spanning multiple counties, only the first listed county is included. |
| `state` | State where project is located | Source geography field. |
| `fips_code` | 5-digit FIPS code | Standardized county identification code. |
| `poi_name` | Point-of-interconnection name | May be a substation name or transmission-line tap. |
| `region` | Standardized region where project is located | Includes the 7 ISOs and the West / Southeast non-ISO regions. |
| `project_name` | Project name | Not available for many requests. |
| `utility` | Utility name | Same as `entity` in non-ISO/RTO balancing areas. |
| `entity` | Transmission-provider entity name (ISO or utility) | One of 57 entities in this extract. |
| `developer` | Non-standardized project developer name | Not available for many requests. |
| `cluster` | Queue cluster, if applicable | May be unavailable. |
| `service` | Interconnection service type | Source values include NRIS, ERIS, NRIS/ERIS or Other. |
| `project_type` | Type of project or interconnection request | Source categories include Generation, Surplus, Upgrade and Replacement. Not all upgrades/uprates are identified. |
| `type_1` | Resource type 1 | Source resource category. |
| `type_2` | Resource type 2 | If populated, indicates a hybrid/co-located project. |
| `type_3` | Resource type 3 | If populated, indicates a hybrid/co-located project. |
| `type_clean` | Standardized resource type | Combines resource types for hybrid/co-located projects, e.g. `Solar+Battery`. |
| `mw_1` | Capacity of type 1, in MW | Source-reported rated electric capacity. |
| `mw_2` | Capacity of type 2, in MW | Source notes imputed hybrid storage capacity in the full report is excluded from this extract. |
| `mw_3` | Capacity of type 3, in MW | Source notes imputed hybrid storage capacity in the full report is excluded from this extract. |
| `q_year` | Year project entered queue | Derived from `q_date`. |
| `prop_year` | Proposed online year from interconnection application | Derived from `prop_date`. |

## Missing values and data types

- Missingness reflects source availability; do not interpret blank values as zero.
- The final buyer workbook uses “Not reported in source” for missing values in its buyer-facing records view.
- CSV/JSON exports may represent missing values as blank/null, as documented in the buyer guide.
- Date fields in the preview workbook may be Excel serial dates; confirm the specific export's representation before parsing.
- Capacity fields are source-reported MW values; they are not a measure of available grid headroom or deliverable capacity.
