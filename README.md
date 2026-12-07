# ORD Delay Drivers

What drives United's arrival delays at Chicago O'Hare, and when? A reliability analysis of public BTS on-time data, comparing United with American at the same airport.

**Tools:** BigQuery SQL, Snowflake SQL, Excel, Tableau, PowerPoint

**Chart:** [Tableau Public](https://public.tableau.com/app/profile/giuliana.vazquez/viz/ORD_Delay_Drivers/Delaycausesbymonth)

**Built with Claude as an AI assistant.** Every output was validated against BigQuery, Excel, and the BTS website, and the full pipeline was rebuilt in Snowflake with every check and finding matching BigQuery.  See the AI use section of the [decision log](docs/decision_log.md).

## Key findings

- **United is more reliable than American at O'Hare.** 79.1% on-time vs 75.5%, and 14.5 delay minutes per flight vs 21.2 (2023 to 2025).
- **More of United's delay comes from the air traffic system.** NAS (air traffic control, congestion, volume) is 29% of United's delay minutes vs 17% for American.
- **Delays peak in July.** United averages 25.4 delay minutes per flight in July vs 8.5 in October. November shows a NAS spike.
- **United's reliability fell in 2026.** On-time dropped from 77.8% to 71.7% (January to September vs 2025), and NAS accounts for about 83% of the increase in delay minutes per flight.

These are comparisons, not proof of cause.

## Data

BTS Airline On-Time Statistics and Delay Causes, monthly by airline at ORD, January 2023 to September 2026. United and American use their network totals, which include regional partners.

## Repo

| Folder | What's in it |
|---|---|
| `sql/` | BigQuery checks, staging view, mart view, and findings |
| `sql/snowflake/` | Snowflake version of the same four files, with matching results |
| `excel/` | Workbook with Summary, Seasonal chart, Pivot, and Reconciliation |
| `docs/` | Decision log and one-slide PowerPoint summary |

## Limits

- Airport-level monthly data, so no route or time-of-day detail.
- NAS combines several causes that the data doesn't separate.
- 2026 covers January to September only.
