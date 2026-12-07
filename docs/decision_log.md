# ORD Delay Drivers: Project Log

## Step 1: Topic

**Question:** What drives United's arrival delays at O'Hare, and when?

**Scenario:** An analyst on an airline operations performance team looking at reliability at its Chicago hub.

**Sub-questions:**
- What share of United's ORD delay minutes comes from each cause (carrier, weather, NAS, security, late aircraft)?
- How does that change by month?
- How does United compare to American at ORD?
- Is United's reliability getting better or worse in 2026?

**Benchmark:** American Airlines at ORD. Same airport, weather, and air traffic system, so differences point to the airlines.

## Step 2: Data

BTS Airline On-Time Statistics and Delay Causes, downloaded December 3, 2026 from transtats.bts.gov. Monthly, all carriers at ORD, January 2023 to September 2026 (latest available). 650 rows, 17 carriers, no missing values.

The data is by airline, airport, and month, not by route. Route-level delays would need the flight-level dataset, so this project stays at the airport level.

United and American use their "Network" rows, which include regional partners (United Express, American Eagle). Regional carriers also appear as separate rows, so they were left out to avoid double counting.

Window: full years 2023 to 2025 for the main results, since delays are seasonal and 2026 is missing October to December. 2026 is compared against the same months of 2025.

## Step 3: BigQuery

Dataset `ord_delays` in project airfare-511403. Uploaded the CSV as `raw_delay_cause`.

- `01_checks`: 650 rows, 45 months, no duplicate carrier-months. Cause minutes add up to total delay minutes (largest gap 240 minutes, BTS rounding). Cause counts add up to delayed flights (largest gap 1).
- `02_stg_delay_cause`: United and American network rows only. 90 rows (45 per airline).
- `03_mart_delay_by_cause`: one row per airline, month, and cause (UNPIVOT). 450 rows. Total cause minutes match staging exactly (10,356,258).
- `04_findings`: on-time %, delay minutes per flight, cause shares, seasonal pattern, and 2025 vs 2026.

On-time % uses the BTS definition: cancelled and diverted flights count as not on time.

## Step 4: Findings

**2023 to 2025:**
- United on-time 79.1% vs American 75.5%. United averages 14.5 delay minutes per flight vs 21.2.
- NAS makes up 29.0% of United's delay minutes vs 16.8% for American. Late aircraft is the largest cause for both (37.2% and 45.9%).
- July is United's worst month (25.4 delay minutes per flight). September and October are the best (10.1 and 8.5).
- November is a NAS outlier for United: 6.7 NAS minutes per flight vs 2.9 in October, while other causes stay flat.

**Jan to Sep 2026 vs 2025:**
- United on-time fell from 77.8% to 71.7%. Delay minutes per flight rose from 15.9 to 23.0.
- NAS minutes per flight rose from about 5.5 to 11.4, about 83% of the increase.
- American fell less, from 72.1% to 69.5%.
- United also flew about 11% more ORD arrivals in 2026. NAS covers congestion and volume, so the link is real but the data can't show the cause.

## Step 5: Excel

Workbook `ORD_Delay_Drivers.xlsx`, built from the original BTS file (a separate path from the SQL).
- Summary: SUMIFS formulas for on-time %, delay per flight, cause shares, and 2025 vs 2026.
- Seasonal: United delay minutes per flight by month and cause, with a stacked column chart.
- Pivot: NAS minutes by month and airline, 2023 to 2025. Built by hand as a cross-check. July United 162,021 and November 144,457 match the data.
- Reconciliation: 13 checks against BigQuery, all differences under 0.01.

## Step 6: Tableau and PowerPoint

Tableau: stacked bars of delay minutes per flight by month and cause, United and American, 2023 to 2025. Pivoted the 5 cause columns in Tableau (90 to 450 rows). United July totals 25.4 and November NAS 6.7, matching Excel.

PowerPoint: one-slide summary with the headline, chart, three key numbers, and a recommendation: focus reliability work on NAS-linked delays, and use flight-level data to find which hours and days they cluster in, starting with July and November.

## Step 7: Snowflake

Rebuilt the pipeline in Snowflake to check that it runs the same way on a second cloud warehouse. Database PORTFOLIO, schema OHARE. Loaded the same BTS CSV through Snowsight as ORD_DELAYS (650 rows).

Converted the four SQL files to Snowflake (sql/snowflake/). Changes: -- comments instead of #, full table names, and UNPIVOT cause labels mapped with a CASE.

Results matched BigQuery exactly:

- `01_checks`: 650 rows, 202301 to 202609, 45 months, no duplicates, largest gaps 240 minutes and 1 count.
- `02_stg_delay_cause`: 90 rows (45 per airline).
- `03_mart_delay_by_cause`: 450 rows. Cause minutes match staging (10,356,258).
- `04_findings`: United 79.1% vs American 75.5% on-time, NAS 29.0% vs 16.8%, United 77.8% to 71.7% in 2026.

## AI use

Built with Claude as an AI assistant.

**Claude drafted:** the BigQuery SQL, the Snowflake conversion, the Excel workbook, and the PowerPoint slide.

**I did:** chose the questions, benchmark, and window, downloaded the data, .ran every query in BigQuery, loaded the data and reran every query in Snowflake, built the Tableau chart and the Excel PivotTable, and validated every output.

**How outputs were validated:**
- Every SQL check returned the expected value (row counts, duplicates, minute and count totals).
- Excel was built from the raw BTS file, separately from SQL, and matched BigQuery on 13 of 13 checks.
- My PivotTable matched the Excel formulas and the data.
- Tableau matched the Excel Seasonal sheet.
- Outside check: United at ORD, September 2026, shows 68.85% on-time on the BTS website, exactly matching my SQL.
- Snowflake matched BigQuery on every check and finding.

**Corrections made along the way:**
- An earlier plan proposed breaking delays down by route. The data turned out to be airport-level only, so route was dropped before building.
- My first PivotTable included 2026, so January to September had 4 years and October to December had 3. Filtered it to 2023 to 2025 to match the rest of the analysis.
- The slide title first said NAS "drove" the 2026 decline. Changed to "accounts for most of," since the data shows the link, not the cause.
- A first quick comparison in Snowflake used all 45 months and counted only delayed flights as late, giving American 76.3% on-time. Rerunning the original views with the 2023 to 2025 window and the BTS definition matched BigQuery exactly.

## Limits

- Airport-level monthly data, not individual flights, so no time-of-day or route detail.
- NAS covers several things (air traffic control, congestion, volume), and the data doesn't separate them.
- Delay causes are reported by the airlines, and a delay split across causes is prorated by BTS.
- Comparisons show links, not proof of cause.
- 2026 covers January to September only.
