# Data Quality Decision: Exclusion of Final Partial Retail Week

**Project:** Cartography of Demand  
**Dataset:** Walmart M5 Retail Dataset  
**Field:** `wm_yr_wk`  
**Excluded value:** `11613`  
**Decision:** Exclude from comparable weekly trend and state revenue analysis.

## 1. Reason for exclusion

The final retail week (11613) contains only two observed days of sales, as the M5 dataset ends on 24 April 2016.

Including this incomplete week in a weekly revenue trend would create an artificial decline compared with preceding weeks, which contain a substantially longer observation period.

This would make the final point misleading when interpreting week-over-week demand patterns.

## 2. Evidence

- The final week is identified by `wm_yr_wk = 11613`.
- Its corresponding week starts on 23 April 2016.
- DuckDB reports estimated revenue of $318,117.74 for this partial week.
- The Power BI weekly trend excludes this week through a visual-level filter: `wm_yr_wk < 11613`.

## 3. Implementation

The source data was not deleted or modified.

The exclusion was applied at the reporting layer using a visual-level filter, preserving the original data for other analyses.

## 4. Impact on reporting

The weekly trend and corresponding state revenue comparison use the same complete-week reporting period.

The final partial week is excluded to improve comparability between weekly observations.

## 5. Validation

The exported Power BI weekly trend was compared against the DuckDB aggregation:

- 273 matching weekly observations.
- Zero revenue mismatches.
- One additional observation in DuckDB, corresponding to the intentionally excluded final partial week.

**Conclusion:** The exclusion is intentional and documented. It is a reporting-period decision, not a correction to the source dataset.