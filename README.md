# Future of Cinema vs OTT 🎬

**A marketing research and consumer behaviour analytics project** exploring stated preferences for theatrical releases, standard OTT releases and premium video-on-demand (PVOD).

## Business question
How do consumers in the survey choose between cinema, OTT and same-day premium OTT for a hypothetical blockbuster, and what does this suggest for release-window and pricing experiments?

## Quick snapshot
- Survey responses: **88**
- Cinema choice: **40 (45.5%)**
- Standard OTT choice: **34 (38.6%)**
- PVOD choice: **7 (8.0%)**
- Other / unspecified: **7 (8.0%)**

These are sample descriptions, not population estimates. The sample is concentrated among respondents aged 15–24 and students.

## Repository structure
```text
Future_of_Cinema_vs_OTT/
├── data/
│   ├── raw/                 # place the original questionnaire export here
│   └── processed/           # supplied cleaned export + analysis-ready copy
├── notebooks/               # run in numerical order
├── outputs/
│   ├── figures/
│   └── tables/
├── reports/
├── presentation/
├── requirements.txt
└── README.md
```

## Notebook sequence
1. `00_Project_Setup_and_Data_Audit.ipynb` — project framing, data profile and quality checks.
2. `01_Exploratory_Data_Analysis.ipynb` — audience profile, channel choice, segments and attitudes.
3. `02_Statistical_Analysis_and_Robustness.ipynb` — association diagnostics, Spearman correlations and assumptions.
4. `03_Marketing_Insights_and_Recommendations.ipynb` — commercial implications, experiments and KPIs.

## Run locally
```bash
pip install -r requirements.txt
jupyter lab
```
Open this directory as the project root and run notebooks in order. Data paths are relative to the notebook directory.

## Key caveats
- Convenience survey sample, not a representative national sample.
- Surveyed stated preference is not observed purchasing behaviour.
- Sparse cross-tab cells make ordinary chi-square p-values unreliable; see the diagnostics notebook.
- One ambiguous OTT-user response is preserved separately.
- The pre-existing numeric OTT-hours mapping missed the actual `Less than 1 hour` label; analysis uses categorical hours.
- Likert item missing values are not imputed. Pairwise sample sizes are reported for correlations.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook.

## Author
Radha Teli | Marketing Research & Business Analytics Portfolio
