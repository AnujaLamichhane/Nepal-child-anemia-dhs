# Benchmarks: official anemia numbers for children (NDHS 2022)

Purpose: when I load the real data, my numbers must be close to these. If they are not, I made a mistake (or I forgot the survey weights).

**Source:** Ministry of Health and Population, Nepal; New ERA; and ICF. 2022. *Nepal Demographic and Health Survey 2022: Key Indicators Report.* Table 14, "Prevalence of anemia in children", pages 37-38.
Link: https://www.dhsprogram.com/pubs/pdf/PR142/PR142.pdf

---

## 1. Definition used by the report

- **Children covered:** age 6-59 months (NOT 0-59). Blood tests were done only for this age range.
- **Anemia levels (hemoglobin in g/dl):**
  - Any anemia: below 11.0
  - Mild: 10.0 to 10.9
  - Moderate: 7.0 to 9.9
  - Severe: below 7.0
  - Not anemic: 11.0 or more
- **Altitude adjustment:** hemoglobin is adjusted for altitude in enumeration areas above 1,000 meters, using CDC formulas, with WHO cutoffs.
- **Device:** HemoCue 201+, finger prick (heel prick for ages 6-11 months).
- **Who is in the table:** children who stayed in the household the night before the interview and who were tested.
- **Numbers are weighted.** Percentages in the table use survey weights. A plain average of the raw data will NOT match exactly.
- **Eligible and tested:** the text says 2,504 children age 6-59 months were eligible for testing, and 96% were tested.
- **Table total (weighted number of children):** 2,344.

## 2. The headline numbers

| Measure | Value |
|---|---|
| Any anemia (all children 6-59 months) | **43.4%** |
| Mild | 24.7% |
| Moderate | 18.2% |
| Severe | 0.5% |

Trend over time (from the report text): 48% in 2006, 53% in 2016, 43% in 2022. The trend is not steadily downward.

## 3. Full Table 14 (copied from the PDF)

Columns: Any (<11.0), Mild (10.0-10.9), Moderate (7.0-9.9), Severe (<7.0), number of children (weighted).

### Age in months

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| 6-11 | 70.0 | 30.8 | 38.5 | 0.7 | 214 |
| 12-23 | 63.9 | 32.1 | 30.6 | 1.2 | 493 |
| 24-35 | 43.1 | 24.5 | 18.1 | 0.4 | 573 |
| 36-47 | 31.2 | 20.7 | 10.4 | 0.2 | 540 |
| 48-59 | 26.0 | 19.5 | 6.5 | 0.0 | 524 |
| 6-23 | 65.7 | 31.7 | 33.0 | 1.0 | 707 |
| 24-59 | 33.7 | 21.6 | 11.8 | 0.2 | 1,637 |

### Sex

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Male | 43.9 | 26.2 | 17.3 | 0.4 | 1,206 |
| Female | 42.7 | 23.1 | 19.2 | 0.5 | 1,138 |

### Residence

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Urban | 43.7 | 24.3 | 18.9 | 0.5 | 1,507 |
| Rural | 42.7 | 25.4 | 17.0 | 0.4 | 837 |

### Ecological zone

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Mountain | 43.2 | 24.1 | 18.4 | 0.7 | 131 |
| Hill | 33.8 | 20.1 | 13.3 | 0.4 | 826 |
| Terai | 49.1 | 27.4 | 21.2 | 0.5 | 1,387 |

### Province (with urban and rural inside each)

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Province 1 | 33.9 | 19.9 | 14.0 | 0.0 | 422 |
| - Urban | 33.2 | 18.9 | 14.3 | 0.0 | 261 |
| - Rural | 35.1 | 21.7 | 13.5 | 0.0 | 161 |
| Madhesh | 50.6 | 28.0 | 21.9 | 0.6 | 619 |
| - Urban | 50.5 | 27.9 | 21.9 | 0.7 | 463 |
| - Rural | 50.8 | 28.4 | 22.0 | 0.4 | 156 |
| Bagmati | 42.5 | 23.8 | 18.6 | 0.0 | 359 |
| - Urban | 44.4 | 25.1 | 19.3 | 0.0 | 268 |
| - Rural | 36.8 | 20.1 | 16.8 | 0.0 | 92 |
| Gandaki | 30.7 | 19.6 | 11.1 | 0.0 | 168 |
| - Urban | 25.9 | 16.3 | 9.6 | 0.0 | 104 |
| - Rural | 38.5 | 25.1 | 13.4 | 0.0 | 64 |
| Lumbini | 48.9 | 27.7 | 20.4 | 0.8 | 392 |
| - Urban | 49.8 | 25.3 | 23.4 | 1.0 | 198 |
| - Rural | 48.0 | 30.2 | 17.3 | 0.5 | 194 |
| Karnali | 39.8 | 25.0 | 14.5 | 0.3 | 179 |
| - Urban | 38.3 | 26.5 | 11.8 | 0.0 | 87 |
| - Rural | 41.2 | 23.6 | 17.1 | 0.5 | 93 |
| Sudurpashchim | 45.4 | 23.7 | 20.2 | 1.6 | 204 |
| - Urban | 47.9 | 23.6 | 22.4 | 1.9 | 126 |
| - Rural | 41.4 | 23.7 | 16.5 | 1.1 | 78 |

### Wealth quintile

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Lowest | 41.7 | 22.6 | 18.4 | 0.8 | 574 |
| Second | 45.5 | 24.3 | 21.2 | 0.0 | 513 |
| Middle | 45.9 | 29.8 | 15.9 | 0.2 | 485 |
| Fourth | 49.2 | 29.2 | 19.0 | 1.0 | 424 |
| Highest | 32.3 | 15.9 | 16.0 | 0.3 | 349 |

### Total

| Group | Any | Mild | Moderate | Severe | N |
|---|---|---|---|---|---|
| Total | 43.4 | 24.7 | 18.2 | 0.5 | 2,344 |

---

## 4. What these numbers already tell me (before any model)

- **Age is the strongest pattern.** Anemia falls from 70.0% at 6-11 months to 26.0% at 48-59 months. A model will probably learn "younger child = higher risk" first.
- **Sex and urban/rural show almost no difference** (43.9 vs 42.7, and 43.7 vs 42.7). These columns will probably add little.
- **Province and zone differ a lot.** Madhesh (50.6%) and Terai (49.1%) are high. Gandaki (30.7%) and Hill (33.8%) are low.
- **Wealth is not a clean straight line.** The highest quintile is lowest (32.3%) but the lowest quintile (41.7%) is not the worst. I must not assume "poorer = more anemia" without checking.
- **Some groups are small.** Gandaki rural has 64 children and Bagmati rural has 92. Shares from groups this small are shaky.
- **A lazy guess is hard to beat on accuracy.** About 43% are anemic, so "always say not anemic" is right about 57% of the time. My model must be compared with this, and judged with recall and precision, not accuracy alone.
- **A weak result is still a result.** If my model barely beats the lazy guess, I report that honestly.

## 5. Checks to run when the real file loads

- [ ] Keep only children age 6-59 months with a valid hemoglobin value.
- [ ] Count them. Is the unweighted number close to the 2,344 weighted? (They will not be identical.)
- [ ] Compute the anemia share **with** survey weights. Is it near 43.4%?
- [ ] Compute it **without** weights. How different is it? Write the difference here: ____
- [ ] Compare age-group shares to the table above.
- [ ] Compare province shares to the table above.

## 6. Verification log 

"Numbers checked against the PDF on 6 December 2026."

## 7. In my own words 

- What does "anemic" mean in this report (hemoglobin cutoff)?

  -the child's hemoglobin is below 11.0 g/dl. Hemoglobin is the part of the blood that carries oxygen. Low hemoglobin means anemia.

- Why does altitude matter for hemoglobin?

  -In high places there is less oxygen in the air, so the body makes more hemoglobin.
  A child in the mountains could look healthy with a number that would be low in Pokhara or the Terai.
  So the survey adjusts the hemoglobin number for altitude before applying the cutoff. Only the adjusted value (HW56) should be used.

- Why are the percentages "weighted", and why does this matter for my project?

  -The survey did not pick the same share of children from every area. Some areas had more children chosen than their real share of Nepal.
  The weight tells how many Nepali children each surveyed child stands for.
  Without weights, the average describes the sample, not Nepal.
