# Data dictionary: Nepal DHS 2022, Children's Recode (NPKR82DT)

**Status:** all variable names below are checked. I checked them against the public Nepal DHS 2022 data dictionary on the World Bank Microdata Library (https://microdata.worldbank.org/catalog/5910/data-dictionary). What is still open: the exact code numbers and labels. Those can only be read from the real file after DHS approval. Each row says how to check them.

**File:** `NPKR82DT.ZIP` (Stata .dta), Children's Recode. One row = one child born in the 5 years before the survey, to an interviewed woman. Save it in `E:\anemia-dhs\data`. Never upload it to GitHub.

**Note on names:** the public dictionary lists the data in many small files (for example REC44 for child measurements, REC01 for basic woman data). The Children's Recode you will download puts them together in one file, with the same column names.

---

## 1. Outcome and filters

| What | Column name | Plain meaning | Source file in public dictionary | How I confirm the codes on the real file |
|---|---|---|---|---|
| Child's age in months | HW1 | age of the child in months | REC44 | print the minimum and maximum |
| Hemoglobin, adjusted for altitude | HW56 | hemoglobin in g/dl with 1 implied decimal. A value of 105 is likely 10.5 | REC44 | print 10 values and the min and max. Decide the unit from what I see |
| Anemia level | HW57 | anemia category from the adjusted hemoglobin | REC44 | print value counts and match them with the report's categories (severe, moderate, mild, not anemic) |
| Result of hemoglobin measurement | HW55 | says if the test was done, and if not, why | REC44 | print value counts. Find which codes mean "measured" |
| Hemoglobin, not adjusted | HW53 | raw hemoglobin before the altitude adjustment | REC44 | compare with HW56 for a few children from high places. Not used as the outcome |

**Rules for the outcome (from the official report, see benchmarks.md):**
- Keep only children age 6 to 59 months with a valid hemoglobin value.
- Anemic = adjusted hemoglobin below 11.0 g/dl.
- Plan: build my own 0/1 column `anemic` from HW56 and check it against HW57.
- The values 997 and 9999 style codes in other DHS files mean "inconsistent" or "missing". Look for similar codes in this file and turn them into blanks before any calculation.

## 2. Clues (inputs) planned for the model

| What | Column name | Plain meaning | Source file in public dictionary | How I confirm the codes on the real file |
|---|---|---|---|---|
| Child's sex | B4 | male or female | REC21 | print value counts |
| Mother's education | V106 | highest level of education attended | REC11 | print value counts and read the labels |
| Household wealth quintile | V190 | wealth group from lowest to highest | REC11 | print value counts. Confirm which end is the poorest |
| Urban or rural | V025 | type of place of residence | REC01 | print value counts |
| Province | V024 | province of residence | REC01 | print value counts. Confirm the 7 labels match the 7 provinces |

Optional, to add only after the first model works. Each needs its name checked on the World Bank page first:
- Ecological zone (mountain, hill, terai)
- Birth order, mother's age
- Anything about the child's own nutrition or health (for example stunting). These may be partly the same story as anemia, not an independent clue. I will decide on purpose and write my reason.

## 3. Survey design columns (needed for correct statements about Nepal)

| What | Column name | Plain meaning | Source file in public dictionary | How I confirm on the real file |
|---|---|---|---|---|
| Sample weight | V005 | woman's individual sample weight, 6 decimals | REC01 | divide by 1,000,000. Check the average weight is close to 1 |
| Cluster number | V001 | cluster number | REC01 | print the number of different clusters. The survey had 476 |
| Primary sampling unit | V021 | primary sampling unit | REC01 | compare with V001 |
| Stratum | V022 | sample strata for sampling errors | REC01 | print the number of different strata. The report says 14 strata were made |
| Cluster altitude | V040 | altitude of the cluster in meters | REC01 | optional. Hemoglobin is already adjusted for altitude |
| Household selected for hemoglobin | V042 | says if the household was in the blood test group | REC01 | print value counts. Use it to understand who has a test |

Why weights matter: the report says the sample is not self-weighting, so weights are needed for statements about all of Nepal.

## 4. Things to check when the file first loads

- [ ] Number of rows in the file. (Expected from the public dictionary: 5,205 children in the child measurement file.)
- [ ] Number of children age 6 to 59 months with a valid hemoglobin value. Compare with the report (2,344 weighted).
- [ ] How many hemoglobin values are missing, and why (not tested, refused, not present).
- [ ] Which codes in each clue column mean "don't know" or "missing". Turn them into blanks.
- [ ] Value labels: how pandas shows them for this file.
- [ ] Weighted anemia share. Is it near 43.4%? See benchmarks.md.

## 5. Decisions I must write in my own words before modelling

- Which clues will I use, and why these?
- How will I handle missing values?
- How will I split the data into learning and test groups? (Children from the same cluster are alike. Think about that.)
- How will I judge the model? Not accuracy alone.
