# Rice Crop Classification using Sentinel-1 SAR

Classifies GPS locations in Vietnam (2020) as rice or non-rice
using Sentinel-1 SAR satellite data and machine learning.

## Key Results

*This is an initial implementation. Further improvements using
extended time series and additional band combinations are
identified as next steps.*

| Model | Metric | Score |
|-------|--------|-------|
| Logistic Regression (baseline) | F1 | 0.67 |
| Random Forest (improved) | Accuracy | 89.44% |

![alt text](results/confusion_matrix.png)

*Random Forest — out-of-sample results on Vietnam rice crop dataset*



![alt text](results/ROC.png)
*AUC: 0.95*

## How it Works

1. Fetch VV/VH radar band values from Sentinel-1 via Sentinel Hub API
2. Engineer features: RVI, texture statistics, spatial window aggregation
3. Train and evaluate models (Logistic Regression → Random Forest)

## Tech Stack

- **Satellite data**: Sentinel-1 SAR (VV, VH bands) via `sentinelhub`
- **ML**: scikit-learn (Logistic Regression, Random Forest)
- **Data**: pandas, numpy
- **Visualization**: matplotlib, seaborn

## Project Structure
```
├── Starting Notebook - Sentinel Hub.ipynb  # main notebook
├── Crop_Location_Data.csv                  # GPS + label data
└── results/                                  # result plots
```

## How to Run

1. Add your Sentinel Hub credentials in the notebook config cell:
```python
   config.sh_client_id = "YOUR_CLIENT_ID"
   config.sh_client_secret = "YOUR_CLIENT_SECRET"
```
2. Run cells in order — data loading → feature extraction → training
3. Results and plots are generated inline

## Data Source

EY Open Data Challenge 2023 — rice crop identification task (Vietnam, 2020)

## Credentials Note

A free Sentinel Hub account is required.
Get OAuth credentials from the
[Copernicus Dashboard](https://shapps.dataspace.copernicus.eu/dashboard/).
Never commit real credentials to version control.