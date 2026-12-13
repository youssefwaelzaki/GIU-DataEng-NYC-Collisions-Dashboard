# CrashScope NYC

**Clean, merge and explore New York City's motor vehicle collision data.**

CrashScope NYC takes the raw NYC Open Data *Motor Vehicle Collisions* datasets (crashes and persons), cleans and integrates them, and turns them into an interactive Plotly Dash dashboard.

## What it does

- Loads and explores the crashes and persons datasets
- Cleans missing values, handles outliers and standardizes formats
- Merges crashes with the people involved, then cleans the merged data
- Exports analysis-ready CSVs
- Explores the data with Plotly charts in a Dash dashboard

## Notebooks

| Notebook | Purpose |
|---|---|
| `DE_Project_Milestone_1_Final.ipynb` | Full pipeline: load, clean, merge, export |
| `DE_Project_Milestone1_(Data_Cleaning).ipynb` | Data cleaning |
| `data_integration.ipynb`, `Data_Integ.ipynb` | Merging crashes with persons |
| `exploratory_data_analysis.ipynb` | Exploratory analysis |
| `dashboard_visualizations.ipynb` | Dash dashboard |

## Setup

```bash
conda create -n crashscope python=3.10
conda activate crashscope
pip install pandas numpy matplotlib seaborn plotly dash dash-bootstrap-components pyngrok ipykernel
python -m ipykernel install --user --name=crashscope --display-name "Python (crashscope)"
```

Download the *Motor Vehicle Collisions - Crashes* and *Motor Vehicle Collisions - Person* CSVs from NYC Open Data into the project folder.

## Running

1. Run `DE_Project_Milestone_1_Final.ipynb` top to bottom. It produces `Cleaned_Crashes.csv`, `Merged_Crashes_Persons.csv` and `Cleaned_Merged_Crashes_Persons.csv`.
2. Run `dashboard_visualizations.ipynb` and open the dashboard at http://127.0.0.1:8050.

## Troubleshooting

- If Colab runs out of memory, run the notebooks locally with Anaconda.
- If dashboard options are empty, make sure it reads the cleaned merged CSV.
- For ngrok errors, set your ngrok token again.

## Team

Built by Youssef (Joe), Hefny, Mado, Nour and Ahmed.
