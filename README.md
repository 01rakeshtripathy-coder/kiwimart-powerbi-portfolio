# KiwiMart Retail | Power BI Portfolio

**Rakesh Kumar Tripathy** · Academic business intelligence project · New Zealand retail case study

Where did recorded sales fall in 2024, and which records need checking first? This project explores both with an interactive dashboard built in **Power BI, Power Query and DAX**, with results reconciled in **Excel**.

| 2024 recorded sales | Change from 2023 | Sales per active member | Lines flagged for review |
|:---:|:---:|:---:|:---:|
| **NZ$6.17M** | **−5.39%** | **NZ$2,012** | **5.29%** |
| 22,324 sales lines | −NZ$351,254 | −6.09% from 2023 | 2,378 of 44,936, both years |

**The story in brief:** KiwiMart had slightly more active members in 2024, but recorded less in sales from each of them. Most of the net fall came from one category, Electronics. Before acting on the numbers, about one line in nineteen needs checking.

**Go to:** [Dashboard](#dashboard) · [Findings](#selected-findings) · [Methods](#methods-and-skills-demonstrated) · [Presentation](KiwiMart-Presentation.pptx?raw=true) · [DAX and Power Query](Sales-DAX-and-PowerQuery.tmdl)

## Dashboard

### 1. Operational Overview: sales fell, and stores felt it most

![Operational Overview dashboard for 2024: NZ$6.17M total sales, down 5.39%, 22,324 sales rows, 5.41% data error rate, with monthly, channel and store charts](01-operational-overview.png)

**What happened:** recorded sales fell from NZ$6.52M in 2023 to NZ$6.17M in 2024. November was the strongest month and August the weakest. Sales were lower than a year earlier in ten of the twelve months; only July and October improved.

**Where it happened:** in-store sales fell 6.92%, compared with 5.46% in the mobile app and 2.28% online. In-store is still the largest channel, at 55.69% of 2024 sales. Dunedin North recorded NZ$955K, nearly twice the next store.

**What I would look at next:** what changed in July and October, and how much the business relies on Dunedin North.

### 2. Trend and Loyalty Analysis: more members, less spend

![Trend and Loyalty Analysis dashboard for 2024: 3,067 active members, up 0.8%, with category share, category change and loyalty-tier comparisons](02-trends-and-loyalty.png)

**What happened:** active members grew from 3,044 to 3,067, but sales per active member fell 6.09%, from NZ$2,142 to NZ$2,012. Membership numbers alone would have hidden the problem.

**Where it happened:** Electronics makes up 74.43% of sales and fell by NZ$322K, or 6.55%. Homeware had the steepest percentage fall, at 16.56%. Health, Grocery and Beverages grew, but together added only NZ$34K. By current tier, sales per member fell for Bronze, Silver and Gold, and rose slightly for Platinum.

**What I would look at next:** whether Electronics customers bought less often, bought cheaper items or stopped buying, starting with Bronze and Silver members, who account for most sales.

### 3. Data Quality and Anomaly Review: two checks cover most of the problem

![Data Quality and Anomaly Review dashboard for both years: 2,378 flagged lines, 5.29% issue rate, NZ$606.6K flagged line value, 1,251 z-score flags](03-data-quality.png)

**What happened:** 2,378 sales lines, worth NZ$606.6K in recorded amounts, have a data-quality flag. Unresolved discounts (60.51%) and arithmetic mismatches (37.22%) explain almost all of them.

**Where it happened:** the problem is spread out. The eight stores with the highest rates sit between 5.42% and 6.06%, which points to a shared recording process rather than one store.

**Why context matters:** unusual values are counted separately from data-quality issues. Electronics has 91% of the IQR flags, mainly because its prices are much higher and one threshold is used for every category. An expensive item is not an error.

**What I would do next:** fix discount recording first, then recheck line totals, and test outlier thresholds set by category.

<details>
<summary>Notes on reading the screenshots</summary>

- Screenshots were updated on 18 December 2026. Pages 1 and 2 show 2024. Page 3 shows 2023 and 2024 together, so its issue rate is 5.29%, compared with 5.41% for 2024 alone on page 1.
- The monthly line on page 1 shows only 2024 because the Year filter is set to 2024. Year-on-year channel and monthly changes quoted above were calculated from the same source workbook.
- No records were supplied for 31 December 2024, which slightly affects the December and full-year comparisons.
- The stories describe patterns in the supplied data. They do not prove what caused them.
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

