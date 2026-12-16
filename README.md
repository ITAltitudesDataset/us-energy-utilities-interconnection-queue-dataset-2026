<div align="center">

![IT Altitudes — US Energy & Utilities Interconnection Queue Dataset 2026](assets/github-banner.svg)

# US Energy & Utilities Interconnection Queue Dataset — 2026 Edition

**38,201 records · 30 original source fields · 57 transmission entities · 52 state/area codes · 9 regions**

[Review the public 30-row sample](preview/) · [Full dataset product](https://italtitudes.gumroad.com/l/jzrbp)

</div>

## About this repository

This repository presents IT Altitudes' US Energy & Utilities Interconnection Queue Dataset — 2026 Edition, a commercial reference dataset based on Lawrence Berkeley National Laboratory (LBNL) and GridTracker's *Queued Up: 2026 Edition*. The commercial extract covers transmission-connected generation queue requests through 2025-12-31.

**The 30-row public-review sample in this repository is a separate, source-document-based review sample.** It contains 11 fields describing selected project information, source-document references and masking notes. It is supplied to let visitors review the way IT Altitudes summarizes and documents source-derived project information. It is not a 30-row extract of the 38,201 queue table, does not reproduce the fullset's 30-field schema, and must not be used to infer fullset distributions or coverage.

The full commercial queue dataset and buyer kit are distributed separately. **No full commercial dataset file is published in this repository.**

## Commercial dataset — stated coverage

- 38,201 queue-request records and 30 original source fields.
- 57 transmission-provider entities, 52 state/area codes and 9 regions.
- Queue status, request and proposed dates, geography, provider, study phase, service type, resource technology and source-reported capacity fields.
- Historical queue-entry years 1995–2025; source data through 2025-12-31.
- Commercial buyer-kit formats: Excel, CSV, JSON and Parquet.

## Public-review sample

The `preview/` folder contains the 30-row sample in CSV format and its publication notes. The sample includes project name, state, technology, record category, source-derived summary, source document/date, masking note and preparation attribution.

- [Open the 30-row CSV](preview/US_Energy_Utilities_30_Row_Preview.csv)
- [Read the preview disclaimer and scope](preview/README.md)
- [Review the sample data dictionary](DATA_DICTIONARY.md)
- [Review the sample quality report](DATA_QUALITY_REPORT.md)

The sample is descriptive and illustrative only. Its project and technology counts are characteristics of these 30 selected review records, not of the commercial queue dataset.

## Use cases for the commercial dataset

- Historical interconnection queue and project-pipeline research.
- Technology mix and regional/state comparisons.
- Queue-entry, withdrawal and operational-status trend analysis.
- Transmission-provider and project pipeline research.
- Data engineering, dashboard prototyping and policy research.

## Important interpretation limits

- A queue request is an application/study process, not proof of permitting, financing, construction or commercial operation.
- Queue MW is not available grid capacity, deliverable capacity or guaranteed generation.
- Proposed online dates can change.
- This is a static historical extract, not a live queue-status feed.
- Verify material information against original sources and relevant authorities before consequential use.

## Documentation

- [Data dictionary — 30-row public-review sample](DATA_DICTIONARY.md)
- [Data quality report — 30-row public-review sample](DATA_QUALITY_REPORT.md)
- [Source and methodology](SOURCE_AND_METHODOLOGY.md)
- [Source attribution and license](SOURCE_ATTRIBUTION_AND_LICENSE.md)
- [Buyer usage guide](BUYER_GUIDE.md)
- [Python notebooks](notebooks/README.md)
- [Visual assets](VISUALS.md)
- [Citation metadata](CITATION.cff)
- [Changelog](CHANGELOG.md)

## Source and attribution

Lawrence Berkeley National Laboratory and GridTracker, *Queued Up: 2026 Edition* (May 2026).

- [LBNL publication](https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics)
- [LBNL Queues resource](https://emp.lbl.gov/queues)

Suggested attribution: “Source: Lawrence Berkeley National Laboratory and GridTracker, *Queued Up* data file (2026 edition). CC BY 4.0. Reformatted and packaged by IT Altitudes Inc.” See [source attribution and license](SOURCE_ATTRIBUTION_AND_LICENSE.md).

## Full dataset and support

The complete commercial buyer kit is available separately: [View the full dataset product](https://italtitudes.gumroad.com/l/jzrbp).

Support: **support@italtitudesdataset.zohodesk.in**

---

Prepared by **IT Altitudes Inc.** This is an independent compilation and packaging; no affiliation with or endorsement by LBNL, GridTracker, the U.S. Department of Energy or any transmission provider is implied.
