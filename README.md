# Task 2: Prescribing Indicator Report

Basic clinic-level prescribing analysis completed manually in Google Sheets using encounter, prescription line, and drug dictionary exports (Torodo Healthcare Pharmacy Data Analytics - Task 2).

![Antibiotic Visits (%) by Clinic](antibiotic_visits_by_clinic.png)

## Summary Table (CL01-CL08)

| clinic_code | visits | medicine_lines | medicines_per_visit | antibiotic_visits | pct_antibiotic_visits |
| :--- | ---: | ---: | ---: | ---: | ---: |
| CL01 | 342 | 856 | 2.50 | 77 | 22.5 |
| CL02 | 292 | 695 | 2.38 | 55 | 18.8 |
| CL03 | 312 | 751 | 2.41 | 63 | 20.2 |
| CL04 | 262 | 643 | 2.45 | 44 | 16.8 |
| CL05 | 332 | 797 | 2.40 | 147 | 44.3 |
| CL06 | 282 | 678 | 2.40 | 56 | 19.9 |
| CL07 | 301 | 971 | 3.23 | 64 | 21.3 |
| CL08 | 251 | 600 | 2.39 | 58 | 23.1 |

- **Not found lines (`is_antibiotic = "not found"`):** 817 (excluded from the antibiotic flag)
- **Duplicates removed:** 18 exact duplicate rows from `encounters.csv` (2,404 raw -> 2,386 unique rows, including 12 training/test rows outside CL01-CL08)

## Key Observations & Questions

Across the eight clinics (CL01-CL08), there were 2,374 unique visits and 5,991 prescription lines after deduplication (from 6,026 total prescription lines). Two clinics stand out clearly:

- **CL05** recorded antibiotic prescriptions in **44.3% of visits** (147 of 332), compared with **16.8% (CL04) to 23.1% (CL08)** across the other seven clinics.
- **CL07** averaged **3.23 medicines per visit** (971 lines across 301 visits), compared with **2.38 to 2.50** across the other seven clinics.

**Questions to explore next:**
1. **For CL05:** Has there been a higher share of acute bacterial infections or seasonal illness during this period, or are follow-up and documentation workflows different from the other clinics?
2. **For CL07:** Are more patients presenting with multiple conditions, or are supportive items (supplements, tests, or advice) being recorded as separate prescription lines?

## Files Included

- `Task 2_ Prescribing Indicator Report.xlsx` — Full Google Sheets export containing all four tabs (`encounters`, `prescription_lines`, `drug_dictionary`, `summary`), formulas, and chart
- `antibiotic_visits_by_clinic.png` — Bar chart image comparing antibiotic visit percentages across clinics
- `Antibiotic Visits (%) by Clinic.pdf` — PDF copy of the chart

## Tools & Methods Used

- Google Sheets (`Remove duplicates`, `REGEXMATCH`/`REGEXEXTRACT`, `IFERROR`/`INDEX`/`FILTER`, `VLOOKUP`, `COUNTIF`, `COUNTUNIQUEIFS`, `ROUND`)

*Note: All data and clinic names in this repository are fictional and synthetic, created for Torodo.*
