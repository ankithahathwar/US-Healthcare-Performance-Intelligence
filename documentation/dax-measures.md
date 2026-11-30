# DAX measures

The imported semantic model defines **49 explicit measures** in [`_Measures.tmdl`](../powerbi/US-Healthcare-Performance.SemanticModel/definition/tables/_Measures.tmdl). This reference reproduces their expressions from the committed model, grouped by analytical purpose. Names (including legacy and alternate measures) are preserved. The expressions are not newly written calculations; the explanatory notes clarify their interpretation.

## Interpretation conventions

- DAX measures respond to the filter context propagated through the semantic model. The source stores percentages on the scale supplied by the underlying data; ratios calculated using DIVIDE are fractions unless formatted otherwise.
- Hospital-measure counts are not patient counts or unique hospitals across multiple measures. Rates with different denominators or clinical definitions should not be pooled without an appropriate weighting method.
- Averages of state or hospital values are unweighted where the expression uses AVERAGE or AVERAGEX. Averages of confidence limits do not create a valid pooled confidence interval. Use the HAI benchmark within one appropriate measure/family, state and reporting period.
- Legacy/alternate expressions are documented for completeness, not presented as independently validated alternatives.

## Hospital coverage and quality

### Total Hospitals

Distinct facility IDs in the current filter context.

```dax
Total Hospitals =
DISTINCTCOUNT(
    'Dim_Hospital'[Facility ID]
)
```

### Hospitals Rated

Counts facilities with a nonblank overall rating.

```dax
Hospitals Rated =
CALCULATE(
[Total Hospitals],
    FILTER(
        'Dim_Hospital',
        NOT ISBLANK('Dim_Hospital'[Hospital overall rating])
    )
)
```

### Average Hospital Rating

Unweighted mean of available hospital ratings.

```dax
Average Hospital Rating =
AVERAGE('Dim_Hospital'[Hospital overall rating])
```

### Excellent Hospitals

Counts facilities rated 5.

```dax
Excellent Hospitals =
CALCULATE(
[Total Hospitals],
    'Dim_Hospital'[Hospital overall rating] = 5
)
```

### Above Average Hospitals

Counts facilities rated 4 or 5; includes excellent hospitals.

```dax
Above Average Hospitals =
CALCULATE(
[Total Hospitals],
    'Dim_Hospital'[Hospital overall rating] >= 4
)
```

### Rating Coverage %

Rated facilities divided by all facilities; returns 0 for zero denominator.

```dax
Rating Coverage % =
DIVIDE([Hospitals Rated], [Total Hospitals], 0)
```

### Total Mortality Measures

Sum of facility mortality measure counts, not number of deaths.

```dax
Total Mortality Measures =
SUM('Fact_Hospital_Quality'[Count of Facility MORT Measures])
```

### Mortality Measures Better

Sum of facility mortality measures classified better.

```dax
Mortality Measures Better =
SUM('Fact_Hospital_Quality'[Count of MORT Measures Better])
```

### Mortality Measures Worse

Sum of facility mortality measures classified worse.

```dax
Mortality Measures Worse =
SUM('Fact_Hospital_Quality'[Count of MORT Measures Worse])
```

### Mortality Better %

Better mortality measure count divided by total reported facility mortality measures.

```dax
Mortality Better % =
DIVIDE(
[Mortality Measures Better],
    [Total Mortality Measures],
    0
)
```

### Total Readmission Measures

Sum of facility readmission measure counts, not patient readmissions.

```dax
Total Readmission Measures =
SUM('Fact_Hospital_Quality'[Count of Facility READM Measures])
```

### Hospitals by Ownership

Alias for Total Hospitals; ownership context comes from the visual.

```dax
Hospitals by Ownership =
[Total Hospitals]
```

## Patient experience and infection benchmarks

### Nurse Always Percentage

Mean HCAHPS answer percent for H_COMP_1_A_P.

```dax
Nurse Always Percentage =
CALCULATE(
    AVERAGE(
        'Inpatient_Patient_Experience'[HCAHPS Answer Percent]
    ),
    'Inpatient_Patient_Experience'[HCAHPS Measure ID]
        = "H_COMP_1_A_P"
)
```

### HAI SIR

Mean score for standardized infection ratio rows.

```dax
HAI SIR =
CALCULATE(
    AVERAGE(
        'Healthcare_Associated_Infections-State'[Score]
    ),
    'Healthcare_Associated_Infections-State'[HAI Measure Type]
        = "Standardized Infection Ratio"
)
```

### HAI CI Lower

Mean score for lower confidence limit rows.

```dax
HAI CI Lower =
CALCULATE(
    AVERAGE(
        'Healthcare_Associated_Infections-State'[Score]
    ),
    'Healthcare_Associated_Infections-State'[HAI Measure Type]
        = "Lower Confidence Limit"
)
```

### HAI CI Upper

Mean score for upper confidence limit rows.

```dax
HAI CI Upper =
CALCULATE(
    AVERAGE(
        'Healthcare_Associated_Infections-State'[Score]
    ),
    'Healthcare_Associated_Infections-State'[HAI Measure Type]
        = "Upper Confidence Limit"
)
```

### HAI Benchmark Assessment

Labels higher/lower than expected when the reported interval is entirely above/below 1; otherwise not significantly different; blank if any component is missing.

```dax
HAI Benchmark Assessment =
VAR SIR_Value = [HAI SIR]
VAR Lower_CI = [HAI CI Lower]
VAR Upper_CI = [HAI CI Upper]

RETURN
SWITCH(
    TRUE(),

    ISBLANK(SIR_Value)
        || ISBLANK(Lower_CI)
        || ISBLANK(Upper_CI),
        BLANK(),

    Lower_CI > 1,
        "Higher than Expected",

    Upper_CI < 1,
        "Lower than Expected",

    "Not Significantly Different"
)
```

## Safety, care and readmissions

### Complication Hospitals Worse

Sum of worse hospital counts across selected complication records.

```dax
Complication Hospitals Worse =
SUM(
    'Complications_and_Deaths-State'[Number of Hospitals Worse]
)
```

### Complication Hospitals Eligible

Sum of better, same and worse hospital counts; excludes too-few cases.

```dax
Complication Hospitals Eligible =
SUM(
    'Complications_and_Deaths-State'[Number of Hospitals Better]
)
+
SUM(
    'Complications_and_Deaths-State'[Number of Hospitals Same]
)
+
SUM(
    'Complications_and_Deaths-State'[Number of Hospitals Worse]
)
```

### Complication Worse %

Worse counts divided by eligible counts; blank if denominator is unavailable.

```dax
Complication Worse % =
DIVIDE(
    [Complication Hospitals Worse],
    [Complication Hospitals Eligible],
    BLANK()
)
```

### HAI States Reporting

Distinct states with a nonblank SIR score.

```dax
HAI States Reporting =
CALCULATE(
    DISTINCTCOUNT(
        'Healthcare_Associated_Infections-State'[State]
    ),
    'Healthcare_Associated_Infections-State'[HAI Measure Type]
        = "Standardized Infection Ratio",
    NOT ISBLANK(
        'Healthcare_Associated_Infections-State'[Score]
    )
)
```

### Maternal Average Score

Unweighted mean of selected maternal scores.

```dax
Maternal Average Score =
AVERAGE(
    'Maternal_Health-State_2'[Score]
)
```

### Outpatient Average Answer Value

Unweighted mean of selected outpatient answer percentages.

```dax
Outpatient Average Answer Value =
AVERAGE(
    'State_Hospital_Outpatient_Experience'[OAS CAHPS Answer Percent]
)
```

### ED Median Stay Minutes

Mean of state-level reported OP_18a scores; not a pooled patient-level median.

```dax
ED Median Stay Minutes =
CALCULATE(
    AVERAGE(
        'Timely_and_Effective_Care-State'[Score]
    ),
    'Timely_and_Effective_Care-State'[Measure ID] = "OP_18a"
)
```

### Readmission Worse Share old

Legacy state-table ratio of worse counts to better/same/worse counts.

```dax
Readmission Worse Share old =
DIVIDE(
    SUM('Unplanned_Hospital_Visits-State'[Number of Hospitals Worse]),
    SUM('Unplanned_Hospital_Visits-State'[Number of Hospitals Better])
    + SUM('Unplanned_Hospital_Visits-State'[Number of Hospitals Same])
    + SUM('Unplanned_Hospital_Visits-State'[Number of Hospitals Worse])
)
```

### Readmission Better Count

Sum of facility READM measures classified better.

```dax
Readmission Better Count =
SUM('Fact_Hospital_Quality'[Count of READM Measures Better])
```

### Readmission Same Count

Sum of facility READM measures classified no different.

```dax
Readmission Same Count =
SUM('Fact_Hospital_Quality'[Count of READM Measures No Different])
```

### Readmission Worse Count

Sum of facility READM measures classified worse.

```dax
Readmission Worse Count =
SUM('Fact_Hospital_Quality'[Count of READM Measures Worse])
```

### Readmission WorseShare

Worse facility measure counts divided by better, same and worse counts.

```dax
Readmission WorseShare =
DIVIDE(
[Readmission Worse Count],
    [Readmission Better Count]
        + [Readmission Same Count]
        + [Readmission Worse Count]
)
```

### Readmission States Reported

Counts states whose selected facility comparison counts total more than zero.

```dax
Readmission States Reported =
COUNTROWS(
    FILTER(
        VALUES('Dim_Hospital'[State]),
        CALCULATE(
            [Readmission Better Count]
            + [Readmission Same Count]
            + [Readmission Worse Count]
        ) > 0
    )
)
```

## Spending and efficiency

### Average Medicare Spending Ratio

Unweighted mean of available Medicare spending ratios.

```dax
Average Medicare Spending Ratio =
AVERAGE(
'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
)
```

### States with Spending Data

Distinct states with a nonblank spending ratio.

```dax
States with Spending Data =
CALCULATE(
DISTINCTCOUNT(
        'Medicare_Hospital_Spending_Per_Patient-State'[State]
    ),
    NOT(
        ISBLANK(
            'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
        )
    )
)
```

### Minimum Spending Ratio

Minimum selected spending ratio.

```dax
Minimum Spending Ratio =
MIN(
'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
)
```

### Maximum Spending Ratio

Maximum selected spending ratio.

```dax
Maximum Spending Ratio =
MAX(
'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
)
```

### States Below Spending Reference

Counts selected states whose mean ratio compares below 1; explicitly excluding blanks would make the intent safer.

```dax
States Below Spending Reference =
COUNTROWS(
FILTER(
        VALUES(
            'Medicare_Hospital_Spending_Per_Patient-State'[State]
        ),
        CALCULATE(
            AVERAGE(
                'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
            )
        ) < 1
    )
)
```

### States Above Spending Reference

Counts selected states whose mean ratio is above 1.

```dax
States Above Spending Reference =
COUNTROWS(
FILTER(
        VALUES(
            'Medicare_Hospital_Spending_Per_Patient-State'[State]
        ),
        CALCULATE(
            AVERAGE(
                'Medicare_Hospital_Spending_Per_Patient-State'[Medicare_Spending_Ratio]
            )
        ) > 1
    )
)
```

## Regional demographics and access

### Total Population

Sum of selected state population counts.

```dax
Total Population =
SUM('dim_state'[Population])
```

### Population 65 Plus

Sum of selected age-65-plus population counts.

```dax
Population 65 Plus =
SUM('dim_state'[Age65Plus_Count])
```

### Population 65 Plus %

Age-65-plus count divided by population.

```dax
Population 65 Plus % =
DIVIDE(
    [Population 65 Plus],
    [Total Population]
)
```

### Hospitals per 100K

Distinct facilities per 100,000 selected residents.

```dax
Hospitals per 100K =
DIVIDE(
    [Total Hospitals] * 100000,
    [Total Population]
)
```

### Average Median Age

Mean of selected state median ages, not the national population median.

```dax
Average Median Age =
AVERAGE('dim_state'[Median_Age])
```

### Female Population %

Female count divided by total population.

```dax
Female Population % =
DIVIDE(
    SUM('dim_state'[Female_Count]),
    [Total Population]
)
```

### Under 18 Population %

Unweighted average of state under-18 percentages.

```dax
Under 18 Population % =
AVERAGE('dim_state'[Under18_Pct])
```

### Birthing Friendly Hospitals

Distinct facility count with birthing-friendly designation equal to Yes.

```dax
Birthing Friendly Hospitals =
CALCULATE(
DISTINCTCOUNT('Dim_Hospital'[Facility ID]),
    'Dim_Hospital'[Meets criteria for birthing friendly designation]
        = "Yes"
)
```

## Context-sensitive comparison and benchmarking

### HAI CI Lower1

Alternate lower-limit calculation requiring one HAI family and filtering measure-ID suffix.

```dax
HAI CI Lower1 =
IF(
HASONEVALUE(
        'Healthcare_Associated_Infections-State'[HAI Family]
    ),
    CALCULATE(
        AVERAGE(
            'Healthcare_Associated_Infections-State'[Score]
        ),
        FILTER(
            ALL(
                'Healthcare_Associated_Infections-State'[Measure ID]
            ),
            RIGHT(
                'Healthcare_Associated_Infections-State'[Measure ID],
                8
            ) = "_CILOWER"
        )
    )
)
```

### HAI CI Upper1

Alternate upper-limit calculation requiring one HAI family and filtering measure-ID suffix.

```dax
HAI CI Upper1 =
IF(
HASONEVALUE(
        'Healthcare_Associated_Infections-State'[HAI Family]
    ),
    CALCULATE(
        AVERAGE(
            'Healthcare_Associated_Infections-State'[Score]
        ),
        FILTER(
            ALL(
                'Healthcare_Associated_Infections-State'[Measure ID]
            ),
            RIGHT(
                'Healthcare_Associated_Infections-State'[Measure ID],
                8
            ) = "_CIUPPER"
        )
    )
)
```

### Comp Category Hospital Count

Uses disconnected comparison category and a single measure ID to select better/same/worse counts.

```dax
Comp Category Hospital Count =
IF(
HASONEVALUE(
        'Complications_and_Deaths-State'[Measure ID]
    ),
    SWITCH(
        SELECTEDVALUE(
            'Comp_Comparison_Category'[Category]
        ),
        "Better",
            SUM(
                'Complications_and_Deaths-State'[Number of Hospitals Better]
            ),
        "Same",
            SUM(
                'Complications_and_Deaths-State'[Number of Hospitals Same]
            ),
        "Worse",
            SUM(
                'Complications_and_Deaths-State'[Number of Hospitals Worse]
            )
    )
)
```

### Cost Quality Segment

Classifies state by spending ratio relative to 1 and rating relative to the selected-state benchmark.

```dax
Cost Quality Segment =
VAR Spending = [Average Medicare Spending Ratio]
VAR Rating = [Average Hospital Rating]
VAR BenchmarkRating =
    CALCULATE(
        [Average Hospital Rating],
        ALLSELECTED('dim_state'[State])
    )
RETURN
IF(
    ISBLANK(Spending)
        || ISBLANK(Rating)
        || ISBLANK(BenchmarkRating),
    BLANK(),
    SWITCH(
        TRUE(),
        Spending < 1 && Rating >= BenchmarkRating,
            "Lower spending | Higher rating",
        Spending >= 1 && Rating >= BenchmarkRating,
            "Higher spending | Higher rating",
        Spending < 1 && Rating < BenchmarkRating,
            "Lower spending | Lower rating",
        "Higher spending | Lower rating"
    )
)
```

### All-State Nurse Always Benchmark

Arithmetic average of state-level nurse-always percentages after clearing the state-name column filter; other filters can still apply.

```dax
All-State Nurse Always Benchmark =
AVERAGEX(
ALL('dim_state'[State]),
    CALCULATE(
        [Nurse Always Percentage]
    )
)
```

## Related calculated columns and helper table

- `Dim_Hospital[Hospital Rating Category]` classifies overall ratings from Very Low through Excellent, with a separate Not Rated label; `Hospital Rating Sort` supports ordering.
- `Healthcare_Associated_Infections-State[HAI Family]` maps HAI_1 through HAI_6 to infection families; `HAI Measure Type` distinguishes SIR, lower/upper confidence limit, and other rows.
- `dim_state[MSPB Reference Group]` labels below/at/above reference, unreported and duplicate-period cases using matching state codes and LOOKUPVALUE. Multiple differing matches may still cause a lookup error; uniqueness should be tested before refresh.
- `Comp_Comparison_Category` is a disconnected calculated table with Better, Same and Worse. Its selection is consumed by Comp Category Hospital Count.

See [data modelling](data-modelling.md) for filter paths and [data cleaning](data-cleaning.md) for source transformations.
