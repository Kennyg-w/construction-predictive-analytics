# Construction Predictive Analytics

A practice project on 1,300 planned construction tasks with a combined material cost of $64.4M. It compares planned and simulated durations by risk level, then tries to forecast how long tasks will take.

> **Correction, December 2026:** earlier versions of this README reported a 60.1-day optimism bias, a forecast error of 29.79 days and a 50% improvement on a naive forecast. Those figures were wrong. The notebook still contains the original model code, and a corrected version is in progress.

## The data

The dataset holds planned values only, so the notebook simulates what happened. Each planned duration is multiplied by a risk factor (Low 1.1, Medium 1.3, High 1.6) and a random variation of up to 15% either way. Planned costs are multiplied by a random value between 0.9 and 1.3.

The results show how the method works. They are not evidence about real projects.

## Results

| Risk level | Average planned | Average simulated actual | Gap |
|---|---|---|---|
| High | 43.9 days | 69.6 days | 25.7 days |
| Medium | 43.1 days | 56.1 days | 13.0 days |
| Low | 43.5 days | 47.5 days | 4.0 days |
| **All tasks** | **43.4 days** | **54.5 days** | **11.1 days** |

The gap widens with risk because the simulation was set up that way.

## What went wrong with the forecast

The model was meant to use planned duration and planned cost. The code picked columns by position (`iloc[:, [3, 4]]`), which returned **equipment units** and cost instead.

| Method | Average error (MAE) |
|---|---|
| Original model, wrong column | 31.7 days |
| Guessing the average duration | 30.1 days |
| Using the plan unchanged | 12.2 days |
| Random Forest, correct columns | 8.7 days |
| Planned duration × a correction factor per risk level | 4.3 days |

All five were tested on the same 260 held-back tasks. The correction factors do best because they match how the data was simulated, so real records would be a much harder test.

## Schedule status

Status uses planned ÷ actual duration, labelled SPI in the notebook.

| Status | Ratio | Tasks |
|---|---|---|
| Critical | Below 0.8 | 530 |
| Stakeholder Alert | 0.8 to below 1.0 | 620 |
| Healthy | 1.0 or above | 150 |

This is a simple ratio for finished tasks. True SPI is earned value ÷ planned value at a status date.

## Other tools

I also worked through the analysis in SQLite, Excel and Power BI. Those files are not in this repository yet.

## Running it

```bash
git clone https://github.com/Kennyg-w/construction-predictive-analytics.git
cd construction-predictive-analytics
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook notebooks/exploration.ipynb
```

## Author

Kenesuo Wolowolo, MSc Data Science (Commendation), MSc Project Management, BEng Mechanical/Offshore Engineering

[LinkedIn](https://linkedin.com/in/kenwolo) · [GitHub](https://github.com/Kennyg-w)
