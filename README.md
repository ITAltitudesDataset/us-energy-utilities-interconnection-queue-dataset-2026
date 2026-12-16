<div align="center">

![IT Altitudes — US Energy & Utilities Interconnection Queue Dataset 2026](assets/github-banner.jpg)

# US Energy & Utilities Interconnection Queue Dataset — 2026 Edition

**38,201 records · 30 original source fields · 57 transmission entities · 52 state/area codes · 9 regions**

[Explore the 30-row preview](preview/) · [Full dataset product](https://italtitudes.gumroad.com/l/jzrbp)

</div>

## Overview

A curated, structured reference extract of U.S. bulk-power **transmission-connected generation interconnection queue requests**, based on Lawrence Berkeley National Laboratory (LBNL) and GridTracker’s *Queued Up: 2026 Edition*. The full extract covers queue requests through **2025-12-31** and queue-entry years **1995–2025**.

This repository describes the full commercial dataset and provides a limited **30-row buyer preview**. The full 38,201-record buyer kit is sold separately and is not included here.

## Full dataset coverage

- 38,201 queue-request records and 30 original source fields.
- 57 transmission-provider entities, 52 state/area codes and 9 regions.
- Queue status, request and proposed dates, geography, provider, study phase, service type, resource technology and source-reported capacity fields.
- Summary views by status, technology, region, state and queue-entry year in the commercial buyer kit.
- Excel, CSV, JSON and Parquet delivery formats, as described in the buyer package.

## Free 30-row buyer preview

The `preview/` folder contains the same 30 sample records in Excel, CSV and JSON. The sample is for schema and content evaluation; it is not a statistical sample and does not represent the complete dataset.

- [Excel preview](preview/US_Energy_Utilities_30_Row_Preview.xlsx)
- [CSV preview](preview/US_Energy_Utilities_30_Row_Preview.csv)
- [JSON preview](preview/US_Energy_Utilities_30_Row_Preview.json)

## Dataset facts

| Metric | Full dataset |
|---|---:|
| Queue-request records | 38,201 |
| Original source fields | 30 |
| Transmission-provider entities | 57 |
| State/area codes | 52 |
| Regions | 9 |
| Queue-entry years | 1995–2025 |
| Source data through | 2025-12-31 |

## Use cases

- Historical interconnection queue and project-pipeline research.
- Technology mix analysis across solar, wind, battery storage and other generation resources.
- Regional, state/area and transmission-provider comparisons.
- Queue-entry, withdrawal and operational-status trend analysis.
- Capacity-field exploration and data-engineering / dashboard prototyping.
- Academic and policy research using a dated, source-attributed historical extract.

## Important interpretation limits

- A queue request is an application/study process, **not** proof of permitting, financing, construction or commercial operation.
- Queue MW is not available grid capacity, deliverable capacity or guaranteed generation.
- Proposed online dates can change.
- The source covers transmission-connected generation requests; load interconnection and distribution-connected / behind-the-meter projects are outside this stated scope.
- Project-name and developer fields are missing for many records. Review the quality report before analysis.
- This is a static historical extract, not a live queue-status feed.

## Documentation

- [Data dictionary](DATA_DICTIONARY.md)
- [Data quality report](DATA_QUALITY_REPORT.md)
- [Source and methodology](SOURCE_AND_METHODOLOGY.md)
- [License and attribution](LICENSE)
- [Buyer usage guide](BUYER_GUIDE.md)
- [Python analysis notebook](notebooks/US_Energy_Utilities_Queue_Analysis.ipynb)
- [Changelog](CHANGELOG.md)

## Source and attribution

Lawrence Berkeley National Laboratory and GridTracker, *Queued Up: 2026 Edition* (May 2026).

- [LBNL publication](https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics)
- [LBNL Queues resource](https://emp.lbl.gov/queues)

Suggested attribution: “Source: Lawrence Berkeley National Laboratory and GridTracker, *Queued Up* data file (2026 edition). CC BY 4.0. Reformatted and packaged by IT Altitudes Inc.” See [LICENSE](LICENSE).

## Full dataset and support

The complete 38,201-record buyer kit is distributed separately: [View the full dataset product](https://italtitudes.gumroad.com/l/jzrbp).

Support: **support@italtitudesdataset.zohodesk.in**

---

Prepared by **IT Altitudes Inc.** This is an independent compilation and packaging; no affiliation with or endorsement by LBNL, GridTracker, the U.S. Department of Energy or any transmission provider is implied.
