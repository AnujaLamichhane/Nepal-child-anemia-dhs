# Anemia in Children in Nepal: Risk Factors and Prediction (NDHS 2022)

**Status: work in progress.** The setup and reference numbers are done. The data analysis and models are not done yet. No results are reported here yet.

## The question

Using the Nepal Demographic and Health Survey 2022 (NDHS 2022):

1. Which background factors (child's age, sex, mother's education, household wealth, province, urban or rural) are linked with anemia in children?
2. How well can a simple model sort children into higher and lower risk of anemia, using only these survey answers?

This is a learning and research project. It is **not** a medical tool and it cannot diagnose any child. Only a blood test can do that.

## Data

- Source: The DHS Program, Nepal Standard DHS 2022, Children's Recode (`NPKR82DT`, Stata format).
- Children covered: age 6 to 59 months with a hemoglobin measurement. Blood tests were not done for younger children.
- Anemia definition used by the official report: altitude-adjusted hemoglobin below 11.0 g/dl.
- **The data files are not in this repository.** The DHS terms do not allow sharing them. You can request them for free at https://dhsprogram.com/data/ (registration and approval needed).

## What is in this repository

- `reports/benchmarks.md`: the official anemia numbers from Table 14 of the NDHS 2022 Key Indicators Report. I will compare my own results with these.
- `reports/data_dictionary.md`: the variables I plan to use, and how I check them.
- `notebooks/`: Jupyter notebooks (practice and, later, the analysis).

## Plan

- [x] Request DHS data access
- [x] Set up tools, benchmark numbers and data dictionary
- [ ] Load the real data and compare with the official numbers
- [ ] Clean the data and handle missing values
- [ ] Describe anemia by group, using survey weights
- [ ] Train a baseline model and one stronger model, with a fair train and test split
- [ ] Evaluate honestly (recall, precision, comparison with a simple baseline)
- [ ] Write a short report with the limits of the data and the model

## Known limits (already clear before any model)

- The data is a survey from 2022, taken at one point in time. It shows links, not causes.
- Not every child has a blood test, so the analysis covers only part of the sample.
- Some groups (for example rural Gandaki) have few children, so their numbers are unstable.
- Survey weights are needed for statements about all of Nepal.

## How to set up

```
python -m venv venv
venv\Scripts\activate
pip install numpy pandas scikit-learn matplotlib jupyter
jupyter notebook
```

Put the downloaded `.dta` file in a folder called `data/` (it is ignored by Git).

## Reference

Ministry of Health and Population, Nepal; New ERA; and ICF. 2022. *Nepal Demographic and Health Survey 2022: Key Indicators Report.* Kathmandu, Nepal: Ministry of Health and Population, Nepal.

## Author

Anuja Lamichhane, computer engineering graduate, Pokhara, Nepal.
