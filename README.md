# How I rescued storm-damaged records and made them searchable in seconds

**Case study: a web app that lets a team keep signing on paper and saves a photo of every signature in the cloud, with no extra software cost. I also moved ~2,890 handwritten records into it, and more are on the way.**

### [▶ Read the case study and try the demo](https://josecabfe.github.io/storm-proof-records/?lang=en) · [Versión en español](https://josecabfe.github.io/storm-proof-records/?lang=es)

A training and consulting firm (5,100+ alumni, 190+ courses in 11 years) kept proof of every certificate handover on paper. Then the strongest hailstorm in years broke parts of the office roof, and rainwater soaked some of the sheets. Finding a record used to take ~3 minutes, or 6+ if the sheet was archived. Now it takes seconds.

---

[![The demo: search a person and see every course, with the scanned signature](assets/dashboard.png)](https://josecabfe.github.io/storm-proof-records/?lang=en)

*The interactive demo, with fictional data.*

## The problem

- Paper sheets were the only proof of delivery. During an El Niño season, the strongest hailstorm in years (tennis-ball-sized hail) broke parts of the office roof, and leaking water soaked and stained the sheets kept closest at hand.
- Checking whether someone had picked up a certificate meant flipping through sheets by hand: ~3 minutes for the current year, twice as long or more if archived.
- The records were messy, with signatures over two rows, wrong years, notes in the margins and signed slips taped to the back.

**Constraints from management:** keep signing on paper; make it a separate system that doesn't depend on any of the company’s existing software; move the stored paper sheets to digital records; no new software costs.

## The solution

1. The person signs a redesigned paper slip (course code and number in boxes).
2. Staff take a photo with a phone from the web app.
3. The photo is compressed in the browser (3–5 MB → ~250 KB).
4. It is saved to Drive by year and course, with an automatic file name.
5. The spreadsheet (same layout as the paper sheet) gets a "View signature" link.
6. Anyone can search by name or ID across all courses and years.

## The data migration

| | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|
| Courses | 10 | 13 | 13 | 15 | 14 | 8 | **73** |
| Records (people) | 413 | 430 | 484 | 589 | 627 | 349 | **~2,890** |
| Certificate handovers | 371 | 382 | 438 | ~454 | ~498 | ~163 | **~2,300** |

- Handovers include signatures on the sheet, signed slips and courier deliveries with a tracking number.
- Transcription, automatic validation (numbering, ID and date formats) and ambiguous cases (~80 in 2024–2026 alone) resolved with management, paper in hand.
- Business rules applied consistently: date without signature = not picked up; signature without date = picked up on the course's most common date; two dates = the most recent; margin marks = ignored.
- **0 records lost.** 2021–2026 is done; the remaining years back to 2018 are being loaded with the same process.

## Results

| | Before | After |
|---|---|---|
| Did this person get their certificate? | ~3 min flipping sheets (6+ if archived) | Answer in seconds |
| Proof of delivery | One damaged paper copy | Photo backed up in the cloud |
| Team routine | Sign on paper | Sign on paper + one photo |
| Software cost | — | $0 (Google Workspace) |

## Tools

Google Apps Script (JavaScript) · Google Sheets · Google Drive · HTML/CSS/JS · clasp · git

---

*Real project at my current job. To protect our clients' personal information, I don't show names, ID numbers or screenshots of the real system. The demo data and the recreated sheet are fictional and were generated with AI. Numbers are rounded.*

*Another project for the same team: [How I optimized a payment process from 5 minutes to under 1](https://josecabfe.github.io/payments-invoicing-case-study/)*

*Built by José Cabral Ferraro · [LinkedIn](https://www.linkedin.com/in/jose-cabral-ferraro/)*
