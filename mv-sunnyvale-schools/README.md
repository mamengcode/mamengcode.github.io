# Mountain View & Sunnyvale Area Elementary Schools — Metrics & Reviews

Compiled on **2026-12-02** from live **GreatSchools**, **Niche**, and **SchoolDigger** profiles (plus district **Open Enrollment** pages) for 8 elementary schools across Sunnyvale, Mountain View, and Los Altos.

**Live GitHub Pages Dashboard:** https://mamengcode.github.io/mv-sunnyvale-schools/

## Schools Included

| School | District | City | Grades | Notes |
|---|---|---|---|---|
| Cumberland Elementary School | Sunnyvale School District (`SSD`) | Sunnyvale | K–5 | — |
| Cherry Chase Elementary School | Sunnyvale School District (`SSD`) | Sunnyvale | K–5 | — |
| West Valley Elementary School | Cupertino Union School District (`CUSD`) | Sunnyvale | K–5 | Sunnyvale address inside CUSD boundary |
| Almond Elementary School | Los Altos School District (`LASD`) | Los Altos | K–6 | Borders Mountain View |
| Benjamin Bubb Elementary School | Mountain View Whisman School District (`MVWSD`) | Mountain View | K–5 | — |
| Santa Rita Elementary School | Los Altos School District (`LASD`) | Los Altos | K–6 | Borders Mountain View |
| Amy Imai Elementary School | Mountain View Whisman School District (`MVWSD`) | Mountain View | K–5 | Renamed from **Frank L. Huff Elementary** in June 2021 |
| Louis E. Stocklmeir Elementary School | Cupertino Union School District (`CUSD`) | Sunnyvale | K–5 | Sunnyvale address inside CUSD boundary |

## 2027–28 Open Enrollment Windows

| District | Schools | 2027–28 Window | Notes | Official Link |
|---|---|---|---|---|
| **MVWSD** | Benjamin Bubb, Amy Imai | `Jan 19 – Feb 5, 2027` | Register at neighborhood school and optionally request 1 Choice School (lottery notifications in March). | [MVWSD Registration](https://www.mvwsd.org/services_and_requests/register_a_student) |
| **CUSD** | West Valley, Louis E. Stocklmeir | `Mar 22 – Apr 2, 2027` | Attendance Area Priority Open Enrollment via ParentVUE; Alternative Schools window `Feb 1–12, 2027`. | [CUSD Open Enrollment](https://www.cusdk8.org/departments/new-student-assignment/open-enrollment/2027-2028-open-enrollment) |
| **SSD / SESD** | Cumberland, Cherry Chase | `Early Feb (TBD)` | 2027–28 dates not yet posted; `2026–27` ran `Feb 2–13, 2026`. | [SESD Open Enrollment](https://www.sesd.org/about-usnew/departments/student-information-enrollment/open-enrollment) |
| **LASD** | Almond, Santa Rita | `First 10 school days of Mar` | Standing Intradistrict Open Enrollment policy; Priority New Student Registration `Jan 15–29, 2027`. | [LASD Transfers](https://www.lasdschools.org/interdistrictintradistrict-transfer) |

## Data Vintages & Source Notes

- **GreatSchools (`2026` ratings):** Overall Rating, Test Scores, and Student Progress are out of `10`. Equity is omitted on all 8 profiles (`null` / `N/A`); Amy Imai is hosted under its legacy `Frank-L.-Huff-Elementary-School` URL.
- **Niche (`2027` Best Schools / `2024–25` CA SBAC):** Ranks are out of `5,761` California public elementary schools. Louis E. Stocklmeir is unranked on the Niche CA list (`#76 of 254` Santa Clara County / `#273 of 849` Bay Area); 4 schools (`West Valley`, `Benjamin Bubb`, `Santa Rita`, `Amy Imai`) have `0` Niche reviews.
- **SchoolDigger (`2026` rankings / `2025–26` CAASPP/CAST):** Live profile hero rankings are out of `5,817` California elementary schools.
- **Open Enrollment (`2026-12-02`):** Dates verified on `2026-12-02` across all 4 districts (`MVWSD`, `CUSD`, `SSD / SESD`, and `LASD`).

## Files in This Folder

- `index.html` — Zero-dependency standalone interactive dashboard (open directly in Chrome, Safari, or Firefox; adapts automatically to light/dark system theme).
- `schools-data.json` — Canonical structured dataset with exact metrics, data years, canonical URLs, and tagged parent review themes.
- `schools-metrics.csv` — Flat 31-column RFC 4180 CSV generated from `schools-data.json` for Google Sheets or Excel.
- Sync & validation script: `/Users/mengma/.agents/skills/school-metrics-updater/scripts/sync_schools.py` (`sync` regenerates the CSV, embeds `SCHOOLS_DATA` into `index.html`, and mirrors to GitHub Pages; `validate` verifies JSON/CSV/HTML/Pages parity).
