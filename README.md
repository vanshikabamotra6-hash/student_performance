# Student Performance Factors — Project

## Files
- `analysis.ipynb` — full EDA notebook (cleaning, univariate, bivariate, categorical, plotly visuals, insights)
- `app.py` — Streamlit dashboard
- `cleaned_student_performance.csv` — cleaned dataset (produced by the notebook; already generated once here so the dashboard works out of the box)
- `requirements.txt` — dependencies

## How to run

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the notebook first (top to bottom) — this regenerates `cleaned_student_performance.csv`:
   ```
   jupyter notebook analysis.ipynb
   ```

3. Launch the dashboard:
   ```
   streamlit run app.py
   ```

## Notebook structure
1. Imports
2. Load & inspect data (`head`, `isna`, `describe`) — already in your original notebook
3. Data cleaning (missing values, duplicates, outlier capping)
4. Univariate analysis
5. Correlation & bivariate analysis
6. Categorical feature analysis
7. Interactive Plotly visuals
8. Key insights summary

## Dashboard features
- Sidebar filters: Parental Involvement, Motivation Level, School Type, Gender, Hours Studied range, Attendance range
- KPI cards: student count, avg exam score, avg hours studied, avg attendance
- Tabs: Overview (distributions), Correlations (scatter + heatmap), Categorical Factors (dropdown-driven comparison), Raw Data (with CSV download)
