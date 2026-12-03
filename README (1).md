# Advocacy Service Performance – Power BI Dashboard

A two-page Power BI report analysing case data for a fictional advocacy charity: how busy the service is, how quickly people are allocated an advocate, how many cases are resolved, and how reliable the underlying data is.

> **Note:** all data is synthetic (made up) and shaped like a CRM / case-management export. It contains no real people or organisations.

![Overview page](overview.png)
![Data quality page](data-quality.png)

## The scenario

An advocacy charity exports its case records from its CRM and asks: *"How is our service performing, and can we trust the data?"* The report answers both questions.

## Data

| File | Rows | Contents |
|---|---|---|
| `cases.csv` | 2,525 | One row per case – client, advocate, service type, referral source, referral / allocation / closed dates, outcome |
| `clients.csv` | 1,500 | Age band, gender, region |
| `advocates.csv` | 40 | Region, contract type |

## What I did

### 1. Cleaning and validation (Power Query)
- Removed **25 duplicate case records**
- Flagged **65 cases with no advocate assigned**
- Flagged **51 cases with an allocation date before the referral date**, and excluded them from wait-time figures
- Standardised **208 inconsistent region spellings** (e.g. `" london"` → `London`)
- Relabelled **373 blank genders** as "Not recorded"
- Calculated days from referral to allocation for every case

### 2. Data model
- Star schema: `cases` as the fact table, with `clients`, `advocates` and a DAX-generated `Calendar` table as dimensions
- One-to-many relationships on `client_id`, `advocate_id` and `referral_date`

### 3. DAX measures

| Measure | Purpose |
|---|---|
| `Total Cases` | `COUNTROWS` of cases |
| `Open Cases` | Cases with no closed date (`CALCULATE`, `ISBLANK`) |
| `Avg Days to Allocation` | Average wait, excluding invalid dates |
| `% Resolved` | Share of closed cases fully resolved (`DIVIDE`) |
| `Cases MoM %` | Month-on-month change in new cases (`VAR`, `DATEADD`) |
| `Clean Records %` | Share of cases with no data-quality flags |
| `Cases No Advocate`, `Date Errors` | Data-quality counts |

### 4. Report
- **Overview:** KPI cards, monthly trend with average line, cases by service type, average wait by region, and slicers for service type, year and region
- **Data quality:** issue counts, records affected by each issue, key findings, and a table of the invalid-date cases

## Key findings
- **2,500 cases** after cleaning; **271** still open
- People waited an average of **5.4 days** for an advocate; **Midlands** was slowest (~5.8 days) and **South East** quickest (~5.1)
- **19.8%** of closed cases were fully resolved
- **95.4%** of case records had no data-quality issues
- **All 51 date errors were exactly 3 days out**, which points to a systematic recording or import issue rather than one-off typing mistakes, so the fix belongs with the CRM process, not individual records
- November 2026 is a partial month, so its lower volume isn't a real decline

## Tools
Power BI Desktop · Power Query · DAX · data modelling

## Files
- `PowerBI_P.pbix` – the Power BI file
- `PowerBI_P.pdf` – PDF export of both pages
- `overview.png`, `data-quality.png` – screenshots
- `cases.csv`, `clients.csv`, `advocates.csv` – synthetic source data
