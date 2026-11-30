# Data sources

## Inventory and provenance

The Power Query source definitions reference nine local CSV inputs: eight healthcare datasets from the Centers for Medicare & Medicaid Services (CMS) and one demographic export from the US Census Bureau. The names below are the filenames actually referenced in the model, not necessarily the publishers' original download names.

| Local CSV filename | Official catalog / reference | Expected grain | Analytical purpose |
| --- | --- | --- | --- |
| `population.csv` | [Census ACS DP05 demographic profile, 2024 1-year candidate](https://data.census.gov/table/ACSDP1Y2024.DP05); [2024 5-year candidate](https://data.census.gov/table/ACSDP5Y2024.DP05) | Wide demographic label by geographic area and statistic; transformed to state | Population and age/sex context |
| `Hospital_General_Information_2.csv` | [Hospital General Information](https://data.cms.gov/provider-data/dataset/xubh-q36u) | Facility | Facility attributes, overall rating and measure-category counts |
| `Complications_and_Deaths-State.csv` | [Complications and Deaths - State](https://data.cms.gov/provider-data/dataset/bs2r-24vh) | State, measure, reporting period | Better/same/worse and too-few hospital comparison counts |
| `HCAHPS-State.csv` | [Patient survey (HCAHPS) - State](https://data.cms.gov/provider-data/dataset/84jm-wiui) | State, survey measure/answer, period | Inpatient patient experience |
| `Healthcare_Associated_Infections-State.csv` | [Healthcare Associated Infections - State](https://data.cms.gov/provider-data/dataset/k2ze-bqvw) | State, infection measure, period | Standardized infection ratios and confidence limits |
| `Maternal_Health-State_2.csv` | [CMS Hospitals catalog: Maternal Health - State](https://data.cms.gov/provider-data/topics/hospitals) | State, maternal measure, period | Maternal care measure scores |
| `Medicare_Hospital_Spending_Per_Patient-State.csv` | [Medicare Spending Per Beneficiary - State](https://data.cms.gov/provider-data/dataset/rs6n-9qwg) | State, spending measure, period | Relative Medicare episode spending |
| `OQR_OAS_CAHPS_STATE.csv` | [OAS CAHPS hospital outpatient departments - State](https://data.cms.gov/provider-data/dataset/6pfg-whmx) | State, survey measure/answer, period | Outpatient experience |
| `Timely_and_Effective_Care-State.csv` | [Timely and Effective Care - State](https://data.cms.gov/provider-data/dataset/apyc-v239) | State, condition, measure, period | Care processes and emergency-department scores |
| `Unplanned_Hospital_Visits-State.csv` | [Unplanned Hospital Visits - State](https://data.cms.gov/provider-data/dataset/4gkm-5ypv) | State, measure, period | Hospital visit/readmission comparisons |

Grains above describe the structure expected from source fields, not uniqueness established by a fresh data audit. The `State_Code_Mapping` helper is an inline Power Query table and not a tenth CSV.

## Key source fields

| Dataset group | Relevant fields |
| --- | --- |
| Demographics | Label (Grouping), geographic/statistic columns such as State!!Estimate, State!!Percent |
| Facility information | Facility ID, State, ZIP Code, Hospital Type, Hospital Ownership, Emergency Services, Hospital overall rating, measure counts and footnotes |
| Complications and visits | State, Measure ID, Measure Name, hospital comparison counts, Footnote, Start Date, End Date |
| Inpatient and outpatient surveys | State, measure ID, question, answer description, answer percent, footnotes, dates |
| HAI, maternal and timely care | State, Measure ID, Measure Name, Score, Footnote, dates; Condition for timely care |
| Spending | State, measure identifiers, Score, Footnote and reporting dates |

## Release and reproducibility notes

- The model reads CSV files via local File.Contents paths rather than a live API. The catalog URLs are discovery links, not pinned snapshots of the exact data used.
- The Census file name is generic. Earlier project context identifies ACS 2024, but the exact ACS product (1-year versus 5-year), export settings and original release cannot be confirmed from the PBIP alone. Confirm the original export before reproducing.
- CMS datasets are updated periodically. Record the download date, release version and original filenames from the archived source files before claiming exact reproducibility. Preserve the original reporting Start Date and End Date fields; publication dates are not the same as reporting periods.
- For matching CMS measure definitions and footnote codes consult [CMS hospital data documentation](https://data.cms.gov/provider-data/topics/hospitals/about-data/). Do not interpret a suppressed or unavailable result as zero.
- Raw CSVs are not in this repository. The source model and exported report are available here; refresh requires the CSV files and corrected local paths.

## Source implementation references

- [Staging expressions and state mapping](../powerbi/US-Healthcare-Performance.SemanticModel/definition/expressions.tmdl)
- [Table definitions and import partitions](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables)
- [Data cleaning and transformation](data-cleaning.md)
