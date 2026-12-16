# Buyer Usage Guide

## Start here

Use the 30-row preview to inspect the source field structure and sample values. Use the full buyer workbook for the complete 38,201-record extract and supporting summary sheets.

## Recommended workflow

1. Read the Executive Summary and this guide before analysis.
2. Use the Queue Records sheet as the row-level source table.
3. Consult the Data Dictionary before interpreting fields.
4. Use `entity` together with `q_id` as a source identifier candidate, but note that 135 repeated pairs were found; it is not unique in this extract.
5. Treat `q_date`, `prop_date`, `on_date`, `wd_date` and `ia_date` as date fields. Check the exported file's representation before parsing.
6. Treat `mw_1`, `mw_2` and `mw_3` as source-reported MW fields; missing values are not zero.
7. Use summary sheets for descriptive comparisons and document any filters or exclusions.
8. Verify important project status, capacity, developer identity and interconnection details with primary sources.

## Interpretation cautions

Queue presence is not proof of project approval, financing, construction or commercial operation. Proposed dates may change. The dataset is historical, not live.
