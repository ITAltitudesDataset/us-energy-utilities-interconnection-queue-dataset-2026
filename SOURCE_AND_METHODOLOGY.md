# Source and Methodology

## Source

Lawrence Berkeley National Laboratory and GridTracker, *Queued Up: 2026 Edition* (May 2026). The source extract covers queue requests through 2025-12-31.

- Publication: https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics
- LBNL queues page: https://emp.lbl.gov/queues

## Scope

The dataset is a project/request-level extract of U.S. bulk-power transmission interconnection queue requests for generation. It is not a registry of completed power plants. It includes active, withdrawn, suspended, operational and unknown-status requests. Load interconnection and distribution-connected / behind-the-meter projects are outside the stated scope.

## Preparation

The buyer package retains 30 original source fields and includes summary views by status, technology, region, state and annual queue-entry year. Missing source values are labeled in the buyer-facing records view; values have not been inferred. QA identified repeated `entity + q_id` pairs; these were retained rather than deduplicated because the observed key is not unique in this extract and repeated rows are not necessarily exact duplicates.

## Limitations

This is a static historical snapshot, not a live feed. Proposed online dates can change. Queue status and project attributes should be independently verified before consequential use. Queue MW is not available grid capacity or guaranteed operational generation.
