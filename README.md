# AQR Q2 2026 Inspection Overview: Power BI Dashboard

A two-page Power BI report for an audit-quality regulator. It tracks one inspection cycle: findings raised against audited companies, the sanctions recommended, and the matters referred on for review.

> **All data is fictional.** The companies, audit firms, review units, dates and amounts were generated for this portfolio project. Any resemblance to real organisations is coincidental.

## Screenshots

**Page 1 · Overview**: KPIs, findings by category, recommended penalty by company, findings by audit firm, and a company table.

![Page 1 Overview](images/page1_overview.png)

**Page 2 · Entities**: cumulative penalty across the cycle, referrals by review unit, and meeting duration against findings.

![Page 2 Entities](images/page2_entities.png)

## What's inside

| Path | Contents |
|---|---|
| `AQR_Inspection_Dashboard.pbip` | Open this in Power BI Desktop |
| `AQR_Inspection_Dashboard.SemanticModel/` | The model as TMDL: tables, relationships and measures |
| `AQR_Inspection_Dashboard.Report/` | The report as PBIR: pages, visuals and a custom red theme |
| `data/AQR_Q2_2026_Dataset.xlsx` | Fictional source data: Entities, Findings, Penalties, Referrals and Calendar |
| `images/` | Screenshots used above |

## Model

- **Star schema.** Five tables loaded from the Excel workbook. `tbl_Calendar` is linked to inspection dates.
- **`Dax_house` measure table.** 25 measures in display folders:
  - **KPIs:** Entities Inspected, Findings Raised, Infraction %, Type 1 / Type 2 Sanctions.
  - **Penalties:** Recommended Penalty, Type 1 / Type 2 / MTC Amount, Avg Penalty per Entity, Cumulative Penalty.
  - **Entity detail:** Meeting Hours, Inspection Date Label, Type 2 Status.
  - **Labels:** dynamic card subtitles and header text.
- **Currency formatting** in USD millions, e.g. `"$"#,0,,.0#"m"`.

## Report features

- Synced slicers across both pages: company, audit firm, month, Type 2 status, and finding category.
- Custom theme, header band, KPI cards with accent bars, and page navigator buttons.
- Stacked bars split by Type 1, Type 2 and management time charge.
- A running-total lollipop chart.
- A scatter of meeting duration against findings.

## How to open it

1. Clone or download this repository.
2. Open `AQR_Inspection_Dashboard.pbip` in Power BI Desktop. Developer mode / PBIP support must be on.
3. Go to **Transform data → Edit parameters**. Set **DataFile** to the full path of `data/AQR_Q2_2026_Dataset.xlsx` on your machine.
4. Click **Refresh**.

Built with Power BI Desktop. Measures and report files were authored with pbi-cli.
