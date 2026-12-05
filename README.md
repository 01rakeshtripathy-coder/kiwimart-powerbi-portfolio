# KiwiMart Retail | Power BI Portfolio

**Rakesh Kumar Tripathy** · Academic business intelligence project · New Zealand retail case study

An end-to-end analysis of recorded sales, active-member purchasing and data quality using **Power BI, Power Query, DAX and Excel reconciliation**. The project demonstrates how to turn a supplied retail workbook into decision-focused reporting while making data limitations explicit.

## Explore the work

- [Download the presentation](KiwiMart-Presentation.pptx?raw=true) — executive findings and speaker notes.
- [Download the complete Power BI project definitions](KiwiMart-PowerBI-Project.zip?raw=true) — PBIP, report and semantic-model folders. Extract the whole ZIP before opening.
- [Read the Sales DAX and Power Query definitions](Sales-DAX-and-PowerQuery.tmdl) — the measures and review logic used in the report.

**GitHub displays the project documentation and screenshots. It does not run an interactive Power BI report.** To use the interactive report, open the extracted project in Power BI Desktop and supply the authorised source workbook as described below.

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

## Dashboard previews

### 1. Operational Overview
Headline sales, year-on-year change, category/store/channel comparisons and an annual category comparison table.

![Operational Overview dashboard](01-operational-overview.png)

### 2. Trend and Loyalty Analysis
Monthly comparisons, time hierarchy, matched active-member counts and recorded sales per member by current tier.

![Trend and Loyalty Analysis dashboard](02-trends-and-loyalty.png)

### 3. Data Quality and Anomaly Review
Issue counts and rates, reasons, store comparisons, a scatter plot and record details for investigation. Supporting distribution and statistical analysis is available on the fourth page, **04 EDA**.

![Data Quality and Anomaly Review dashboard](03-data-quality.png)

Previews were updated on 6 December 2026 from the revised dashboard screenshots supplied by the author. Overview and Trends show 2024; Data Quality shows all years. The Overview issue rate is 5.41% for its 2024 selection, while the all-year quality rate is 5.29%. Member growth is displayed rounded to 0.8% (approximately 0.76% before rounding). These are static previews, not a live connection. The downloadable presentation and project package are unchanged by this screenshot update.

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

