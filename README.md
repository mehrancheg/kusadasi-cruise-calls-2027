# Kuşadası (Ephesus) Cruise Port Ship Calls in 2027

An open dataset of the cruise ships scheduled to call at Kuşadası, Türkiye, in 2027. Kuşadası is the cruise port for the ancient city of Ephesus, and the number of ships in port on a given day is the main driver of crowding at the site.

- **452 ship calls** on **257 days**, by **64 ships** of **27 cruise brands**
- Period covered: 2 January 2027 to 30 December 2027
- Version 1.0, compiled November 2026
- Archived on Zenodo with a DOI: https://doi.org/10.5281/zenodo.24570033

This repository is a mirror of the Zenodo record. If you cite the dataset, please cite the Zenodo DOI.

## Files

| File | Contents |
|---|---|
| `kusadasi_cruise_calls_2027.csv` | The dataset as published on Zenodo (452 rows). |
| `kusadasi_cruise_calls_2027_hhmm.csv` | The same rows with arrival and departure written as `HH:MM`. Derived from the file above; no other changes. |
| `Kusadasi_Cruise_Calls_2027_Report.pdf` | Three-page report: method, seasonality, busiest days, guidance for visitors to Ephesus. |
| `CITATION.cff` | Citation metadata. |

## Columns

| Column | Description |
|---|---|
| `date` | Date of the call, `YYYY-MM-DD`. |
| `weekday` | Day of the week, derived from `date`. |
| `ship` | Ship name, standardised (for example "C. Infinity" became "CELEBRITY INFINITY"). |
| `line` | Cruise brand operating the ship. |
| `arr` | Scheduled arrival, local time, written as `hour.tens-of-minutes`: `9.0` is 09:00 and `6.3` is 06:30. |
| `dep` | Scheduled departure in the same format. `0.0` is midnight (31 calls). |

Arrival and departure are blank for 6 calls where the source gave no time. In the `_hhmm` file the columns are named `arrival_time` and `departure_time`.

## Key figures

- Peak season is May to October: 336 of 452 calls (74%). October is the busiest month with 63 calls.
- December to February is very quiet: 37 calls in three months.
- Saturday (90 calls) and Tuesday (80) are the busiest weekdays; Friday (46) and Monday (51) the quietest.
- Two or more ships are in port on 126 days, three or more on 59 days, and four ships on 10 days.
- Largest brands by number of calls: Celestyal (100), Viking (59), Royal Caribbean (52), Celebrity Cruises (37), Windstar (31).

Calls per month:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 5 | 21 | 25 | 54 | 58 | 54 | 53 | 54 | 63 | 33 | 12 |

## Source and method

The source is the 2027 ship-call list for Kuşadası cruise port (Ege Port Kuşadası) as circulated to local tourism operators in November 2026. Ship names were standardised, each ship was assigned to its cruise brand, arrival and departure hours were parsed where given, and the weekday was derived from the date.

The list was spot-checked against the public schedule database CruiseTimetables.com: on 14 July 2027 the same four ships and times appear in both; on 14 June 2027 the public database lists one additional ship (Oceania Nautica).

## Limitations

- This is a planning snapshot, not a confirmed timetable. Cruise lines add, cancel and re-time calls throughout the year. Always confirm times with your cruise line.
- For scale, Ege Port reported almost 620 calls in 2025 (Cruise Industry News, 30 December 2025), so the 2027 total is likely to grow as itineraries are finalised.
- Passenger numbers are not in the source and are not estimated.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose, provided you give credit. See `LICENSE`.

## How to cite

Chegini, H. (2026). *Kuşadası (Ephesus) Cruise Port Ship Calls in 2027: A Schedule Dataset and Crowd-Timing Analysis for Visitors to Ephesus* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.24570033

## Author and competing interests

Hussain Chegini, MTurkiye Travel, Kuşadası, Türkiye. Contact: info@mturkiye.com

The author runs a licensed travel agency in Kuşadası that offers tours to Ephesus. A readable version of the schedule is at https://mturkiye.com/blog/kusadasi-cruise-port-schedule-2027/
