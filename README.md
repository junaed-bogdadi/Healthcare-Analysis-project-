<div align="center">

# Healthcare Financial & Service Analytics

### Healthcare Business Intelligence | Financial Analytics | Service Performance

An interactive Power BI analytics solution designed to
evaluate healthcare billing, treatment expenditure,
insurance coverage, and service-level financial patterns.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Healthcare Analytics](https://img.shields.io/badge/Healthcare_Analytics-00897B?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-14213D?style=for-the-badge)
![Financial Analytics](https://img.shields.io/badge/Financial_Analytics-1565C0?style=for-the-badge)

[Dashboard](#dashboard-preview) •
[Financial Overview](#financial-performance-overview) •
[DAX Measures](#dax-measure-library) •
[Download Project](#download-project)

</div>

---

## Executive Summary

This project transforms healthcare visit-level data
into a centralized business intelligence reporting
solution using Microsoft Power BI.

The analytical framework examines treatment costs,
medication expenses, insurance coverage, room charges,
calculated billing amounts, and patient out-of-pocket exposure.

The objective is to support descriptive financial reporting
and identify opportunities for further operational analysis
across healthcare departments, procedures, and service types.

---

## Financial Performance Overview

<div align="center">

| Total Billing | Treatment Cost | Insurance Coverage |
|:-------------:|:--------------:|:------------------:|
| **$3.4M** | **$2.6M** | **$2.2M** |

| Medication Cost | Out-of-Pocket Amount | Room Charges |
|:---------------:|:--------------------:|:------------:|
| **$546.0K** | **$1.1M** | **$179.6K** |

</div>

> All figures are rounded values displayed in the
> published dashboard. Billing represents calculated charges,
> not necessarily collected revenue or profit.

---

## Dashboard Preview

<div align="center">

<img src="./screenshort%201.jpeg" alt="Healthcare Financial and Service Analytics Dashboard" width="100%">

*Healthcare Financial Intelligence Dashboard developed using Power BI.*

</div>

### Analytical Coverage

- Treatment and medication cost analysis
- Insurance coverage monitoring
- Patient out-of-pocket financial exposure
- Department-wise billing contribution
- Procedure-associated billing analysis
- Diagnosis and service-type composition
- Geographic billing visualization
- Interactive department, procedure, diagnosis and date filters

---

## Business Objectives

- Monitor healthcare billing and associated financial amounts.
- Evaluate treatment, medication, and room charges.
- Compare billing contributions across departments.
- Examine insurance coverage and out-of-pocket exposure.
- Explore service-type billing patterns across diagnoses.
- Support healthcare financial reporting.
- Identify areas requiring further operational investigation.

---

## Data Model Architecture

The documented model combines a central visit-level
fact table with supporting dimension tables.

| Table | Business Purpose |
|:------|:-----------------|
| Fact_visits | Visit-level financial and service information |
| patients Table | Patient demographics |
| providers Table | Healthcare provider information |
| department Table | Department classification |
| diagnose Table | Diagnosis information |
| procedures Table | Procedure information |
| insurance Table | Insurance provider details |
| cities Table | Geographic information |
| Date Table | Calendar-based analysis |

### Conceptual Data Model

```mermaid
flowchart TD
    A[Patients] --> F[Fact Visits]
    B[Providers] --> F
    C[Departments] --> F
    D[Diagnoses] --> F
    E[Procedures] --> F
    G[Insurance] --> F
    H[Date Table] --> F
    I[Cities] --> A
    F --> J[Financial Measures]
    J --> K[Healthcare Dashboard]
```

> This diagram presents the conceptual data model.
> Actual relationship cardinality and filter directions
> require verification in Power BI.

---

## Financial KPI Definitions

| KPI | Calculation |
|:----|:------------|
| Treatment Cost | Sum of treatment cost values |
| Medication Cost | Sum of medication cost values |
| Room Charge | Length of Stay × Daily Room Rate |
| Billing Amount | Treatment Cost + Medication Cost + Room Charge |
| Insurance Coverage | Sum of recorded coverage amounts |
| Out-of-Pocket Amount | Billing Amount - Insurance Coverage |

---

## Average Financial Metrics

| Metric | Displayed Average |
|:-------|------------------:|
| Billing Amount | $671 |
| Treatment Cost | $526 |
| Insurance Coverage | $456 |
| Out-of-Pocket Amount | $226 |
| Room Charge | $146 |
| Medication Cost | $109 |

The displayed averages may be calculated using
different nonblank record counts.

Consequently, the averages should not be added
or subtracted without validating their denominators.

---

## DAX Measure Library

The following examples use the documented
Power BI table and field names.

### Total Treatment Cost

```dax
Total Treatment Cost =
SUM(
    Fact_visits[Treatment Cost]
)
```

### Total Medication Cost

```dax
Total Medication Cost =
SUM(
    Fact_visits[Medication Cost]
)
```

### Total Room Charge

```dax
Total Room Charge =
SUM(
    Fact_visits[Room Charge]
)
```

### Total Insurance Coverage

```dax
Total Insurance Coverage =
SUM(
    Fact_visits[Insurance Coverage]
)
```

### Total Billing Amount

```dax
Total Billing Amount =
[Total Treatment Cost] +
[Total Medication Cost] +
[Total Room Charge]
```

### Total Out-of-Pocket Amount

```dax
Total Out-of-Pocket Amount =
[Total Billing Amount] -
[Total Insurance Coverage]
```

### Average Billing Amount

```dax
Average Billing Amount =
AVERAGE(
    Fact_visits[Billing Amount]
)
```

### Insurance Coverage Ratio

```dax
Insurance Coverage Ratio =
DIVIDE(
    [Total Insurance Coverage],
    [Total Billing Amount],
    BLANK()
)
```

Format the coverage ratio as a percentage.

This proposed metric requires validation
of coverage and billing definitions.

---

## Calculated Columns

### Length of Stay — Proposed Validation

```dax
Validated Length of Stay =
VAR AdmissionDate =
    Fact_visits[Admitted Date]

VAR DischargeDate =
    Fact_visits[Discharge Date]

RETURN
    IF(
        ISBLANK(AdmissionDate) ||
        ISBLANK(DischargeDate) ||
        DischargeDate < AdmissionDate,
        BLANK(),
        DATEDIFF(
            AdmissionDate,
            DischargeDate,
            DAY
        )
    )
```

Same-day stays return zero days under this calculation.
The actual billing policy for same-day stays
should be confirmed separately.

### Validated Room Charge

```dax
Validated Room Charge =
IF(
    ISBLANK(Fact_visits[Validated Length of Stay]) ||
    ISBLANK(Fact_visits[Room Charges(daily rate)]),
    BLANK(),
    Fact_visits[Validated Length of Stay] *
    Fact_visits[Room Charges(daily rate)]
)
```

> The validated columns are proposed improvements.
> They have not been implemented in the original template.

---

## Billing Contribution Measures

### Department Billing Share

```dax
Department Billing Share =
DIVIDE(
    [Total Billing Amount],
    CALCULATE(
        [Total Billing Amount],
        REMOVEFILTERS(
            'department Table'[Department]
        )
    ),
    BLANK()
)
```

### Procedure Billing Share

```dax
Procedure Billing Share =
DIVIDE(
    [Total Billing Amount],
    CALCULATE(
        [Total Billing Amount],
        REMOVEFILTERS(
            'procedures Table'[Procedure]
        )
    ),
    BLANK()
)
```

These measures remove the corresponding category
filter while retaining other applicable filters.

---

## Key Business Insights

### 01 — Department-wise Billing Performance

| Department | Billing Amount | Displayed Share |
|:-----------|---------------:|----------------:|
| Cardiology | $850K | 25% |
| Orthopedics | $810K | 24% |
| General Surgery | $780K | 23% |
| Neurology | $480K | 14% |
| Pediatrics | $430K | 13% |

Cardiology generates the highest displayed
billing contribution.

**Business Implication:** Examine visit volume,
service mix, and charge levels before evaluating
department-level financial performance.

Higher billing does not necessarily indicate
higher profitability or operational efficiency.

---

### 02 — Procedure-associated Billing

| Procedure | Billing Amount | Billing Share |
|:----------|---------------:|--------------:|
| X-Ray | $1.05M | 31.39% |
| CT Scan | $0.81M | 24.00% |
| MRI Scan | $0.60M | 17.90% |
| Ultrasound | $0.48M | 14.34% |
| Blood Test | $0.41M | 12.36% |

X-Ray-associated visit records represent the
largest displayed billing contribution.

**Business Implication:** Investigate service volume,
visit composition, and charge structures.

These amounts represent visit-level billing grouped
by procedure, not standalone procedure fees.

---

### 03 — Diagnosis & Service-Type Analysis

| Diagnosis | Emergency | Inpatient | Outpatient |
|:----------|----------:|----------:|-----------:|
| Hypertension | 22.26% | 23.83% | 53.92% |
| Appendicitis | 21.66% | 22.21% | 56.13% |
| Asthma | 29.71% | 29.62% | 40.66% |
| Fracture | 29.62% | 28.54% | 41.84% |
| Migraine | 27.51% | 27.17% | 45.32% |

Outpatient services represent the largest
displayed billing share within each listed diagnosis.

**Business Implication:** Investigate service-level
financial patterns and supporting visit volumes.

These percentages describe billing composition,
not patient distribution or clinical outcomes.

---

### 04 — Insurance & Patient Financial Exposure

The dashboard displays approximately:

- **$2.2M in insurance coverage**
- **$1.1M in calculated out-of-pocket amounts**

**Business Implication:** Reconcile billing amounts,
insurance coverage, adjustments, and payment records
before assessing outstanding patient balances.

---

## Strategic Business Recommendations

| Business Area | Recommended Action |
|:--------------|:-------------------|
| Financial Reporting | Separate billed and collected amounts |
| Department Analysis | Introduce comparable per-visit metrics |
| Insurance | Validate coverage and billing adjustments |
| Room Charges | Verify admission and discharge records |
| Service Operations | Evaluate visit volume and service composition |
| Data Quality | Validate missing values and lookup relationships |
| Management Reporting | Develop financial performance benchmarks |

---

## Tools & Technologies

| Technology | Application |
|:-----------|:------------|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | Financial measures and calculated columns |
| Data Modeling | Fact and dimension table organization |
| CSV | Referenced source data format |

---

## Repository Structure

```text
Healthcare-Analysis-project-/
│
├── Healthcare Analysis project .pbit
├── screenshort 1.jpeg
└── README.md
```

---

## Download Project

<div align="center">

[![Download Power BI Template](https://img.shields.io/badge/Download_Power_BI_Template-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](./Healthcare%20Analysis%20project%20.pbit)

[![View Repository](https://img.shields.io/badge/View_GitHub_Repository-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi/Healthcare-Analysis-project-)

</div>

---

## How to Open the Project

1. Download the Power BI template.
2. Open the `.pbit` file using Power BI Desktop.
3. Obtain compatible source CSV files:

   - cities.csv
   - department.csv
   - diagnose.csv
   - insurance.csv
   - patients.csv
   - procedures.csv
   - providers.csv
   - visits.csv

4. Open Power Query Editor.
5. Update the source folder paths.
6. Validate source schemas and relationships.
7. Apply the changes and refresh the report.
8. Explore the available dashboard filters.

> **Important:** Source CSV files are not included
> in this repository. Compatible source data is
> required to refresh the template.

---

## Analytical Limitations

- The source reporting period is not documented.
- Financial values are rounded dashboard figures.
- Billing does not establish collected revenue or profit.
- Source calculations have not been independently reproduced.
- Average measures may use different record counts.
- Geographic categories require validation.
- Data relationships and lookup-key uniqueness
  require further verification.
- The published screenshot documents only one report page.

---

## Future Enhancements

- Patient visit volume analysis
- Average length-of-stay monitoring
- Insurance claim reconciliation
- Billing versus payment analysis
- Outstanding balance reporting
- Patient satisfaction analytics
- Department-level financial benchmarking
- Automated data quality validation
- Parameterized source connections
- Enhanced dashboard accessibility and readability

---

## Data Privacy & Responsible Use

This project is presented as an analytics portfolio
and educational reporting exercise.

Any future publication of source healthcare data
should use appropriately authorized, anonymized data.

The dashboard is not intended for clinical decisions,
diagnosis, treatment recommendations, or patient-level
financial determinations.

---

## About the Author

<div align="center">

### Junaed Bogdadi

**Data Analytics & Business Intelligence Portfolio**

Power BI · DAX · Healthcare Analytics · Data Visualization

[![GitHub Profile](https://img.shields.io/badge/GitHub-Junaed_Bogdadi-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi)

---

**Transforming Healthcare Data into Meaningful Financial Intelligence**

</div>
