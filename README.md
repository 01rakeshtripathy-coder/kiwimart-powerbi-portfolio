# KiwiMart Retail | Power BI Portfolio

**Rakesh Kumar Tripathy** · Academic business intelligence project · New Zealand retail case study

Where did recorded sales fall in 2024, and which records need checking first? This project explores both with an interactive dashboard built in **Power BI, Power Query and DAX**, with results reconciled in **Excel**.

| Total recorded sales | 2024 change | Active members | Lines flagged for review |
|:---:|:---:|:---:|:---:|
| **NZ$12.69M** | **−5.39%** | **3,798** | **5.29%** |
| 2023 and 2024 | compared with 2023 | across both years | 2,378 of 44,936 |

**Main finding:** Electronics accounted for 91.70% of the net fall in recorded sales.

**Go to:** [Dashboard](#dashboard) · [Findings](#selected-findings) · [Methods](#methods-and-skills-demonstrated) · [Presentation](KiwiMart-Presentation.pptx?raw=true) · [DAX and Power Query](Sales-DAX-and-PowerQuery.tmdl)

## Dashboard

### 1. Operational Overview
Headline sales, 2023 and 2024 monthly sales, channel share and store comparison, with a year, quarter and month drill-down.

![Operational Overview dashboard: NZ$12.69M total sales, 44,936 sales rows, 5.29% data error rate, with monthly, channel and store charts](01-operational-overview.png)

**What it shows:** stores took 56.16% of recorded sales, online 28.7% and the mobile app 15.14%. November and December were the strongest months.

### 2. Trend and Loyalty Analysis
Category share, category performance by year, and sales per active member by current loyalty tier.

![Trend and Loyalty Analysis dashboard: 3,798 active members, 0.8% member growth, with category and loyalty-tier comparisons](02-trends-and-loyalty.png)

**What it shows:** Electronics made up 74.91% of recorded sales. Sales per active member were lower in 2024 than in 2023 for every current tier except Platinum.

### 3. Data Quality and Anomaly Review
Issue rates by store, reasons for each flag, a quantity and amount scatter plot, and the records to investigate.

![Data Quality and Anomaly Review dashboard: 2,378 flagged lines, 5.29% issue rate, NZ$606.6K flagged line value](03-data-quality.png)

**What it shows:** unresolved discounts (1,439 lines) and arithmetic mismatches (885 lines) were the most common reasons for a flag.

<details>
<summary>Notes on reading the screenshots</summary>

- Screenshots were updated on 17 December 2026. All filters are set to "All", so the totals cover 2023 and 2024 together.
- **Sales YoY Growth %** shows "--" because no single year is selected. The 2024 change was −5.39%.
- The 3,798 active members are distinct customers across both years. The yearly counts are in the findings table below.
- These are static images, not a live report. The downloadable presentation and project package have not changed and may show an earlier layout. The package also has a fourth page, **04 EDA**, with distribution and statistical analysis.

</details>

## Business questions

1. Which categories and stores contribute to the change in recorded sales?
2. How do matched purchasing customers differ by current loyalty tier?
3. Which sales records require reconciliation before correction?

## Selected findings

| Measure | Finding |
|---|---|
| Retained sales lines | 44,936 after removing 33 exact duplicate rows |
| Recorded sales | NZ$6,522,154.97 in 2023; NZ$6,170,901.46 in 2024 |
| Annual change | −NZ$351,253.51 (−5.39%) |
| Electronics contribution | −NZ$322,088.52, or 91.70% of the net annual decline |
| Known active members | 3,044 in 2023; 3,067 in 2024 (+0.76%) |
| Sales per active member | NZ$2,142.47 in 2023; NZ$2,012.00 in 2024 |
| Quality review | 2,378 distinct lines (5.29%), associated with NZ$606,575.58 in recorded amounts |

These are findings from the supplied academic case dataset, not outcomes delivered for a commercial client. Amounts on flagged lines are **not estimated losses or recoverable revenue**.

## Explore the work

- [Download the presentation](KiwiMart-Presentation.pptx?raw=true) — executive findings and speaker notes.
- [Download the complete Power BI project definitions](KiwiMart-PowerBI-Project.zip?raw=true) — PBIP, report and semantic-model folders. Extract the whole ZIP before opening.
- [Read the Sales DAX and Power Query definitions](Sales-DAX-and-PowerQuery.tmdl) — the measures and review logic used in the report.

**GitHub displays the project documentation and screenshots. It does not run an interactive Power BI report.** To use the interactive report, open the extracted project in Power BI Desktop and supply the authorised source workbook as described below.

## Methods and skills demonstrated

- **Power Query:** typed source fields, exact duplicate removal, source issue retention and a unique review-row index.
- **Data modelling:** a sales fact table linked to Date, Stores, Products and Customers dimensions.
- **DAX:** SUM, COUNTROWS, DISTINCTCOUNT, CALCULATE, DIVIDE, SAMEPERIODLASTYEAR, REMOVEFILTERS and ALLSELECTED.
- **Analysis:** annual and monthly comparisons, category share, active-member denominators and statistical flags.
- **Quality controls:** missing-discount reconciliation, arithmetic tolerance, negative quantities, zero prices, conflicting IDs and unmatched customer checks.
- **Report design:** slicers, time hierarchies, navigation, reset bookmarks and purposeful conditional formatting.
- **Validation and communication:** Excel reconciliation, traceable assumptions and an executive presentation.

## Interpretation matters

- The grain is a recorded product line, not a reliable basket or shopping visit. Profit is not established by the supplied data.
- No records are supplied for 31 December 2024; full-year comparisons have this coverage limitation.
- Seven incomplete retransmissions and one conflicting sale-ID pair remain for investigation.
- Current loyalty tiers do not establish historical tier membership or causal programme effects.
- IQR and z-score thresholds use the full extract; flags identify unusual records, not confirmed errors or fraud. Individual tests overlap.
- The annual category comparison, annual tier measures and member-growth measure remove Date-table filters. Other applicable business filters still matter.
- The scatter includes broader review cases, while the quality detail table covers quality-flagged records.
- This is a local imported report. It is not presented as a deployed service with verified refresh, security or independent user acceptance.

## Open and refresh the project

1. Download and extract **KiwiMart-PowerBI-Project.zip**.
2. Keep `KiwiMart.pbip`, `KiwiMart.Report` and `KiwiMart.SemanticModel` together.
3. Obtain an authorised copy of `Scenario_1_KiwiMart_Retail.xlsx` containing the Sales, Customers, Products and Stores sheets.
4. Open `KiwiMart.pbip` in a current Power BI Desktop version supporting Power BI projects.
5. In **Transform data → Manage parameters**, set `SourceWorkbookPath` to your workbook's full path, then refresh.

The default `C:\KiwiMartData\Scenario_1_KiwiMart_Retail.xlsx` is a placeholder. The public copy replaces machine-specific source paths with this parameter; calculations are preserved. The source workbook, imported-data cache, local settings and authentication material are not included. Without the authorised data, use the previews and presentation to assess the work; the report cannot refresh.

## Attribution and portfolio scope

Prepared for an NZSE applied business intelligence assessment using the supplied KiwiMart retail scenario. Dataset and course materials remain subject to their owners' terms and are not redistributed here. No licence to the source dataset is granted by this repository.

The public presentation copy removes the student number. The original assessment files are unchanged.

## Résumé project description

**KiwiMart Retail Analytics — Power BI, DAX, Power Query and Excel**  
Built an academic retail BI solution covering 44,936 retained sales lines, with sales and loyalty KPIs, category comparisons, and record-level data-quality review; reconciled results in Excel and communicated findings through an executive presentation.

