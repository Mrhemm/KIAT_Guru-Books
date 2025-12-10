# Data Dictionary: KIAT Guru Impact Evaluation 2016-2018 Process Monitoring

**Reference ID**: IDN_2016-2018_KIAT-GURU-PM_v01-ID_M  
**DOI**: https://doi.org/10.48529/y49e-tr27  
**Producer(s)**: Arya Gaduh, Menno Pradhan, Jan Priebe, Dewi Susanti, Social Sustainability and Inclusion (SEAS2) Unit  
**Source**: [World Bank Microdata Library - Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary)

---

## Overview

This document provides a comprehensive data dictionary for all variables in the KIAT Guru Impact Evaluation 2016-2018 Process Monitoring dataset. The process monitoring data was collected in Indonesia from 2017-2018 to track the implementation and progress of the KIAT Guru program.

**Note**: Detailed variable descriptions for each file can be accessed by clicking on individual file links in the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary). This document provides the file structure and metadata. Variable-level details should be added from the individual file pages.

### Abstract
The KIAT Guru program is an intervention that links a community-based monitoring scheme with a government allowance specifically received by teachers working in remote schools in Indonesia. The program was launched by the Ministry of Education and Culture (MoEC) and the National Team for the Acceleration of Poverty Reduction (TNP2K) and was developed in collaboration with the World Bank. This process monitoring dataset tracks the day-to-day implementation of the program, including teacher attendance, scorecard evaluations, school characteristics, and meeting participation.

### Unit of Analysis
Schools, Teachers, School Principals, Meetings, Daily Attendance Records, Scorecard Evaluations

### Data Collection Period
2017 - 2018

---

## Data Files

### Implementation and Timeline

#### file_1.dta
- **Description**: KIAT Guru implementation timeline and details of activities
- **Cases**: 203
- **Variables**: 20
- **Variables**: *[To be populated from data dictionary]*

---

### Teacher Attendance Records

#### file_2_dhg.dta
- **Description**: Daily teacher attendance record based on manual form (DHG)
- **Cases**: 4343
- **Variables**: 49
- **Variables**: *[To be populated from data dictionary]*

#### file_2_flg.dta
- **Description**: Teacher scorecard indicators related to attendance
- **Cases**: 2470
- **Variables**: 57
- **Variables**: *[To be populated from data dictionary]*

#### file_2_fpkg.dta
- **Description**: Daily teacher attendance verification record
- **Cases**: 6917
- **Variables**: 194
- **Variables**: *[To be populated from data dictionary]*

#### file_2_kiat_kamera.dta
- **Description**: Daily teacher attendance record based on camera
- **Cases**: 190495
- **Variables**: 12
- **Variables**: *[To be populated from data dictionary]*

---

### Scorecard Evaluations

#### file_3_guruawal.dta
- **Description**: Teacher scorecard indicators (first-time established)
- **Cases**: 2542
- **Variables**: 29
- **Variables**: *[To be populated from data dictionary]*

#### file_3_gururev.dta
- **Description**: Teacher scorecard indicators (after the first evaluation meeting)
- **Cases**: 10508
- **Variables**: 28
- **Variables**: *[To be populated from data dictionary]*

#### file_3_kepsekawal.dta
- **Description**: School principal scorecard indicators (first-time established)
- **Cases**: 1211
- **Variables**: 21
- **Variables**: *[To be populated from data dictionary]*

#### file_3_kepsekrev.dta
- **Description**: School principal scorecard indicators (after the first evaluation meeting)
- **Cases**: 1240
- **Variables**: 21
- **Variables**: *[To be populated from data dictionary]*

#### file_3_nilaiflg.dta
- **Description**: Teacher and school principal monthly scores
- **Cases**: 44488
- **Variables**: 15
- **Variables**: *[To be populated from data dictionary]*

---

### School Characteristics

#### file_6_2016.dta
- **Description**: KIAT Guru school characteristics for academic year 2015/2016
- **Cases**: 1973
- **Variables**: 13
- **Variables**: *[To be populated from data dictionary]*

#### file_6_2017.dta
- **Description**: KIAT Guru school characteristics for academic year 2016/2017
- **Cases**: 1993
- **Variables**: 15
- **Variables**: *[To be populated from data dictionary]*

#### file_6_2018.dta
- **Description**: KIAT Guru school characteristics for academic year 2017/2018
- **Cases**: 2004
- **Variables**: 20
- **Variables**: *[To be populated from data dictionary]*

---

### Meeting Participation

#### file_7.dta
- **Description**: Participant profile in KIAT Guru meetings
- **Cases**: 203
- **Variables**: 36
- **Variables**: *[To be populated from data dictionary]*

---

### Reference Data

#### file_8.dta
- **Description**: Teacher ID concordance
- **Cases**: 2868
- **Variables**: 7
- **Variables**: *[To be populated from data dictionary]*

---

## Summary Statistics

| File Category | Number of Files | Total Cases (Approx.) | Total Variables (Approx.) |
|---------------|----------------|----------------------|---------------------------|
| Implementation & Timeline | 1 | ~200 | ~20 |
| Teacher Attendance | 4 | ~203,000 | ~312 |
| Scorecard Evaluations | 5 | ~58,000 | ~114 |
| School Characteristics | 3 | ~6,000 | ~48 |
| Meeting Participation | 1 | ~200 | ~36 |
| Reference Data | 1 | ~3,000 | ~7 |
| **Total** | **15** | **~270,400** | **~537** |

---

## Data File Categories

### 1. Implementation and Timeline Data
- **file_1.dta**: Contains information about when and how KIAT Guru activities were implemented across schools

### 2. Teacher Attendance Data
This category includes multiple sources of attendance data:
- **Manual forms (DHG)**: Traditional paper-based attendance records
- **Scorecard indicators (FLG)**: Attendance metrics from scorecard evaluations
- **Verification records (FPKG)**: Cross-verification of attendance data
- **Camera-based records**: Automated attendance tracking using camera systems (largest dataset with ~190,000 records)

### 3. Scorecard Evaluation Data
Tracks the performance evaluation system:
- **Initial scorecards**: First-time establishment of scorecards for teachers and principals
- **Revised scorecards**: Updates after evaluation meetings
- **Monthly scores**: Aggregated monthly performance scores

### 4. School Characteristics Data
Annual snapshots of school-level information across three academic years (2015/2016, 2016/2017, 2017/2018)

### 5. Meeting Participation Data
Records of who participated in KIAT Guru program meetings

### 6. Reference Data
Crosswalk files for matching teacher IDs across different data sources

---

## How to Use This Dictionary

1. **Accessing Variable Details**: To view detailed variable descriptions for each file, visit the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary) and click on the specific file name.

2. **File Naming Convention**: 
   - Files are named with descriptive prefixes: `file_1`, `file_2_`, `file_3_`, `file_6_`, `file_7`, `file_8`
   - Suffixes indicate data type: `dhg` (manual attendance), `flg` (scorecard), `fpkg` (verification), `kiat_kamera` (camera-based), `guruawal` (initial teacher), `gururev` (revised teacher), `kepsekawal` (initial principal), `kepsekrev` (revised principal), `nilaiflg` (scores)
   - Year suffixes for school characteristics: `_2016`, `_2017`, `_2018`

3. **Updating This Document**: As you access variable details from the World Bank site, replace the `*[To be populated from data dictionary]*` placeholders with actual variable names and descriptions.

4. **Data File Format**: All files are in Stata format (.dta) and can be opened using Stata, R (with `haven` package), or Python (with `pandas.read_stata()`).

5. **Linking Data Files**: 
   - Use `file_8.dta` (Teacher ID concordance) to link teacher records across different files
   - School identifiers should be consistent across files within the same academic year
   - Attendance data can be linked using teacher IDs and dates

---

## Key Features of Process Monitoring Data

### Attendance Tracking
The dataset includes multiple methods of tracking teacher attendance:
- **Manual records**: Traditional paper-based tracking (DHG forms)
- **Camera-based**: Automated daily attendance records (largest component)
- **Verification**: Cross-checking mechanisms (FPKG)
- **Scorecard integration**: Attendance metrics incorporated into performance scorecards

### Scorecard System
The scorecard evaluation system tracks:
- Initial establishment of performance indicators
- Revisions after evaluation meetings
- Monthly aggregation of scores
- Separate tracking for teachers and school principals

### Temporal Coverage
- School characteristics: Three academic years (2015/2016, 2016/2017, 2017/2018)
- Attendance: Daily records throughout the monitoring period
- Scorecards: Multiple evaluation cycles

---

## References

- **World Bank Microdata Library**: https://microdata.worldbank.org/index.php/catalog/4342
- **Data Dictionary**: https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary
- **DOI**: https://doi.org/10.48529/y49e-tr27

---

*Last Updated: [Date to be updated when variables are populated]*

