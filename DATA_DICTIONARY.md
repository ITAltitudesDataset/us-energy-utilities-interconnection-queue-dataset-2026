# Data Dictionary — 30 Original Source Fields

This data dictionary documents the 30 fields retained from the underlying interconnection queue source. Field names are preserved as supplied by the source to support traceability and reproducible analysis.

The complete field-by-field definitions and source notes are part of the buyer documentation. The public sample uses a subset of the original fields; use the preview headers as the authoritative list of fields present in each sample file.

## General guidance

- Preserve the original spelling and case of field names when importing the files.
- Treat identifiers as identifiers, not necessarily globally unique project keys.
- Interpret status, capacity, dates, and technology according to the source's definitions.
- Missing values are meaningful data-quality limitations and should not be silently converted to zero.
- Consult the source publication and queue resources for authoritative definitions and updates.

## Field inventory

The 30 source fields are retained in the full commercial extract. This public repository intentionally publishes only a limited 50-row sample. See `preview/` for the exact sample schema.

For source definitions, refer to Lawrence Berkeley National Laboratory and GridTracker, *Queued Up: 2026 Edition* (May 2026): https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics

This document does not create new meanings for source fields or override the original source documentation.