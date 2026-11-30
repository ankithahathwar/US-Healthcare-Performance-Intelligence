# US Healthcare Performance Intelligence

A Power BI data analytics and visualization project combining US hospital quality indicators with state demographic data. The report brings hospital coverage, patient experience, safety and clinical outcomes, effectiveness of care, Medicare spending and population context into a single analytical model.

**Deliverables:** [PDF report](dashboard%20and%20modelling/Healthcare-Analytics-Report.pdf) · [Data model diagram](dashboard%20and%20modelling/datamodel.png) · [Power BI project](powerbi/US-Healthcare-Performance.pbip)

## Project at a glance

| Component | Implementation |
| --- | --- |
| Source inputs | 9 CSV files: 8 CMS healthcare datasets and 1 Census demographic export |
| Report | 6 report pages |
| Data model | 10 business data tables (2 dimensions, 1 facility quality fact, 7 state-level subject tables) plus 2 analytical helper tables |
| Analytics | 49 explicit DAX measures |
| Tools | Power BI Desktop, Power Query M, DAX, TMDL, PBIP |

## Objectives

- Integrate hospital- and state-level data without flattening different reporting grains into a single table.
- Compare hospital ratings and reporting coverage alongside patient experience, safety and care indicators.
- Examine spending relative to the Medicare reference ratio, and compare these indicators with regional population characteristics.
- Make transformation rules, relationships and measures inspectable through version-controlled Power BI source definitions.

## Architecture

~~~mermaid
flowchart LR
    CMS["CMS healthcare CSVs"] --> PQ["Power Query M"]
    ACS["Census demographic CSV"] --> PQ
    PQ --> ST["State dimension"]
    PQ --> H["Hospital dimension"]
    PQ --> F["Facility quality fact"]
    PQ --> S["Seven state-level subject tables"]
    ST --> H
    H --> F
    ST --> S
    ST --> D["DAX measures"]
    F --> D
    S --> D
    D --> R["Six report pages"]
~~~

The model integrates state-level data through `dim_state[State_Code]` and facility-level quality through `Facility ID`. The hospital dimension and quality fact are derived from a shared cleaned hospital source. Power Query handles schema shaping, missing-value normalization and US-locale date conversion; DAX provides filter-aware analytical calculations.

## Report walkthrough

The page names below follow the committed report definition.

| Page | Analytical focus |
| --- | --- |
| 01 - Executive Overview | Hospital inventory, overall ratings and coverage |
| 02 Patient experience | Inpatient HCAHPS and outpatient OAS CAHPS measures |
| 03 Safety and Outcomes | Mortality, complication comparisons and infection indicators |
| 04 Care Effectiveness | Timely care, emergency-department measures, maternal care and readmission context |
| 05 Spending and Efficiency | Medicare spending ratios, reference comparisons and cost-quality segmentation |
| 06 - Regional Demographics | Population, age structure, sex distribution and hospital availability per 100,000 residents |

The topics describe the report's analytical scope; consult the PDF for the exact visual presentation. No data values or causal findings are asserted here without a verified report snapshot.

## Semantic model

![Power BI model diagram](dashboard%20and%20modelling/datamodel.png)

The model uses import-mode tables, shared geographic filtering, a facility-level dimension/fact split, a disconnected comparison-category table and a dedicated measures table. Power BI also generates hidden automatic date tables. See the relationship documentation for the exact cardinalities and directions, including the two bidirectional one-to-one links.

## Technical documentation

| Document | Content |
| --- | --- |
| [Data sources](documentation/data-sources.md) | Input filenames, publishers, grain and official catalog links |
| [Data cleaning and transformation](documentation/data-cleaning.md) | Dataset-specific Power Query operations and validation considerations |
| [Data modelling](documentation/data-modelling.md) | Table structure, join keys, relationships and filter propagation |
| [DAX measures](documentation/dax-measures.md) | All 49 original measure expressions and interpretation notes |

## Repository layout

```text
.
├── README.md
├── documentation/
│   ├── data-sources.md
│   ├── data-cleaning.md
│   ├── data-modelling.md
│   └── dax-measures.md
├── dashboard and modelling/
│   ├── Healthcare-Analytics-Report.pdf
│   └── datamodel.png
└── powerbi/
    ├── US-Healthcare-Performance.pbip
    ├── US-Healthcare-Performance.Report/
    └── US-Healthcare-Performance.SemanticModel/
```

## How to explore the project

1. Open the [exported report](dashboard%20and%20modelling/Healthcare-Analytics-Report.pdf) to review the dashboard without Power BI.
2. Inspect the semantic model and report definitions directly in GitHub, or clone this repository and open the PBIP in a compatible version of Power BI Desktop.
3. To refresh the model, obtain the CSVs listed in [data sources](documentation/data-sources.md) and update the local File.Contents paths in Power Query. Use the matching historical data releases where available; newer releases may differ.
4. Refresh the model, check key uniqueness and missingness, and review the visuals. The PBIP source is not a substitute for a PBIX with its imported data cache.

The full PBIX has been stored separately by the project owner; a public download link can be added when its sharing permissions are confirmed.

## Scope and limitations

This is an exploratory, aggregate-level analytics project, not a clinical decision system or a causal study. Reporting periods, denominator definitions and missingness differ across CMS measures. Some CMS territories may not have matching demographic rows. Comparisons are meaningful only at compatible grains and reporting periods. The raw CSV snapshots are not committed, so a fresh refresh and numerical reproduction require the original source versions. The documentation records the implementation as committed and identifies checks to perform; it does not claim that all data-quality tests were run.

## Data attribution

Healthcare data: [CMS Provider Data Catalog](https://data.cms.gov/provider-data/topics/hospitals). Demographics: [US Census Bureau, American Community Survey](https://data.census.gov/). Refer to the source-specific documentation and publication terms.
