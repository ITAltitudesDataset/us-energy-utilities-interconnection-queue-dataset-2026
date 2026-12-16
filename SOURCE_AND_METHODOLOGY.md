# Source and Methodology

## Underlying source

Lawrence Berkeley National Laboratory (LBNL) and GridTracker, *Queued Up: 2026 Edition* (May 2026). The source coverage includes queue requests through 2025-12-31.

- Publication: https://eta-publications.lbl.gov/publications/queued-2026-edition-characteristics
- LBNL queues resource: https://emp.lbl.gov/queues

## Dataset scope

This product is a historical extract of transmission-connected generation interconnection queue requests in the United States. It is not a live feed and does not represent a comprehensive register of every energy project.

The stated scope excludes load interconnection and distribution-connected or behind-the-meter projects.

## Preparation notes

The IT Altitudes package organizes the source records for easier review and analysis while retaining the source field structure. The public preview is a limited 50-row sample; the full curated commercial extract contains 38,201 records and 30 original source fields.

The prepared extract reports 57 transmission-provider entities, 52 state/area codes, 9 regions, and queue-entry years 1995–2025.

## Limitations

- Queue inclusion is not proof of project approval, financing, construction, completion, or commercial operation.
- Queue status can change; this is a dated historical snapshot.
- Some descriptive fields are substantially incomplete.
- Repeated `entity + q_id` key pairs were retained; see the quality report.
- Users should consult the source publication and current primary sources for critical decisions.
