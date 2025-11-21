Data Engineering Project – README
NYC Motor Vehicle Collisions Analysis & Dashboard

1. Project Overview
This project analyzes the NYC Motor Vehicle Collisions dataset from NYC Open Data. 
The goal is to clean, preprocess, integrate, analyze, and visualize the data through a Dash dashboard.

2. Project Structure
/Data Eng Project/
├── DE_Project_Milestone1.ipynb
├── dashboard_app.py
├── Motor_Vehicle_Collisions_-_Crashes_20251106.csv
├── Motor_Vehicle_Collisions_-_Person_20251106.csv
├── Cleaned_Crashes.csv
├── Merged_Crashes_Persons.csv
├── Cleaned_Merged_Crashes_Persons.csv
└── README.txt

3. Environment Setup (Anaconda Recommended)
conda create -n data_eng_proj python=3.10
conda activate data_eng_proj
pip install pandas numpy matplotlib seaborn plotly dash dash-bootstrap-components pyngrok ipykernel
python -m ipykernel install --user --name=data_eng_proj --display-name "Python (data_eng_proj)"

4. Running the Notebook
Run DE_Project_Milestone1.ipynb sequentially to:
- Load datasets
- Explore data
- Clean missing values
- Handle outliers
- Standardize formats
- Merge datasets
- Run post-integration cleaning
- Export cleaned datasets

5. Generated Outputs
Cleaned_Crashes.csv
Merged_Crashes_Persons.csv
Cleaned_Merged_Crashes_Persons.csv

6. Running the Dashboard
cd "C:\Users\youss\Desktop\Youssef\Data Eng\Project"
conda activate data_eng_proj
python dashboard_app.py
Open browser at:
http://127.0.0.1:8050

8. Troubleshooting
- If Colab crashes, use Anaconda locally.
- If dashboard options are empty, ensure cleaned merged CSV is used.
- For ngrok errors, reconfigure your token.

9. Team Responsibilities
├── data_loading_and_cleaning.ipynb          ← Person 1 (hefny)
├── data_integration.ipynb                   ← Person 2 (Mado & Nour)
├── exploratory_data_analysis.ipynb          ← Person 3 (Joe)
├── dashboard_visualizations.ipynb           ← Person 4 (Ahmed)
├── final_report.README                      ← Person 5 (Joe)

