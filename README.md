```markdown
# Metrocare Hospital Data Analysis
This project combines Metrocare hospital visit data, maps patient gender codes to readable descriptions, answers the technical and business questions, and exports the analysis results to Excel and PNG image files.

## Project structure
```text
data/
  HospitalER-Part1.csv
  HospitalER-Part2.csv
  Mapping_Table_Hospital.xlsx
  output_v1/
notebooks/
  Metrocare.ipynb
README.md
```

The two CSV files are semicolon-delimited. The Excel mapping table provides the `patient_gender_description` values, joined on the `patient_gender` field.

## Requirements
- Python 3.14 or newer
- [uv](https://docs.astral.sh/uv/)

The project dependencies are declared in `pyproject.toml`.

## Setup
From the project root:
```powershell
uv sync
```
Raw data files are already placed inside the `data/` folder locally. No extra download script is needed.

## Run the analysis
Open and run all cells in the Jupyter notebook:
`notebooks/Metrocare.ipynb`

The notebook follows these steps:
1. Load both hospital CSV files and the gender mapping workbook.
2. Concatenate the two sets of visit records.
3. Merge with the mapping table to add readable gender labels.
4. Perform data quality checks for missing values and duplicate rows.
5. Calculate all technical and business metrics.
6. Generate bar charts and export analysis tables.

Remember to select the project's `.venv` as the notebook Python kernel.
```powershell
code .
```

## Generated outputs
The analysis writes output files into `data/output_v1/`:

| File | Contents |
| --- | --- |
| `hospital_final.xlsx` | Clean combined visit data with gender descriptions |
| `hospital_analysis.xlsx` | Dataset shapes, descriptive statistics, technical and business answer table |
| `visits_per_gender.png` | Bar chart: number of visits grouped by gender |
| `visits_per_department.png` | Bar chart: number of visits for all referral departments |

## Analysis questions
The notebook answers technical questions for the data team: dataset dimensions, column names, first 5 rows, last 5 rows and statistical summaries.
It also answers operational business questions: total hospital visits, visits per gender, referral department distribution, average satisfaction score and average waiting time.
```
