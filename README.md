# Tunisair: Flight Performance & Operational Efficiency Dashboard

Academic project — **Data Visualization & Dashboard Design**
Tunis Business School, University of Tunis · Academic year 2026-2027

Interactive Power BI dashboard analysing punctuality, delay causes and airport/route performance
for Tunisair over **January 2023 – December 2025** (36 months, 70,272 flight legs after cleaning).

> **Data disclosure:** the dataset is **synthetic**. Flight records, routes, aircraft assignments and
> delay causes are simulated; annual passengers and punctuality are calibrated on published Tunisair
> indicators, and delay patterns are modelled on a public Kaggle/Zindi dataset (2016–2018).
> Targets are hypothetical (except the 69.2% European benchmark, EUROCONTROL CODA Digest 2024).
> Results do **not** represent real Tunisair operations. Use of synthetic data was approved in writing by the instructor.

## Team

| Member | Responsibilities |
|---|---|
| Sahar Bhiri | Business context, documentation, coordination, presentation, peer review, submission |
| Malik Chourabi | Power Query import, profiling, cleaning, dimensions, Page 3 (Airports & routes) |
| Chayma Lessis | Date dimension, star schema, DAX measures, validation, Page 2 (Delay causes) |
| Youssef Harbi | Theme, Page 1, interactions, Page 4 (Insights), final assembly |

Instructor: Ghada Ben Belgacem

## Repository structure

```
.
├── data/
│   └── Tunisair_Flight_Data_2023_2025_v4.xlsx    # raw workbook (Flights, Airports, Aircraft, Targets, Published_KPIs)
├── powerbi/
│   ├── Tunisair_Dashboards_Final.pbix            # Power BI Desktop report (open with Power BI Desktop)
│   └── Tunisair_Dashboards_Final.pdf             # PDF export of the 4 report pages
├── docs/
│   ├── Tunisair_Report_Final.pdf                 # full project report
│   ├── Tunisair_Presentation_Final.pptx          # final presentation
│   └── evidence/                                 # Power BI Desktop screenshots (see below)
├── .gitignore
├── .gitattributes
└── README.md
```

## Dashboard pages

| Page | Question | Content |
|---|---|---|
| 1. Overview | *Is flight performance meeting its targets?* | 5 KPI cards, monthly on-time trend vs 60% target, delayed flights by month, punctuality by weekday |
| 2. Delay causes | *Which reported delay causes weigh the most?* | Delayed flights and delay minutes by cause, monthly cause composition |
| 3. Airports & routes | *Where are delays concentrated?* | Top 10 origin airports, top 10 routes, expandable origin × destination matrix |
| 4. Insights | *What should management do next?* | Finding / evidence / implication / recommended action |

## Key results (project dataset)

- **70,272** flights · **40.5 %** on-time departures (target 60 %, European benchmark 69.2 %)
- Average departure delay **65.5 min** · cancellation rate **2.7 %** · seat-based load factor **74.2 %**
- **40,731** delayed flights (completed, departure delay ≥ 15 min), **4,444,937** delay minutes
- Airline/Carrier is the most frequent reported cause (31.3 %); Late Arriving Aircraft costs the most minutes (30.3 %)
- Weakest periods: August, September, December; Sundays and Fridays
- Departures from outstations to Tunis are the most delayed (79.8 min vs 50.0 min from Tunis)

## Data model

Star schema: `FactFlights` (one row per scheduled flight leg) with one-to-many, single-direction
relationships to `DimDate`, `DimOriginAirport`, `DimDestinationAirport` and `DimAircraft`.
`Targets` and `Published_KPIs` are disconnected reference tables read by the measures.
All measures live in a `_Measures` table (core: Total/Completed/Delayed Flights, On-Time Departure Rate,
Average Departure/Arrival Delay, Cancellation Rate, Delay Minutes, Load Factor, targets and gaps,
month-over-month and year-over-year measures).

Project rule: a **delayed flight** is a completed flight with departure delay ≥ 15 minutes.

## Data preparation (Power Query)

Raw 70,517 flights → 70,272 after removing 245 duplicate `FlightID`s. Main fixes: trim/clean text,
date parsing with locale (en-GB), airport code normalisation, country label standardisation,
`UNK` airport row appended, `Unassigned` aircraft row, status spelling (`Canceled` → `Cancelled`),
delay-cause cleaning (`DelayCause_Clean`), and a `Route` column. Details in the report (section 5).

## Evidence screenshots (`docs/evidence/`)

| File | Shows |
|---|---|
| `01_powerquery_factflights_final_steps.png` | FactFlights final applied steps |
| `02_powerquery_flightid_duplicate_removal.png` | FlightID duplicate removal (70,272 distinct) |
| `03_powerquery_airport_country_standardization.png` | DimOriginAirport country standardisation |
| `04_powerquery_unk_airport_appended.png` | `UNK` airport row appended |
| `05_dimdate_calendar_table.png` | DimDate calendar table |
| `06_data_model_star_schema.png` | Model view / relationships |
| `07_dax_measures_table.png` | `_Measures` table |

## How to open the dashboard

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `powerbi/Tunisair_Dashboards_Final.pbix`.
3. If Power Query asks for the data source, point it to `data/Tunisair_Flight_Data_2023_2025_v4.xlsx`
   (*Home → Transform data → Data source settings → Change Source*).

## Sources

1. Tunisair quarterly activity indicators, 2025 — Conseil du Marché Financier (cmf.tn)
2. EUROCONTROL, CODA Digest Annual 2024
3. Kaggle / Zindi, Tunisair flight-delay dataset (2016–2018)
4. Tunis Business School, Final Project Brief 2026–2027
