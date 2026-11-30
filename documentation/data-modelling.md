# Data modelling

## Design

The committed model combines state-level and hospital-level subject areas. It uses a shared geography dimension, a facility dimension/fact split and state-level subject tables. This is a multi-fact analytical model with shared dimensions rather than one fully flattened dataset or a strict single star schema.

[View model diagram](../dashboard%20and%20modelling/datamodel.png)

## Table inventory and grain

| Table | Role | Expected grain | Join key |
| --- | --- | --- | --- |
| dim_state | Geographic/demographic dimension | State | State_Code |
| Dim_Hospital | Facility dimension | Facility | Facility ID; State |
| Fact_Hospital_Quality | Facility-level fact | Facility quality summary | Facility ID |
| Complications_and_Deaths-State | State fact | State, measure, reporting period | State |
| Inpatient_Patient_Experience | State fact | State, survey measure/answer, period | State |
| Healthcare_Associated_Infections-State | State fact | State, measure, period | State |
| Maternal_Health-State_2 | State fact | State, measure, period | State |
| Medicare_Hospital_Spending_Per_Patient-State | State spending table | State in current model; dates retained | State |
| State_Hospital_Outpatient_Experience | State fact | State, survey measure/answer, period | State |
| Timely_and_Effective_Care-State | State fact | State, condition/measure, period | State |
| Unplanned_Hospital_Visits-State | State fact | State, measure, period | State |
| _Measures | Measure container | Hidden placeholder column | None |
| Comp_Comparison_Category | Disconnected calculated helper | Better/Same/Worse category | None |

These 12 non-date tables comprise 10 business data tables and two analytical helpers. The model also contains 16 hidden automatic local date tables and one date-table template; they are not counted as business datasets. All business partitions are imported. The stated grains reflect the model design, not a fresh uniqueness audit.

## Relationship inventory

[Exact relationship definitions](../powerbi/US-Healthcare-Performance.SemanticModel/definition/relationships.tmdl)

| From (many side unless noted) | To | Cardinality | Filter direction |
| --- | --- | --- | --- |
| Complications_and_Deaths-State[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Inpatient_Patient_Experience[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Healthcare_Associated_Infections-State[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Maternal_Health-State_2[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| State_Hospital_Outpatient_Experience[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Timely_and_Effective_Care-State[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Unplanned_Hospital_Visits-State[State] | dim_state[State_Code] | Many-to-one | State dimension to fact |
| Dim_Hospital[State] | dim_state[State_Code] | Many-to-one | State dimension to hospital dimension |
| Fact_Hospital_Quality[Facility ID] | Dim_Hospital[Facility ID] | One-to-one | Both directions |
| dim_state[State_Code] | Medicare_Hospital_Spending_Per_Patient-State[State] | One-to-one | Both directions |

For relationships without explicit cardinality/direction overrides, the TMDL defaults apply. The actual model therefore has eight business many-to-one relationships and two bidirectional one-to-one relationships. It also contains 16 automatic date relationships, for reporting-date columns in the seven state-level subject tables. The model includes additional hidden date-table definitions; these are Power BI-generated structures. No shared explicit calendar dimension is implemented. 

## Filter propagation and analytical design

- Selecting a state in the common dimension can filter state-level data and facility information. Facility filters propagate through the one-to-one hospital quality link.
- Hospital attributes (ownership, rating, type, etc.) remain in Dim_Hospital; facility quality counts remain in Fact_Hospital_Quality. Both derive from the same cleaned staging query.
- Demographic denominators are kept at state grain. Hospitals per 100K uses the distinct facility count divided by state population multiplied by 100,000.
- The disconnected category helper allows a DAX measure to choose which comparison count to return without reshaping the source counts.
- HAI family/type and hospital rating categories are calculated columns, enabling filtering and sorting; spending reference labels are also derived in the model.
- Bidirectional spending filtering can change which geography rows remain visible. Be deliberate when interpreting other state-based measures in spending-filtered contexts.

## Model limitations and recommended checks

The current spending relationship assumes one row per state; future releases with multiple periods may require a state-to-many relationship and a period key. The existing facility one-to-one also depends on unique Facility ID values on both sides. No primary-key constraint or fresh data audit was performed here. For longitudinal analysis, consider an explicit shared date/period dimension instead of separate auto-date tables. Review unmatched state codes and territory coverage. Do not equate summed measure comparisons with distinct hospitals across measures, or unweighted state means with population-weighted national estimates.

See [DAX reference](dax-measures.md) for formulas, and [data cleaning](data-cleaning.md) for partition logic.
