# B2B SaaS Weekly Finance Control, Burn Rate & MRR Variance Excel Template (NRR, GRR & BvA Analyzer)

<img width="1920" height="790" alt="B2B SaaS Weekly Finance Control Executive Dashboard" src="https://github.com/user-attachments/assets/42ffbf57-1f2d-4985-baf0-5556376a1749" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Tool Type: SaaS FP&A & Variance Control](https://img.shields.io/badge/Tool-SaaS%20FP%26A%20%26%20Variance%20Control-0F766E)
![Format: Excel Workbook + Browser Trial](https://img.shields.io/badge/Format-Excel%20Workbook%20%2B%20Browser%20Trial-2563EB)

A **B2B SaaS Weekly Financial Control, MTD Cash Burn Rate, and MRR/ARR Variance Excel Workbook (`.xlsx`)** built for venture-backed SaaS CEOs, Fractional CFOs, Heads of Finance, and FP&A analysts. It consolidates weekly accrual burn pacing, four-part MRR waterfall movements, Net Revenue Retention (NRR) and Gross Revenue Retention (GRR), demo-to-close sales funnel conversion, fully loaded departmental payroll, cross-system variance exceptions, and post-close Budget vs. Actual (BvA) calibration inside one auditable spreadsheet workflow—weeks before outsourced accounting closes the monthly books.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/SaaS-Weekly-Finance-Control/) — Explore a representative weekly SaaS KPI dashboard, burn pacing alert, and MRR waterfall workflow in your browser. This browser trial demonstrates the problem-solving process; it does not include the full seven-worksheet Excel architecture, multi-system structured intake tables, exception and cost-action governance logs, or post-close actuals reconciliation.

**Use the Excel workbench:** [Get the B2B SaaS Weekly Financial Control Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/ilgrvh?utm_source=github&utm_medium=GitHub%20README) — Run recurring Monday finance reviews locally with exports from your billing, accounting, CRM, and payroll stack (`QuickBooks`, `Stripe`, `Salesforce`, `PandaDoc`, `Gusto`, `Deel`), manage cost-reduction action owners, and calibrate weekly estimates against closed month-end actuals.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience that lets you walk through the core burn-pacing and MRR-bridge logic in a browser before adopting the model. The **Excel Workbook (`.xlsx`)** is the full offline operational tool spanning seven coordinated worksheets—from centralized parameters and four structured intake tables through dynamic calculation, variance governance, and post-close calibration.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring the weekly SaaS KPI layout and burn/MRR logic with illustrative numbers | Running recurring Monday FP&A reviews, multi-system reconciliation, and post-close calibration on real exports |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/ilgrvh?utm_source=github&utm_medium=GitHub%20README)) |
| **Privacy / Offline Use** | Runs in a web browser; use synthetic test figures only | Runs locally on your computer or internal OneDrive/SharePoint; financial and payroll data remain under your control |
| **Save & Multi-Week Archiving** | Session-based trial only; not designed for historical weekly tracking | Append weekly snapshots inside Excel Tables (up to ~50,000 rows per input table) and maintain an auditable weekly archive |
| **Burn Pacing & Budget Variance** | Representative demonstration of MTD burn vs. elapsed month | Full `04_Calculation_Engine` tracking weekly and MTD net burn against budget targets and elapsed-month progress |
| **MRR Waterfall, GRR & NRR** | Simplified interactive preview | Structured `Table_Inp_Waterfall` decomposing Starting, New, Expansion, Contraction, and Churn MRR alongside ARR run-rate, GRR, NRR, and Logo Churn |
| **Sales Funnel & Headcount Costing** | Limited summary view | Dedicated `Table_Inp_Sales` (Booked -> Held -> Closed-Won) and `Table_Inp_Headcount` (base salary + employer taxes/benefits by department) |
| **Variance Exceptions & Cost-Action Ledger** | — | Dedicated `06_Exceptions_CostActions` tab routing variances above threshold (`>5%` default) to named owners with estimated vs. realized savings |
| **Post-Close Actuals Calibration** | — | Dedicated `07_Estimate_vs_Actual` tab comparing earlier weekly flash estimates against formal monthly/quarterly GAAP or IFRS closes |
| **Custom Benchmarks & Formulas** | Fixed web interface | Centralized `02_Settings_Params` sheet and inspectable native Excel formulas (`LET`, `SUMIFS`, `FILTER`, `UNIQUE`, `SORT`) |

*Note: Current pricing, licensing, and delivery terms for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/ilgrvh?utm_source=github&utm_medium=GitHub%20README).*

---

## What It Helps You Track

Waiting 15 to 25 days after month-end for external bookkeepers to close the general ledger is too slow for weekly SaaS hiring, spend, and GTM decisions. This workbook connects weekly billing, accounting, CRM, and payroll exports into one controlled operational view:

| User Question / SaaS Finance Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **Are we burning cash faster than the month is progressing?** | Compares MTD accrual net burn against both the approved monthly burn target and elapsed calendar time % in `04_Calculation_Engine`. | Surfaces intra-month pacing overshoots early enough to pause discretionary spend or requisitions before month-end. |
| **Is top-line MRR growth hiding customer churn or downgrades?** | Decomposes recurring revenue inside `Table_Inp_Waterfall` into Starting, New, Expansion, Contraction, and Churn MRR. | Separates acquisition and upsell momentum from base erosion so leadership sees true Ending MRR and annualized ARR run-rate. |
| **How healthy is existing-customer retention vs. logo attrition?** | Calculates Gross Revenue Retention (`GRR %`), Net Revenue Retention (`NRR %`), and Monthly Customer Logo Churn (`%`) against configured targets. | Distinguishes product stickiness (`GRR`) from expansion-led growth (`NRR`) and flags cohort deterioration early. |
| **Are revenue misses driven by lead volume or sales execution?** | Links `Demos_Booked_Count`, `Demos_Held_Count`, `Closed_Won_Count`, and pipeline forecasts in `Table_Inp_Sales`. | Audits attendance rate, held-to-close conversion against your benchmark, and forecast variance across funnel stages. |
| **What is our true fully loaded headcount cost by department?** | Combines `Base_Salary_Paid` and `Taxes_Benefits_Paid` (domestic payroll + international EOR) by department (`R&D`, `S&M`, `G&A`) in `Table_Inp_Headcount`. | Tracks departmental compensation totals and shares of total payroll cost without manual spreadsheet rollups. |
| **Do cross-system discrepancies and cost-saving pledges get resolved?** | Flags cross-source variances exceeding your configured threshold (`5%` default) and logs cost-reduction actions in `06_Exceptions_CostActions`. | Enforces written variance explanations, named action owners, target deadlines, and separation between estimated and realized savings. |
| **How accurate are our weekly flash estimates against closed books?** | Compares prior weekly operating estimates against formal closed monthly/quarterly accounting actuals in `07_Estimate_vs_Actual`. | Measures estimation drift over time so finance teams can refine weekly accrual assumptions each cycle. |

---

## Quick Start Workflow

The Excel workbook establishes a repeatable **weekly Monday FP&A cadence** across seven structured sheets:

### Step 1: Configure Benchmarks, Burn Targets & Thresholds (`02_Settings_Params`)
Set your reporting cutoff date, elapsed-month progress, currency symbol, approved monthly net burn target (illustrative default: $\$150,000$/month), materiality variance threshold (illustrative default: $5\%$), and SaaS KPI targets (illustrative defaults: $105\%$ NRR, $2.0\%$ monthly logo churn ceiling, $20\%$ demo-to-close conversion). Replace all reference defaults with your board-approved Annual Operating Plan (AOP) targets.

### Step 2: Append Weekly Snapshots from Your SaaS Stack (`03_Weekly_Data_Input`)
Export point-in-time CSV/XLSX snapshots from your source systems—such as `QuickBooks` (expenses), `Stripe` (MRR movements), `Salesforce` / `PandaDoc` (demos and closed-won contracts), and `Gusto` / `Deel` (payroll and EOR)—and append records to the four structured Excel Tables (`Table_Inp_Finance`, `Table_Inp_Waterfall`, `Table_Inp_Sales`, `Table_Inp_Headcount`), preserving source system names, reporting cutoffs, and extraction timestamps.

### Step 3: Review Executive KPIs, Exceptions & Cost Actions (`01_Executive_Dashboard`, `05_KPI_Analysis`, `06_Exceptions_CostActions`)
Before leadership standups, inspect the executive summary and five analytical KPI views:
1. Check **MTD burn pacing** relative to elapsed calendar time.
2. Audit the **MRR waterfall**, `GRR`, `NRR`, logo churn, sales conversion, and departmental payroll share.
3. Investigate any cross-system discrepancy flagged above your variance threshold in `06_Exceptions_CostActions` before relying on affected figures, and update named owners and execution statuses on cost-reduction actions.

### Step 4: Calibrate Weekly Estimates Against Closed Actuals (`07_Estimate_vs_Actual`)
Repeat Steps 2–3 every week. Once your internal controller or external bookkeeping firm delivers formal closed monthly or quarterly financial statements, record the closed figures in `07_Estimate_vs_Actual` to measure estimate-vs.-actual variance and tighten future accrual assumptions.

> **Browser Demo vs. Full Excel Scope:** You can explore a simplified walkthrough of the dashboard KPIs, burn pacing alerts, and MRR waterfall in the [Interactive Browser Trial Experience](https://hyvoid.github.io/SaaS-Weekly-Finance-Control/). Structured multi-system intake tables, exception governance, cost-action ownership tracking, and post-close actuals calibration require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/ilgrvh?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind Weekly SaaS Finance Control (and 4 Costly Blind Spots)

> **Core Principle:** Financial monitoring is useful only when it changes what leadership can see, investigate, and act on *before* the next formal accounting close. Waiting 15 to 25 days for closed statements leaves weekly hiring, GTM, and spend decisions flying blind.

SaaS leadership teams routinely miss early warning signs because of four structural blind spots:

#### 1. The "Flat Budget Balance" Blind Spot (Intra-Month Burn Pacing)
- **What happens in practice:** On Day 14 of the month ($45\%$ of the month elapsed), an executive checks MTD net burn against an approved $\$150,000$ monthly limit. Spend sits at $\$90,000$—still $\$60,000$ under cap—so operations continue unchanged.
- **Why the common approach fails:** Comparing a mid-month cumulative dollar figure only against the full-month cap confuses *remaining budget* with *spending trajectory*. At $\$90,000$, the company has already consumed $60\%$ of its monthly allowance in $45\%$ of the calendar month ($+15$ percentage points ahead of pace).
- **The consequence:** Discretionary cloud, marketing, and vendor commitments roll forward unchecked, turning a manageable mid-month drift into a substantial budget overrun discovered three weeks after month-end.
- **How this workbook addresses it:** `04_Calculation_Engine` evaluates both absolute dollar variance and burn consumption percentage minus elapsed-month progress (`(MTD_Cumulative_Burn / Param_Burn_Target) - Param_Month_Progress_Pct`) to trigger mid-month intervention.

#### 2. The "Headline MRR Growth" Blind Spot (Expansion Masking Gross Churn)
- **What happens in practice:** Ending MRR rises from $\$100,000$ to $\$105,000$ ($+5\%$) because new sales ($\$12,000$) and upsells ($\$8,000$) outpace downgrades ($\$5,000$) and cancellations ($\$10,000$). Leadership reports healthy recurring revenue growth.
- **Why the common approach fails:** Headline net MRR blends new customer acquisition and expansion with losses from existing cohorts. In that illustrative period, existing-customer gross retention is only $\text{GRR} = (\$100,000 - \$5,000 - \$10,000) / \$100,000 = 85\%$, and net retention is $\text{NRR} = 93\%$.
- **The consequence:** Product-market fit erosion or onboarding failures stay concealed by new sales velocity until acquisition slows and net growth stalls abruptly.
- **How this workbook addresses it:** `Table_Inp_Waterfall` and `05_KPI_Analysis` separate New, Expansion, Contraction, and Churn MRR and report `GRR`, `NRR`, and Logo Churn side by side rather than collapsing them into one net ARR figure.

#### 3. The "Silent Cross-System Discrepancy" Blind Spot
- **What happens in practice:** A billing export (`Stripe`) reports $\$100,000$ while the accounting estimate (`QuickBooks`) shows $\$94,000$ for the same period. Because the spreadsheet calculates without `#REF!` or `#VALUE!` errors, the dashboard figure is shared in Monday's leadership meeting.
- **Why the common approach fails:** A clean formula output does not verify that source systems agree. A $\$6,000$ ($6.38\%$) gap exceeds a $5\%$ materiality threshold and may indicate timing cutoffs, refunds, unmapped accounts, or duplicate imports.
- **The consequence:** Leadership debates strategy using unverified numbers, eroding confidence in FP&A reporting.
- **How this workbook addresses it:** Cross-source checks in `04_Calculation_Engine` automatically flag variances above `Param_Variance_Threshold` into `06_Exceptions_CostActions`, requiring written investigation and review status before figures are treated as decision-ready.

#### 4. The "Paper Savings & Uncalibrated Flash Estimate" Blind Spot
- **What happens in practice:** During a burn-reduction push, teams list potential cloud or SaaS license cuts in meeting notes and count them mentally toward runway—while weekly flash estimates are never compared back against final CPA-closed statements.
- **Why the common approach fails:** Proposed cost cuts without named owners and execution states rarely convert cleanly into realized cash savings, and uncalibrated weekly accruals drift further from GAAP/IFRS actuals each quarter.
- **The consequence:** Expected cash savings fail to materialize, and weekly operating dashboards gradually diverge from board-level financial statements.
- **How this workbook addresses it:** `06_Exceptions_CostActions` requires an owner, estimated monthly impact, and lifecycle status (`Proposed` vs. `Realized`) so unverified pipeline savings are never booked as confirmed cash benefits, while `07_Estimate_vs_Actual` systematically calibrates weekly estimates against closed actuals.

### Why Understanding Weekly SaaS FP&A Is Easy — But Applying It Yourself Breaks Down

The individual formulas for burn rate, MRR waterfall, and NRR are well known. Building a weekly multi-system workbook from scratch breaks down because six operational variables must stay synchronized across recurring exports:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Additive vs. Cumulative Weekly Exports** | Pasting cumulative month-to-date accounting exports into a weekly table silently double-counts prior weeks in `SUMIFS` totals. | Enforces explicit `Report_Week_Ending`, `Source_System_Name`, and `Batch_Timestamp` lineage inside `Table_Inp_Finance`, paired with period-bounded `LET` + `SUMIFS` accrual logic. |
| **MRR Sign Conventions & Reconciliation** | Mixing negative and positive entries for contraction/churn causes Ending MRR bridges to misstate retention or fail to reconcile. | Standardizes contraction and churn as non-negative loss magnitudes in `Table_Inp_Waterfall` with explicit arithmetic reconciliation checks against Ending MRR. |
| **Zero-Denominator Ratio Distortion** | Wrapping ratios in `IFERROR(..., 0)` turns missing opening MRR, zero booked demos, or missing cross-check values into plausible-looking `0%` KPIs or false `PASS` flags. | Uses explicit denominator guards (`IF(...=0, NA(), ...)`) and separates unavailable/missing data states from genuine zero results. |
| **Unit Mismatches in Funnel & Forecast Ratios** | Comparing dollar pipeline forecasts against customer win counts—or mixing different attribution windows—produces meaningless conversion variances. | Documents strict measurement-basis controls across `Table_Inp_Sales` so booked, held, closed-won, and forecast fields remain comparable. |
| **Appending Weekly Data Without Breaking Formulas** | Manually dragging formulas down every Monday introduces missed rows, broken chart ranges, and stale department lists when teams reorganize. | Uses structured Excel Tables and dynamic array formulas (`FILTER`, `UNIQUE`, `SORT`) so newly appended rows and departments flow automatically into `05_KPI_Analysis` and `01_Executive_Dashboard`. |
| **Uncontrolled Thresholds & Hard-Coded Targets** | Embedding `5%` or `$150,000` inside scattered cell formulas means updating an AOP target requires hunting through dozens of tabs. | Centralizes all cutoff dates, targets, thresholds, and dimension dictionaries in `02_Settings_Params` using named parameters. |

### Monthly Accounting Close & DIY Spreadsheets vs. This Workbook

Early-stage SaaS teams usually rely on outsourced month-end closes paired with ad-hoc spreadsheets, or evaluate heavyweight FP&A suites. Each approach has distinct trade-offs:

| Real-World Challenge | Waiting on Month-End Close / Ad-Hoc DIY Sheets | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Operating Visibility Speed** | Formal statements arrive 15–25 days after month-end; ad-hoc cash trackers ignore accrued liabilities and revenue retention. | Delivers weekly accrual-based operating visibility every Monday while preserving formal calibration once closed books arrive (`07_Estimate_vs_Actual`). |
| **Multi-System Data Consolidation** | `Stripe`, `QuickBooks`, `Salesforce`, `PandaDoc`, `Gusto`, and `Deel` exports live in separate tabs or slide decks that rarely tie out. | Standardizes periodic CSV/XLSX exports into four structured input tables with source metadata and cross-system variance checks. |
| **Retention & Funnel Diagnostics** | Net MRR growth is reported without separating GRR/NRR, and CRM demo drops sit disconnected from financial forecasts. | Reports the four-part MRR waterfall, GRR, NRR, logo churn, and demo-to-close conversion side by side in `05_KPI_Analysis`. |
| **Exception & OpEx Follow-Through** | Discrepancies go undocumented, and cost-cutting ideas stay in meeting notes without clear owners or realized-vs.-estimated tracking. | Manages flagged variances and cost-reduction actions in `06_Exceptions_CostActions`—while keeping investigation and executive judgment firmly under team ownership. |
| **Governance & Reusability** | Formulas sit mixed into presentation sheets, making handoffs between founders, analysts, and Fractional CFOs fragile. | Separates inputs (`03_Weekly_Data_Input`), protected logic (`04_Calculation_Engine`), analysis (`05_KPI_Analysis`), and presentation (`01_Executive_Dashboard`). |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **Venture-Backed SaaS CEOs, Founders & COOs (Seed to Series B):** Run structured Monday leadership reviews covering cash burn pacing, NRR/GRR health, sales funnel conversion, and cost-action progress before month-end close.
- **Fractional CFOs, Heads of Finance & SaaS FP&A Analysts:** Standardize weekly operating flashes, BvA variance audits, and post-close accuracy tracking across internal teams or client portfolios in Excel.
- **VP of Sales, RevOps & Customer Success Leaders:** Connect booked/held demo funnels with MRR expansion, contraction, and logo churn to separate acquisition issues from retention issues.
- **Department Budget Owners (`R&D`, `S&M`, `G&A`):** Track fully loaded domestic and international EOR headcount costs and manage assigned OpEx reduction initiatives from proposal to realization.
- **SaaS Operating Partners & Board Advisors:** Deploy a consistent weekly financial control framework across early-stage portfolio companies to strengthen cash discipline.

### Supported Scenarios
- **Modern Multi-Tool B2B SaaS Stack Reconciliation:** Joining periodic CSV/XLSX exports from `QuickBooks`, `Stripe`, `Salesforce`, `PandaDoc`, `Gusto`, and `Deel` into one weekly P&L, retention, funnel, and payroll view.
- **Mid-Month Cash Preservation & Runway Control:** Tracking MTD burn trajectory against elapsed calendar time and governing named OpEx cost-reduction initiatives during runway-extension pushes.
- **Bridging Weekly Flash Estimates to Outsourced Accounting Closes:** Running weekly accrual estimates internally while benchmarking forecast drift against monthly or quarterly CPA-closed financials.

### Scope Boundaries & Limitations
This workbook is a **weekly operational FP&A decision-support and variance control model**—not a statutory general ledger (GL), automated API/ETL integration pipeline, GAAP/IFRS revenue recognition engine (ASC 606 / IFRS 15), or enterprise ERP replacement. Out of the box:
- **Manual Snapshot Intake:** Source integration relies on periodic CSV/XLSX exports; direct live API sync is not included, and users must verify field mappings, cutoffs, and additive vs. cumulative period conventions.
- **Currency Formatting vs. FX Conversion:** Changing the global currency display symbol (`Param_Currency_Symbol`) updates formatting only—it does not convert amounts across currencies. Multi-currency companies must normalize amounts to a single reporting currency prior to import.
- **Excel Version & Scale:** Uses modern Excel dynamic array functions (`LET`, `FILTER`, `UNIQUE`, `SORT`, and where implemented, `HSTACK`/`VSTACK`); **Microsoft 365** or **Excel 2024** (or Excel for the Web) is recommended for full compatibility. Input tables are designed for up to approximately **50,000 rows per table** before archiving historical periods.

---

## Technical Details

<details>
<summary><strong>For technical reviewers, Excel practitioners, and FP&A analysts (Architecture, Worked Example, Formula Reference, Validation Rules, Operating Procedure & Troubleshooting)</strong></summary>

### Workbook Architecture

The workbook follows a controlled, layered data flow:

**Configuration -> Standardized inputs -> Calculation and reconciliation -> KPI analysis -> Executive dashboard and corrective actions -> Closed-actual calibration.**

| Worksheet | Responsibility | Primary Outputs |
| :--- | :--- | :--- |
| `01_Executive_Dashboard` | Executive presentation view (not an input surface) | Burn pacing status, ARR, MRR, retention, data readiness, material exceptions, and cost actions |
| `02_Settings_Params` | Central configuration | Reporting date, currency symbol, burn target, variance threshold, KPI benchmarks, and dimension dictionaries |
| `03_Weekly_Data_Input` | Source-data intake | Four standardized Excel Tables for financials, MRR movements, sales activity, and headcount |
| `04_Calculation_Engine` | Calculation & reconciliation (intended to be protected/hidden in routine use) | Weekly & MTD burn, MRR, ARR run-rate, GRR/NRR, funnel ratios, departmental compensation, and exception flags |
| `05_KPI_Analysis` | Operational deep dive | Five analytical views covering financials, recurring revenue, retention, sales funnel, and personnel costs |
| `06_Exceptions_CostActions` | Exception & OpEx governance | Material variance explanations, review status, cost-reduction owners, estimated vs. realized savings, action status |
| `07_Estimate_vs_Actual` | Post-close calibration | Weekly/monthly operating estimates vs. closed accounting revenue, expense, net burn, and estimation accuracy |

#### Principal Structured Excel Tables

- **`Table_Inp_Finance`:** `Report_Week_Ending`, `Source_System_Name`, `Batch_Timestamp`, `GL_Category`, `Accrual_Rev_Est`, `Accrual_Exp_Est`
- **`Table_Inp_Waterfall`:** `Customer_ID`, `Contract_Start_Date`, `Starting_MRR`, `New_MRR_Amount`, `Expansion_MRR_Amount`, `Contraction_MRR_Amount`, `Churn_MRR_Amount`, plus reporting-period and source metadata
- **`Table_Inp_Sales`:** `Demos_Booked_Count`, `Demos_Held_Count`, `Closed_Won_Count`, `Forecast_Pipeline_Val`, plus reporting-period and source metadata
- **`Table_Inp_Headcount`:** `Employee_ID`, `Department_Name`, `Hire_Date`, `Termination_Date`, `Base_Salary_Paid`, `Taxes_Benefits_Paid`, plus reporting-period and source metadata
- **Governance & Calibration Tables:** `Table_Exceptions_Log`, `Table_Cost_Actions`, `Table_Reconcile`

#### Data Flow & Control Boundaries

| Stage | Input or Dependency | Required Control |
| :--- | :--- | :--- |
| Configuration | Reporting date, currency, targets, thresholds | Centralized named parameters and validated dimension values |
| Data Intake | Periodic exports from source systems | Source identity, extraction timestamp, consistent reporting cutoff |
| Calculation | Standardized tables and named parameters | Period alignment, arithmetic checks, guarded denominators, cross-source reconciliation |
| Analysis | Calculated operating metrics | Actual-vs.-target comparisons and explicit exception flags |
| Action Management | Exceptions and management decisions | Written explanations, named owners, estimated savings, execution status |
| Calibration | Official closed financial results | Period-aligned comparison with earlier estimates and documented adjustments |

---

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/SaaS-Weekly-Finance-Control/`) is a browser-based interactive demonstration of the core weekly KPI layout, burn pacing calculation, and MRR waterfall mechanics. It does not replicate the seven-worksheet Excel structure, structured multi-table CSV/XLSX ingestion, `06_Exceptions_CostActions` governance logs, `07_Estimate_vs_Actual` post-close calibration, or offline local archiving.

---

### Illustrative Worked Example

*The following scenario is an illustrative example (not actual company results) showing how weekly metrics combine in a Monday management review:*

Assume a B2B SaaS company serving insurance agencies operates under an approved monthly net burn target of $\$150,000$. At the reporting cutoff:

| Indicator | Illustrative Result | Initial Interpretation |
| :--- | ---: | :--- |
| Month-to-date net burn | $\$90,000$ | $60\%$ of monthly burn target consumed |
| Elapsed-month progress | $45\%$ | Burn is running $+15$ percentage points ahead of elapsed time |
| Starting MRR | $\$100,000$ | Reference recurring-revenue base |
| New MRR | $\$12,000$ | New customer contribution |
| Expansion MRR | $\$8,000$ | Existing-customer expansion |
| Contraction MRR | $\$5,000$ | Downgrade-related loss |
| Churn MRR | $\$10,000$ | Lost recurring revenue |
| Ending MRR | $\$105,000$ | Net increase of $\$5,000$ ($+5\%$) |
| GRR | $85\%$ | Material contraction and churn eroding core base |
| NRR | $93\%$ | Existing-customer revenue declined net of expansion |
| Demo bookings | $100$ | Funnel entry volume |
| Demos held | $70$ | $70\%$ held rate |
| Closed-won customers | $14$ | $20\%$ held-to-close rate |

These indicators direct management to investigate three priorities simultaneously: (1) why burn pacing is running ahead of calendar progress, (2) why gross retention ($85\%$) is leaking despite positive net MRR growth, and (3) whether demo attendance ($70\%$) can support future growth targets—after first confirming that source snapshots have cleared cross-system exception checks.

---

### Formula Reference

The expressions below document the principal calculation patterns in the reference workbook architecture.

#### 1. Financial Calculations: Weekly Burn, MTD Burn & Pacing Trajectory

Current reporting-period net burn:

```excel
=LET(
    current_rev,
        SUMIFS(
            Table_Inp_Finance[Accrual_Rev_Est],
            Table_Inp_Finance[Report_Week_Ending],
            Param_Report_Date
        ),
    current_exp,
        SUMIFS(
            Table_Inp_Finance[Accrual_Exp_Est],
            Table_Inp_Finance[Report_Week_Ending],
            Param_Report_Date
        ),
    current_exp-current_rev
)
```

Month-to-date net burn (assumes additive weekly records; cumulative exports must be deduplicated prior to import):

```excel
=LET(
    month_start,
        EOMONTH(Param_Report_Date,-1)+1,
    mtd_rev,
        SUMIFS(
            Table_Inp_Finance[Accrual_Rev_Est],
            Table_Inp_Finance[Report_Week_Ending],">="&month_start,
            Table_Inp_Finance[Report_Week_Ending],"<="&Param_Report_Date
        ),
    mtd_exp,
        SUMIFS(
            Table_Inp_Finance[Accrual_Exp_Est],
            Table_Inp_Finance[Report_Week_Ending],">="&month_start,
            Table_Inp_Finance[Report_Week_Ending],"<="&Param_Report_Date
        ),
    mtd_exp-mtd_rev
)
```

Burn budget variance and elapsed-time pacing variance:

```excel
=MTD_Cumulative_Burn / Param_Burn_Target
=MTD_Cumulative_Burn - Param_Burn_Target
=(MTD_Cumulative_Burn / Param_Burn_Target) - Param_Month_Progress_Pct
```

#### 2. Recurring Revenue: Ending MRR, ARR Run-Rate, GRR, NRR & Logo Churn

```excel
=LET(
    start_mrr,
        SUMIFS(Table_Inp_Waterfall[Starting_MRR], Table_Inp_Waterfall[Report_Week_Ending], Param_Report_Date),
    new_mrr,
        SUMIFS(Table_Inp_Waterfall[New_MRR_Amount], Table_Inp_Waterfall[Report_Week_Ending], Param_Report_Date),
    exp_mrr,
        SUMIFS(Table_Inp_Waterfall[Expansion_MRR_Amount], Table_Inp_Waterfall[Report_Week_Ending], Param_Report_Date),
    con_mrr,
        SUMIFS(Table_Inp_Waterfall[Contraction_MRR_Amount], Table_Inp_Waterfall[Report_Week_Ending], Param_Report_Date),
    churn_mrr,
        SUMIFS(Table_Inp_Waterfall[Churn_MRR_Amount], Table_Inp_Waterfall[Report_Week_Ending], Param_Report_Date),
    start_mrr+new_mrr+exp_mrr-con_mrr-churn_mrr
)
```

```excel
=Ending_MRR*12
```
*(ARR represents an annualized MRR run-rate, not GAAP recognized annual revenue or a multi-year forecast.)*

```excel
=IF(Starting_MRR=0, NA(), (Starting_MRR+Expansion_MRR_Amount-Contraction_MRR_Amount-Churn_MRR_Amount)/Starting_MRR)
=IF(Starting_MRR=0, NA(), (Starting_MRR-Contraction_MRR_Amount-Churn_MRR_Amount)/Starting_MRR)
=IF(Opening_Customer_Count=0, NA(), Churned_Customer_Count/Opening_Customer_Count)
```

#### 3. Sales Funnel & Forecast Variance

```excel
=IF(Demos_Booked_Count=0, NA(), Demos_Held_Count/Demos_Booked_Count)
=IF(Demos_Held_Count=0, NA(), Closed_Won_Count/Demos_Held_Count)
=IF(Forecast_Pipeline_Val=0, NA(), (Closed_Won_Count-Forecast_Pipeline_Val)/Forecast_Pipeline_Val)
```
*(The final variance expression requires both forecast and actual fields to share identical units—count vs. count or currency vs. currency.)*

#### 4. Departmental Payroll Costs

```excel
=SUMIFS(
    Table_Inp_Headcount[Base_Salary_Paid],
    Table_Inp_Headcount[Department_Name], [@Department_Name],
    Table_Inp_Headcount[Report_Week_Ending], Param_Report_Date
)
+
SUMIFS(
    Table_Inp_Headcount[Taxes_Benefits_Paid],
    Table_Inp_Headcount[Department_Name], [@Department_Name],
    Table_Inp_Headcount[Report_Week_Ending], Param_Report_Date
)
```

Dynamic department list and compensation share:

```excel
=SORT(UNIQUE(FILTER(Table_Inp_Headcount[Department_Name], Table_Inp_Headcount[Department_Name]<>"")))
=IF(Total_Compensation=0, NA(), Department_Total_Comp/Total_Compensation)
```

#### 5. Cross-Source Variance Exceptions & Cost-Action Pipeline

```excel
=IF([@Crosscheck_Amount]=0, NA(), ABS([@Primary_Amount]-[@Crosscheck_Amount])/ABS([@Crosscheck_Amount]))
=IF(ISNA([@Variance_Pct]), "CHECK_REF", IF([@Variance_Pct]>Param_Variance_Threshold, "FLAGGED", "PASS"))
```

Dynamic exception list and unrealized savings pipeline:

```excel
=FILTER(Table_Exceptions_Log, Table_Exceptions_Log[Variance_Pct]>Param_Variance_Threshold, "No material exceptions")
=SUMIFS(Table_Cost_Actions[Monthly_Savings_Est], Table_Cost_Actions[Action_Status], "<>Realized")
```
*(Pipeline savings reflect unrealized estimates and must remain distinct from confirmed realized cash savings.)*

---

### Validation Rules

| Field or Control | Validation Rule | Expected Behavior |
| :--- | :--- | :--- |
| Reporting cutoff date | Valid date matching the intended weekly cutoff | Flag missing or mismatched periods |
| Source system & timestamp | Recognized source-system name and preserved extraction timestamp | Reject/flag unmapped systems or missing lineage metadata |
| Currency & amounts | Consistent reporting currency and numeric format within comparisons | Flag incompatible currencies or non-numeric entries |
| Finance records | Additive period activity separated from cumulative snapshots | Prevent double-counted MTD aggregation |
| MRR movements | Contraction and churn entered as non-negative loss magnitudes | Flag negative/inconsistent sign entries and Ending MRR reconciliation gaps |
| Retention & funnel ratios | Valid, positive denominators; compatible units for forecast vs. actual | Display unavailable (`NA()`) rather than misleading verified zeros |
| Employee & payroll records | Valid Employee IDs, mapped departments, valid hire/termination dates, aligned payroll periods | Flag duplicate IDs, invalid dates, or misaligned cost periods |
| Cross-source variance | Like-for-like period, population, and accounting basis; driven by `Param_Variance_Threshold` | Route differences exceeding threshold to `06_Exceptions_CostActions` |
| Cost-action governance | Named owner, execution status, and separation of estimated vs. realized savings | Flag unowned actions; prevent unverified estimates from reporting as realized cash |
| Closed-actual calibration | Period-aligned comparison against formal accounting closes | Record absolute and percentage estimation variance in `07_Estimate_vs_Actual` |
| Dynamic arrays | Keep spill ranges unobstructed and preserve structured Table names/headers | Resolve `#SPILL!` before relying on affected outputs |

---

### Weekly Operating Procedure & Data Maintenance

#### Reference Monday Cadence (Illustrative Target Schedule)

| Target Window | Activity | Responsible Role | Completion Evidence |
| :--- | :--- | :--- | :--- |
| Monday, 10:00 AM | Update reporting cutoff date and elapsed-month progress in `02_Settings_Params` | Finance Analyst | Approved reporting period and parameters |
| Monday, 11:30 AM | Append finance, MRR, sales, and payroll exports in `03_Weekly_Data_Input` | Finance Analyst / Data Operator | Source rows appended with dates and lineage metadata |
| Monday, 2:00 PM | Verify module readiness and investigate flagged variances (`>5%`) | Finance Analyst | Missing data resolved; variance explanations logged |
| Monday, 4:30 PM | Review `05_KPI_Analysis` and update cost-reduction owners/statuses in `06_Exceptions_CostActions` | Finance Analyst & Department Owners | Owners, savings estimates, deadlines, and statuses current |
| Monday, 6:00 PM | Review and share `01_Executive_Dashboard` | CEO / Finance Lead | Final weekly review distributed |

#### Maintenance Rules
- Enter source records exclusively inside the four Excel Tables on `03_Weekly_Data_Input`; append rows directly below each table so structured references expand automatically.
- Register new source systems or department names in `02_Settings_Params` before importing rows referencing them.
- Do not edit protected calculation cells, table headers, named ranges, or dynamic-array spill regions manually.

---

### Compatibility, Operating Limits & Troubleshooting

| Area | Requirement / Guideline | Operational Consideration |
| :--- | :--- | :--- |
| **Excel Version** | **Microsoft 365** or **Excel 2024** (or Excel for the Web) recommended | Uses `LET`, `FILTER`, `UNIQUE`, `SORT` (and `HSTACK`/`VSTACK` where implemented); perpetual Excel versions without full dynamic-array/array-shaping support may fail to evaluate dependent cells. |
| **Data Volume** | Recommended limit of ~50,000 rows per input table | Archive closed historical periods into separate files if volume causes noticeable recalculation lag. |
| **Collaboration** | OneDrive for Business or SharePoint | Preserve Excel Table names, column headers, named ranges, and spill areas during co-authoring. |

#### Quick Troubleshooting Reference
- **`#SPILL!` errors:** Clear unintended text, values, or merged cells obstructing a dynamic array's spill range, then recalculate.
- **New imports do not update the dashboard:** Confirm `Param_Report_Date` in `02_Settings_Params` matches the imported `Report_Week_Ending` dates, verify rows sit inside the structured Excel Table boundaries, and check that Excel calculation mode is set to Automatic.
- **Threshold changes have no effect:** Verify percentage scale (enter $8\%$ as `8%` or `0.08`, not `8`) and confirm exception formulas reference `Param_Variance_Threshold`.
- **Currency symbol mismatch:** Update `Param_Currency_Symbol` in `02_Settings_Params` (note: symbol formatting does not execute FX conversion).
- **`#N/A`, `#VALUE!`, or unexpected zeros:** Verify numeric columns contain numbers rather than text, confirm IDs/dates match across tables, and inspect zero-denominator guards.

---

### Evolution & Scaling Path

This spreadsheet design is built to establish disciplined KPI definitions and weekly governance first. As transaction and customer volumes grow beyond spreadsheet scale (e.g., past ~50,000 rows per table), teams can migrate heavy aggregation into SQL or Python pipelines while preserving the exact KPI definitions, exception thresholds, and executive dashboard structure established here.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Report a bug issue form](https://github.com/HyVoid/SaaS-Weekly-Finance-Control/issues/new?template=bug-report.yml) under this repository's **Issues** tab (include the workbook version, your Excel version, the affected worksheet or workflow step, expected vs. actual result, and reproducible steps).
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, customer-level subscription exports, payroll records, bank statements, board materials, CRM contact lists, confidential forecasts, credentials, or screenshots containing sensitive company data in public GitHub issues or discussions. Use fictitious customer/employee IDs and synthetic financial values. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—check the current implementation before testing and use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [B2B SaaS Weekly Financial Control Excel Workbook](https://theseusworkshop.com/l/ilgrvh?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If you are building out a broader startup finance, liquidity, and pricing toolkit alongside weekly SaaS variance control, these adjacent tools cover related workflows:

- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Forecasts multi-year cash burn, runway, unit economics, and fundraising dilution from bottom-up cohort and headcount assumptions.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Models rolling short- and medium-term liquidity under changing operating and financial assumptions to surface upcoming cash crunches.
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Links income statement, balance sheet, and cash flow forecasts with working capital and debt schedules for board and investor modeling.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Governs pricing adjustments through configurable analytical guardrails to prevent unnecessary revenue volatility.
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Allocates shared corporate and vendor invoices across multiple legal entities or business units using configurable, auditable methodologies.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for the complete license text. You are free to use, modify, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your weekly financial reviews clearer, smoother, and more rewarding.
