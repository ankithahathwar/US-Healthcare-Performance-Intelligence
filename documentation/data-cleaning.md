# Data cleaning and transformation

## Overview

The project uses Power Query M to prepare nine CSV inputs for import into the semantic model. This document is based on the actual committed TMDL partition definitions and shared expressions. It separates implemented operations from recommended validation checks. No screenshots of individual transformations are required because the M code is included in the repository.

## Common ingestion and normalization

- CSV imports specify comma delimiters and column counts; the demographic input uses UTF-8 (65001) and CMS inputs use Windows-1252.
- Promote the first row to column headers in loaded queries.
- Apply text cleaning with Text.Trim and Text.Clean where specified in each query. These are dataset-specific, not a universal transformation on every column.
- Normalize selected text sentinels (Not Available, Not Applicable) to null before numeric conversion. Retain missingness rather than treating it as a measured zero.
- Convert selected score and percentage fields to numbers and hospital counts to whole numbers. Facility ZIP codes remain text.
- Parse reporting dates using the en-US locale in the final state-level queries.
- Preserve footnote columns where present. Some are converted to text, and selected empty strings become null.
- Several recorded Filtered Rows steps use each true and therefore do not actually filter rows.

## 1. Census demographics: dim_state

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/dim_state.tmdl)

The raw population export has 213 columns, with geographic names and statistic types encoded in column names. The target structure is a compact, state-level dimension.

1. Promote headers and set initial column types.
2. Add a zero-based Index and reorder the columns.
3. Retain source row indexes 1, 3, 18, 19, 24, 46, 62, 93 and 99.
4. Unpivot all columns except Index and Label (Grouping), creating Attribute and Value.
5. Split Attribute on the double-exclamation separator (!!) into State and Statistic.
6. Exclude the specified race/ethnicity label rows and derive a standardized Metric field using Index and Statistic.
7. Retain only rows with a mapped Metric; convert Value to numeric, and select State, Metric, Value.
8. Pivot Metric into columns, producing one intended record per state. Convert count fields to whole numbers.
9. Remove the United States aggregate to avoid counting it alongside states.
10. Left-join the inline State_Code_Mapping on state name, expand and rename State_Code.

| Source row index | Statistic | Output metric |
| --- | --- | --- |
| 1 | Estimate | Population |
| 3 | Estimate | Female_Count |
| 18 | Estimate | Median_Age |
| 19 | Percent | Under18_Pct |
| 24 | Estimate | Age65Plus_Count |
| 24 | Percent | Age65Plus_Pct |

Unmapped statistic/index pairs are dropped. The margin-of-error fields are not carried into the final dimension. The mapping includes all 50 states, DC and several territories, but the demographic export contains only its own available geographies. The row-index mapping is sensitive to changes in the source export layout; confirm labels before using a newer export.

## 2. Hospital General Information: shared staging

[Source expression](../powerbi/US-Healthcare-Performance.SemanticModel/definition/expressions.tmdl) (`Hospital_General_Information_2`).

- Import the 38-column facility CSV and promote headers.
- Trim and clean Facility Name; explicitly type ZIP Code as text.
- Replace unavailable overall ratings with null before converting to number.
- Normalize Not Available across selected mortality, safety, readmission, patient-experience and timely/effective-care count fields, with whole-number conversion steps where specified. Count of Safety Measures Better also handles Not Applicable.
- Normalize blank overall-rating, mortality, safety, readmission and patient-experience footnotes and birthing-friendly designation where specified.
- Retain Facility ID as the shared identifier in both derived tables. In the final semantic model it is a text field.

Two queries reference the shared cleaned input:
- [Dim_Hospital](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Dim_Hospital.tmdl): explicitly selects facility attributes, location, services, ownership, rating and rating footnote.
- [Fact_Hospital_Quality](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Fact_Hospital_Quality.tmdl): removes those descriptive fields and retains Facility ID plus quality group counts and footnotes.

This separates facility descriptors from numerical quality measurements without cleaning the source twice. No explicit deduplication or uniqueness assertion is present in these partitions.

## 3. Complications and Deaths - State

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Complications_and_Deaths-State.tmdl)

- Clean/trim State, Measure ID and Measure Name.
- Replace Not Available in worse, same, better and too-few hospital counts with null; convert all four to whole numbers.
- Retain measure information and footnotes; parse start/end dates with en-US locale.
- An additional staging expression (`Complications_and_Deaths-State (2)`) groups the same cleaned source by State, Measure ID, Start Date and End Date and calculates row counts. It is a diagnostic query, not a loaded business fact; its existence does not prove that duplicate checks passed.

## 4. Inpatient patient experience (HCAHPS)

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Inpatient_Patient_Experience.tmdl)

- Promote headers in the eight-column CSV.
- Replace Not Available in HCAHPS Answer Percent with null and convert to number.
- Convert reporting dates with en-US locale.
- Retain question, answer description, measure ID, footnote and state.

## 5. Healthcare-associated infections

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Healthcare_Associated_Infections-State.tmdl)

- Promote headers, replace Not Available in Score with null, convert Score to number.
- Parse both dates with en-US locale and replace empty Footnote with null.
- In the model (not Power Query), calculated columns derive HAI Family from the measure-ID prefix and HAI Measure Type from its SIR/CI markers. This distinguishes point estimates from confidence limits.

## 6. Maternal Health - State

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Maternal_Health-State_2.tmdl)

- Assign initial types; trim/clean State and Measure ID.
- Normalize Not Available in Score to null and convert to number.
- Convert Footnote to text and parse reporting dates with en-US locale.
- Preserve Measure Name and measure-level rows.

## 7. Medicare Hospital Spending per Patient - State

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Medicare_Hospital_Spending_Per_Patient-State.tmdl)

- Assign initial column types and clean/trim State, Measure ID and Measure Name.
- Convert Footnote to text, replace Not Available in Score with null, parse both dates, and convert Score to number.
- Rename Score to Medicare_Spending_Ratio to clarify its intended meaning.
- Remove Measure ID and Measure Name; retain State, ratio, Footnote and dates.
- This simplification assumes the intended single spending measure. Recheck measure IDs and period uniqueness if replacing the source.

## 8. Hospital outpatient experience (OAS CAHPS)

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/State_Hospital_Outpatient_Experience.tmdl)

- Assign initial types, clean/trim State, measure ID and question.
- Normalize Not Available in OAS CAHPS Answer Percent to null and convert to number.
- Convert the answer percent footnote to text and both reporting dates with en-US locale.
- Retain answer descriptions and question-level identifiers.

## 9. Timely and Effective Care - State

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Timely_and_Effective_Care-State.tmdl)

- Assign initial types, clean State and trim/clean Condition.
- Replace Not Available in Score with null and convert to number.
- Normalize empty Footnote to null and parse both dates with en-US locale.
- Retain Condition, Measure ID and Measure Name so unlike score units can be filtered by measure.

## 10. Unplanned Hospital Visits - State

[Source partition](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/Unplanned_Hospital_Visits-State.tmdl)

- Import the 14-column CSV and assign initial types.
- Clean/trim State and Measure ID; trim Measure Name.
- Replace both Not Applicable and Not Available with null across worse, same, better and too-few hospital counts.
- Convert these counts to whole numbers, Footnote to text and dates with en-US locale.
- Remove the four alternative comparison columns: Number of Hospitals Fewer, Number of Hospitals Average, Number of Hospitals More and Number of Hospitals Too Small. The remaining model focuses on the better/same/worse/too-few representation; it does not retain all EDAC-style comparisons.

## Validation checklist (recommended before refresh or release)

| Check | Why it matters |
| --- | --- |
| Inspect type errors and sentinel values after conversions | Detect schema drift and missing values not covered by current replacements |
| Verify Facility ID uniqueness in both derived facility tables | The existing facility relationship is one-to-one |
| Verify State_Code uniqueness and missing/unmatched state codes | Protect relationship integrity and geographic coverage |
| Verify spending rows per state | Existing one-to-one relationship and LOOKUPVALUE assume uniqueness |
| Check State + Measure ID + reporting period keys | Detect duplicate observations; use the complications diagnostic query as a starting point |
| Compare source and final row counts and missingness | Detect unintended losses or changes in coverage |
| Verify survey percent scales and measure-specific units | Avoid comparing incompatible values |
| Validate date parsing and reporting period alignment | Avoid combining different observation windows |
| Check Census source row labels against index mapping | Prevent accidental mapping to a different demographic category |

The original CSVs and import cache are not committed. These checks are recommendations, not a claim that the model was re-executed or that all tests passed. See [data sources](data-sources.md) and [data modelling](data-modelling.md).
