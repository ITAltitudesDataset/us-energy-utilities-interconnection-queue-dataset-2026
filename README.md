# US Energy & Utilities Interconnection Queue Dataset — 2026 Edition

**38,201 queue-request records | 30 source fields | 57 transmission-provider entities | 52 state/area codes | 9 regions**

A curated, analysis-ready reference extract of U.S. generation interconnection queue requests, prepared by **IT Altitudes Inc.** for energy-market research, grid planning analysis, project pipeline screening, and infrastructure intelligence.

> This repository provides documentation and a limited 50-row sample only. It does not contain the full commercial dataset.

## Preview files

- [50-row preview — Excel](preview/US_Energy_Utilities_Interconnection_Queue_50_Row_Preview.xlsx)
- [50-row preview — CSV](preview/US_Energy_Utilities_Interconnection_Queue_50_Row_Preview.csv)
- [50-row preview — JSON](preview/US_Energy_Utilities_Interconnection_Queue_50_Row_Preview.json)
- [Preview notes](preview/README.md)

## Dataset overview

| Item | Coverage |
|---|---|
| Records in full curated package | 38,201 |
| Original source fields | 30 |
| Transmission-provider entities | 57 |
| State/area codes | 52 |
| Regions | 9 |
| Queue-entry year range | 1995–2025 |
| Source snapshot | Queue requests through 2025-12-31 |
| Source edition | LBNL / GridTracker, *Queued Up: 2026 Edition* (May 2026) |

## What this dataset represents

The dataset represents historical **transmission-connected generation interconnection queue requests**. Queue records describe projects seeking interconnection; they should not be interpreted as completed power plants, approved permits, financed projects, projects under construction, or facilities in commercial operation.

The extract is suitable for exploratory analysis of queue composition, technology mix, proposed capacity, geographic distribution, queue-entry trends, transmission-provider participation, and project status fields as supplied by the source.

## Potential use cases

- Energy-market and renewable-project pipeline research
- Solar, wind, storage, and other generation queue analysis
- Geographic and regional queue comparisons
- Transmission-provider and utility territory research
- Historical queue-entry and project-status analysis
- Capacity and technology mix exploration
- Data science demonstrations and energy-sector dashboards

## Files and documentation

| File | Purpose |
|---|---|
| [DATA_DICTIONARY.md](DATA_DICTIONARY.md) | Definitions for the 30 source fields |
| [DATA_QUALITY_REPORT.md](DATA_QUALITY_REPORT.md) | Completeness, duplicate checks, and known limitations |
| [SOURCE_AND_METHODOLOGY.md](SOURCE_AND_METHODOLOGY.md) | Source, scope, processing notes, and caveats |
| [SOURCE_ATTRIBUTION_AND_LICENSE.md](SOURCE_ATTRIBUTION_AND_LICENSE.md) | Source credit and license notice |
| [BUYER_GUIDE.md](BUYER_GUIDE.md) | Sample use and buyer package overview |
| [CHANGELOG.md](CHANGELOG.md) | Repository release notes |
| [assets/us-energy-utilities-dataset-infographic.png](assets/us-energy-utilities-dataset-infographic.png) | Dataset overview graphic |

## Important scope and interpretation notes

- The dataset is a historical queue snapshot, not a live operational feed.
- It covers transmission-connected generation interconnection requests.
- Load interconnection, distribution-connected projects, and behind-the-meter projects are outside the stated scope.
- Queue presence does not establish project viability, approval, financing, construction, or completion.
- Some descriptive fields are sparsely populated in the source; consult the quality report before analysis.
- Repeated `entity + q_id` pairs were retained as found in the prepared extract; do not assume they are accidental duplicates.
- Check source definitions and units before aggregating capacity or status fields.

## Source

Lawrence Berkeley National Laboratory (LBNL) and GridTracker, *Queued Up: 2026 Edition* (May 2026). Source queue requests extend through 2025-12-31.

- [LBNL publication](https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics)
- [LBNL Queues resource page](https://emp.lbl.gov/queues)

## Source license and attribution

The underlying source data is identified as **Creative Commons Attribution 4.0 International (CC BY 4.0)**. The source attribution and license notice are provided in [SOURCE_ATTRIBUTION_AND_LICENSE.md](SOURCE_ATTRIBUTION_AND_LICENSE.md).

Suggested attribution:

> Source: Lawrence Berkeley National Laboratory and GridTracker, *Queued Up* data file (2026 edition). CC BY 4.0. Reformatted and packaged by IT Altitudes Inc.

The IT Altitudes packaging, documentation, and curation do not replace or remove the underlying source attribution and license obligations. Review the source notice before reuse.

## Full dataset

The complete 38,201-record buyer package is distributed separately and is **not included** in this public repository.

[View the full dataset product on Gumroad](https://italtitudes.gumroad.com/l/jzrbp)

For product or dataset support: **support@italtitudesdataset.zohodesk.in**

## Disclaimer

This dataset is provided for research, analytical, and informational purposes. It is not investment, engineering, legal, permitting, or operational advice. Queue information can change, projects may withdraw or be materially modified, and source fields may be incomplete or inconsistent. Users should independently verify critical information against current primary sources before making decisions.

---

**Prepared by IT Altitudes Inc.**  
*Curated data. Clear documentation. Practical research.*
