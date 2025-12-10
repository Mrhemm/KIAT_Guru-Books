## KIAT Books - Data Cleaning and Exploratory Work

This folder is dedicated to cleaning and exploring the World Bank KIAT Guru data. It keeps raw and cleaned "books" (survey instruments, scorebooks, and supporting documentation) in one place so downstream analysis can run from consistent inputs.

### What is KIAT Guru?
- Government-community program in remote Indonesian primary schools that links the Teacher Special Allowance to community accountability.
- Randomized rollout ("Scores, Camera, Action") across 270 schools in 220 villages, with four arms: Control, Social Accountability only (SAM), SAM + Score-based incentives, and SAM + Camera-based presence incentives.
- Focused on improving teacher presence/service quality and student learning in hard-to-reach areas.

### Setup, waves, and surveys (2016-2019)
- Baseline (late 2016-early 2017): student learning assessments (Indonesian and math), unannounced teacher absence checks, household/parent surveys, plus principal, teacher, village official, and committee interviews.
- Endline (about 2018): repeat of learning tests and core surveys to capture short-run impacts.
- Follow-up (2019, subset of arms): learning, attendance, and perception measures to gauge persistence.
- Household samples: typically 20 surveyed parents per school aligned to enrolled children.

### Why this folder
- Purpose: staging area for KIAT raw data, cleaning scripts, and quick exploratory notebooks. No modeling or inference lives here.
- Deliverables: cleaned tables for downstream use, exploratory summaries/plots, and documentation of data quirks or fixes.
- Analysis and research projects are kept in separate, folderized efforts (for example, `KIAT-Parental_Engagement`), each with its own cleaning regime and README.

### Significance
- Provides a consistent, documented base for studying KIAT Guru impacts, including links between teacher accountability, parental engagement, and student learning across the 2016-2019 waves.
- Centralizes trusted inputs so specialized projects can branch off without duplicating cleaning work.

### Folder intent and references
- Folder intent: hold KIAT Guru raw/cleaned books, lightweight cleaning scripts, and exploratory notebooks only—no modeling or full research writeups here.
- `data-dictionary-2016.md`: baseline (2016–2017) survey book/file map with module coverage and counts; use to decode variable-level details via the World Bank dictionary links.
- `data-dictionary-2018.md`: endline (Feb–Apr 2018) survey modules, including added teacher written questionnaire (Module N) and panel tracking notes.
- `data-dictionary-2019.md`: follow-up (2019) survey modules and sample sizes for continued learning/attendance/perception measurement.
- `data-dictionary-process-monitoring.md`: 2016–2018 process monitoring instruments (attendance via manual/camera/verification, scorecards, school characteristics, meeting participation, ID crosswalks).

