# 🎧 Spotify Listening Behavior Analytics — Power BI

A dark-themed, interactive 3-page Power BI dashboard analyzing **Spotify listening history** — albums, artists, tracks played over time, user listening patterns by hour/day, and a parameter-driven track frequency vs listening time quadrant analysis.

> ⚠️ **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## 🎯 Project Objective

To build a listening behavior dashboard that answers:

- Kitne **Albums, Artists, aur Tracks** played hue hain time ke saath, aur **YoY (Year over Year)** growth kya hai?
- **Top 5 albums / artists / tracks** kaunse hain by total play count?
- **Weekday vs Weekend** listening split kya hai?
- User kis **hour aur day** pe sabse zyada sunta hai (heatmap)?
- **Listening Time (min)** aur **Track Frequency** ke basis pe tracks ka quadrant distribution kaisa hai?
- Platform-wise (Android, iOS, Mac, Windows, Cast to device) behavior kaisa hai?

---

## 🖥️ Dashboard Pages & Previews

### 1. Overview — Listening Performance
![Spotify Overview](screenshots/01_overview.png)
- **Platform slicer** (Android, Cast to device, iOS, Mac, Windows) + Multiple selection dropdown
- **3 KPI columns** — Albums Played (5,289), Artists Played (2,886), Tracks Played (8,686)
- **Area/Line Charts** — Albums/Artists/Tracks Played Over Time (2016–2024) with min/max highlighted points
- **LY vs PY cards** — Latest Year vs Previous Year comparison (e.g., 1,481 vs PY 1,872 = -20.89%)
- **Donut Charts** — Weekday vs Weekend split (e.g., 43.27% vs 56.73%)
- **Top 5 Albums / Top 5 Artists / Top 5 Tracks** — horizontal bar charts
  - Top albums: The Beatles (1,568), Past Masters (1,448), Abbey Road (991)...
  - Top artists: The Beatles (10.6K), The Killers (4.6K), John Mayer (3.6K)...
  - Top tracks: In the Blood (122), Ode To The... (113), 19 Días y 50... (101)...

### 2. Listening Pattern — Heatmap & Quadrant Analysis
![Spotify Heatmap & Quadrant](screenshots/02_heatmap_quadrant.png)
- **Hour × Day Heatmap** — 0–23 hours × Mon–Sun, green intensity + right-side total bar (peak: Hour 0 → 4,015 plays)
- **What-if Parameters (sliders)** — Listening Time(min) and Track Frequency
- **Quadrant Scatter Plot** — Avg Listening Time (X) vs Track Frequency (Y), with threshold lines from parameters
- Colored quadrants — green (high freq, low time), grey, etc. — **CF Quadrant** DAX se driven

### 3. Album Details Grid
![Spotify Album Details](screenshots/03_album_details.png)
- Album-wise table: Album Name, No of Albums, No of Artist, No of Track, Milliseconds, Avg Listening Time (min)
- Total row at bottom: **7,907 albums**, **4,112 artists**, **13,665 tracks**, **192,295,30935 ms**, **2.14 avg min**
- Sortable columns

---

## 🧱 Data Model

**Tables:**
- `spotify_history` — album_name, artist_name, track_name, ms_played, platform, timestamp
- `Date Table` — Date, Year (marked as date table)
- `Listening Time(min)` — what-if parameter
- `Track Frequency (Parameter)` — what-if parameter

---

## 🧮 DAX Highlights (21 Measures)

Full DAX reference is in [`DAX_Measures.xlsx`](DAX_Measures.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Distinct counts** | `No of Albums`, `No of Artist`, `No of Track` | `DISTINCTCOUNT(...)` |
| **Min/Max line highlighting** | `MinMax Tracks Line Chart`, `MinMax AArtist Chart` | `MAXX`/`MINX` with `ALLSELECTED` → only min/max points return a value |
| **Latest year vs PY** | `Latest_yearAlbums`, `Previoue_yearAlbums`, `PY on YOY Album` | `MAX(Date[Year])` aur `-1` year filter + `DIVIDE` + formatted narrative |
| **Same pattern for Artists & Tracks** | `Latest_yearArtists`, `Latest_yearTracks`, `PY on YOY Artists`, `PY on YOY Tracks` | Reusable year-over-year pattern |
| **Avg listening time** | `Avg listeniing Time(min)` | `AVERAGE(ms_played) / 60000` |
| **Frequency** | `Track Frequency` | `COUNTROWS(spotify_history)` |
| **Quadrant classification** | `CF Quadrant` | `SWITCH(TRUE(), ...)` comparing avg time & frequency against parameter thresholds → returns 1/2/3/4 |
| **SPLY** | `Sameply` | `SAMEPERIODLASTYEAR('Date Table'[Year])` |
| **Parameter selected values** | `Listening Time(min) Value`, `Track Frequency (Parameter) Value` | `SELECTEDVALUE(...)` for what-if parameters |

**Key takeaway:** `ALLSELECTED` + `MAXX/MINX` se line chart pe sirf min aur max points highlight kiye; what-if parameters aur `CF Quadrant` se dynamic quadrant coloring.

---

## 📈 Visuals Used

- **KPI Cards** — Albums, Artists, Tracks Played
- **Area / Line Charts** — Over time (2016–2024), with min/max labels
- **Donut Charts** — Weekday vs Weekend split
- **Bar Charts** — Top 5 Albums, Artists, Tracks
- **Heatmap Matrix** — Hour (0–23) × Day (Mon–Sun)
- **Scatter Plot** — Avg Listening Time vs Track Frequency with quadrant coloring
- **What-if Sliders** — Listening Time, Track Frequency
- **Table** — Album-level details grid
- **Slicers** — Platform, Multiple selection, Album filters

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, dark-theme report design
- **Power Query** — data cleaning, date table, parameter setup
- **DAX** — 21 custom measures (distinct counts, YoY narrative, min/max highlighting, quadrant logic, what-if parameters)

---

## 📂 Repository Contents
