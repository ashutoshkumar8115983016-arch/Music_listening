# Spotify Listening Behavior Analytics — Power BI

A dark-themed, interactive 3-page Power BI dashboard analyzing **Spotify listening history** — albums, artists, tracks played over time, user listening patterns by hour/day, and a parameter-driven track frequency vs listening time quadrant analysis.

> **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## Project Objective

To build a listening behavior dashboard that answers:

- How many **Albums, Artists, and Tracks** were played over time, and what is the **YoY growth**?
- What are the **Top 5 albums / artists / tracks** by play count?
- What is the **Weekday vs Weekend** listening split?
- At which **hour and day** does the user listen the most (heatmap)?
- How are tracks distributed across quadrants based on **Listening Time (min)** and **Track Frequency**?
- What is the behavior across platforms (Android, iOS, Mac, Windows, Cast to device)?

---

## Dashboard Pages & Previews

### 1. Overview — Listening Performance
![Spotify Overview](Screenshot/Overview.png)
- **Platform slicer** (Android, Cast to device, iOS, Mac, Windows) + Multiple selection dropdown
- **3 KPI columns** — Albums Played (5,289), Artists Played (2,886), Tracks Played (8,686)
- **Area/Line Charts** — Albums/Artists/Tracks Played Over Time (2016–2024) with min/max highlighted points
- **LY vs PY cards** — Latest Year vs Previous Year comparison
- **Donut Charts** — Weekday vs Weekend split
- **Top 5 Albums / Top 5 Artists / Top 5 Tracks** — horizontal bar charts

### 2. Listening Pattern — Heatmap & Quadrant Analysis
![Spotify Heatmap & Quadrant](Screenshot/Listening%20Paterns.png)
- **Hour × Day Heatmap** — 0–23 hours × Mon–Sun, green intensity + right-side total bar
- **What-if Parameters (sliders)** — Listening Time(min) and Track Frequency
- **Quadrant Scatter Plot** — Avg Listening Time (X) vs Track Frequency (Y), with threshold lines from parameters
- Colored quadrants driven by **CF Quadrant** DAX measure

### 3. Album Details Grid
![Spotify Album Details](Screenshot/Data.png)
- Album-wise table: Album Name, No of Albums, No of Artist, No of Track, Milliseconds, Avg Listening Time (min)
- Total row: **7,907 albums**, **4,112 artists**, **13,665 tracks**, **2.14 avg min**

---

## Data Model

**Tables:**
- `spotify_history` — album_name, artist_name, track_name, ms_played, platform, timestamp
- `Date Table` — Date, Year (marked as date table)
- `Listening Time(min)` — what-if parameter
- `Track Frequency (Parameter)` — what-if parameter

---

## DAX Highlights (21 Measures)

Full DAX reference is in [`Dax_s.xlsx`](Dax_s.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Distinct counts** | `No of Albums`, `No of Artist`, `No of Track` | `DISTINCTCOUNT(...)` |
| **Min/Max line highlighting** | `MinMax Tracks Line Chart`, `MinMax AArtist Chart` | `MAXX`/`MINX` with `ALLSELECTED` |
| **Latest year vs PY** | `Latest_yearAlbums`, `Previoue_yearAlbums`, `PY on YOY Album` | `MAX(Date[Year])`, `-1` year filter, `DIVIDE`, formatted narrative |
| **Avg listening time** | `Avg listeniing Time(min)` | `AVERAGE(ms_played) / 60000` |
| **Frequency** | `Track Frequency` | `COUNTROWS(spotify_history)` |
| **Quadrant classification** | `CF Quadrant` | `SWITCH(TRUE(), ...)` comparing avg time & frequency against parameter thresholds |
| **SPLY** | `Sameply` | `SAMEPERIODLASTYEAR('Date Table'[Year])` |
| **Parameter values** | `Listening Time(min) Value`, `Track Frequency (Parameter) Value` | `SELECTEDVALUE(...)` |

---

## Visuals Used

- **KPI Cards** — Albums, Artists, Tracks Played
- **Area / Line Charts** — Over time (2016–2024)
- **Donut Charts** — Weekday vs Weekend split
- **Bar Charts** — Top 5 Albums, Artists, Tracks
- **Heatmap Matrix** — Hour (0–23) × Day (Mon–Sun)
- **Scatter Plot** — Avg Listening Time vs Track Frequency with quadrant coloring
- **What-if Sliders** — Listening Time, Track Frequency
- **Table** — Album-level details grid
- **Slicers** — Platform, Multiple selection, Album filters

---

## Tools Used

- **Power BI Desktop** — data modeling, DAX, dark-theme report design
- **Power Query** — data cleaning, date table, parameter setup
- **DAX** — 21 custom measures (distinct counts, YoY narrative, min/max highlighting, quadrant logic, what-if parameters)

---

## Repository Contents
