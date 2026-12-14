# Project Progress Control & Earned Value Analytics — PT Modern Jaya Konstruksi

**Power BI project control for an industrial ground tank package and STP/WWTP addendum:
S-curve deviation, earned weight, critical items, and acceleration decisions, end to end.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Weekly%20Progress%20Reports-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![Approach](https://img.shields.io/badge/Approach-Data--Driven-00ADEE)

> A weekly progress report already contains everything project control needs: item weights,
> planned weekly distribution, and earned progress. This project turns two such reports into
> an earned-value control system with business and execution solutions.

## Headline insight

| Metric | Value |
|---|---|
| Work items | 86 |
| Completed / in progress / not started | 3 / 27 / 56 |
| Earned weight | 17.8% |
| Planned at week 7 | 18.2% |
| Schedule deviation | -0.4 points, SPI 0.98 |
| Weekly velocity | 0.98 weight points |
| Addendum items completed | 90.6% |

## Charts

![S-curve](01_scurve.png)

![Critical items](02_critical_items.png)

![Work groups](03_work_groups.png)

![Status](04_status.png)

## Dashboard pages

| Page | Contents |
|---|---|
| Package Summary | KPI cards, earned weight by work group |
| S-Curve & Deviation | Planned curve against earned progress |
| Critical Items | Items ranked by weight with status |
| Addendum | Addendum item status table |

## DAX measures

Total Items, Earned Weight %, Weekly Velocity, Completed Items, Not Started Items, Planned Cum %.

## Decisions supported

- Accelerate foundation works before the steep part of the S-curve.
- Lock reinforcement supply and formwork rotation for the heaviest items.
- Forecast finish and progress-payment cash flow from weekly velocity.
- Keep addendum reporting separate as the company template.

## Repository structure

README, report PDF, workbook, CSV datasets, chart images, and the Power BI project
in `powerbi-dashboard.zip` on GitHub, or the `powerbi` folder locally.

## How to run

Unzip the dashboard, enable PBIP and PBIR preview features in Power BI Desktop,
and open the `.pbip` file. Data is embedded in the semantic model.

## Data honesty note

Source documents are weekly progress reports for an industrial ground tank package
and an STP/WWTP addendum. Company and client names, unit prices, and contract values
are anonymized for publication. Quantities, weights, and progress percentages are
as reported. Palette sampled from the PT MJK logo: blue #11648A, magenta #EB008B, sky #00ADEE.
