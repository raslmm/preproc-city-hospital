# preproc-city-hospital
Part of the Data Preprocessing and Visualisation assessment (group G9). The project turns the raw City Hospital consultation data into a clean, documented Analytic Base Table (ABT) with one row per patient, and explores it so that the next team can carry out descriptive analysis, patient segmentation and prediction.

## Contents
| Path | What it is |
|---|---|
| `notebooks/G9.ipynb` | The single notebook: Part A cleaning, Part B ABT and data dictionary, Part C ten visualisations with interpretations |
| `data/ABT_city_hospital.csv` | The ABT: 500 patients × 40 features, no missing values |
| `data/data_dictionary_city_hospital.csv` | Name, family, definition, calculation and type of every ABT feature |
| `data/data_quality_log_city_hospital.csv` | Every cleaning action with the number of visits and patients affected |
| `figures/` | All figures as PNG, for the report and slides |
| `data/Project Data.xlsx` | Raw data (never modified) |

## Running
Requires Python 3 with `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy` and `openpyxl`.

For submission, put `G9.ipynb` and `Project_Data.xlsx` in the same folder and run all cells. The notebook also finds the data at `../data/Project Data.xlsx` (this repository's layout). The CSV outputs go to `data/` and the figures to `figures/` in the main directory: the repository root here, or the notebook's folder in the submission layout.
