# SpaceX Falcon 9 First-Stage Landing Prediction

Predicting whether a Falcon 9 first stage will land successfully, using public SpaceX launch data.

![Launch outcomes at KSC LC-39A](images/launch_markers.png)

## The problem

SpaceX advertises Falcon 9 launches at about **$62M**, while other providers charge **$165M+**. Most of the saving comes from reusing the first stage. If we can predict whether the first stage will land, we can estimate the cost of a launch. That estimate helps a competitor bidding against SpaceX.

**Question:** given a launch's payload mass, orbit, launch site, flight number and booster version, will the first stage land?

## Results

| Model | Validation accuracy (10-fold CV) | Test accuracy |
|---|---|---|
| Logistic Regression | 84.6% | 83.3% |
| SVM | 84.8% | 83.3% |
| **Decision Tree** | **87.7%** | 83.3% |
| KNN | 84.8% | 83.3% |

The **Decision Tree** had the best validation accuracy. All four models scored the same on the test set, 15 of 18 correct, and produced the same confusion matrix. Every mistake was a false positive, meaning the model predicted a landing that didn't happen. With only 18 test rows, one prediction moves accuracy by 5.6 points, so the test set can't separate the models.

**Key findings**
- **Experience matters most.** The landing success rate went from 0% in 2010–2013 to 90% in 2019, and later flights succeed more often at every site and orbit.
- **KSC LC-39A is the best site.** 10 of its 13 launches landed (76.9%).
- **Orbit:** SSO had 5 launches and no failures. GTO is the hardest common orbit, with 52% across 27 launches.
- **Booster version:** FT boosters landed 67% of the time, while v1.0 and v1.1 boosters rarely landed. Payloads of 2,000–4,000 kg have the highest success rate.
- **Launch site location:** sites sit right on the coast (CCAFS SLC-40 is 0.86 km from the shoreline) and more than 20 km from railways, highways and cities.

## Approach

| # | Stage | File | What it does |
|---|---|---|---|
| 0 | Data collection (API) | [00-spacex-data-collection-api.ipynb](00-spacex-data-collection-api.ipynb) | Pulls launch data from the SpaceX REST API, looks up booster, site and payload details, keeps 90 Falcon 9 launches |
| 1 | Web scraping | [01-spacex-data-collection-web-scraping.ipynb](01-spacex-data-collection-web-scraping.ipynb) | Scrapes Wikipedia's Falcon 9 launch tables with BeautifulSoup |
| 2 | Data wrangling | [02-spacex-data-wrangling.ipynb](02-spacex-data-wrangling.ipynb) | Handles missing values and turns landing outcomes into a 0/1 `Class` label |
| 3 | EDA with SQL | [03-spacex-eda-sql-querying.ipynb](03-spacex-eda-sql-querying.ipynb) | Runs 10 SQLite queries on sites, payloads, boosters and outcomes |
| 4 | EDA with charts | [04-spacex-eda-charts.ipynb](04-spacex-eda-charts.ipynb) | Plots features against outcome and one-hot encodes them into 83 features |
| 5 | Geospatial analysis | [05-spacex-visual-analysis-folium.ipynb](05-spacex-visual-analysis-folium.ipynb) | Builds Folium maps of launch sites, outcomes and distances to nearby features |
| 6 | Dashboard | [06-spacex-dash-app.py](06-spacex-dash-app.py) | Plotly Dash app with success-by-site pie charts and a payload-vs-outcome scatter plot |
| 7 | Predictive modelling | [07-spacex-predictive-analysis.ipynb](07-spacex-predictive-analysis.ipynb) | Standardises the data, splits it 80/20 and tunes 4 classifiers with GridSearchCV |

> GitHub doesn't render the interactive Folium and Plotly outputs. Open the notebooks in [nbviewer](https://nbviewer.org/) or see the screenshots in [`images/`](images/).

<p align="center">
  <img src="images/pie_chart_all.png" width="48%" alt="Successful launches by site">
  <img src="images/highway_railway_city_distances.png" width="48%" alt="CCAFS SLC-40 proximities">
</p>

## Limitations

- The dataset is small: 90 launches, with only 18 in the test set, so test accuracy is noisy.
- The data stops in November 2020, so it doesn't cover newer Falcon 9 launches.
- The API data comes from IBM's static snapshot of the SpaceX API rather than a live call.

## Tech stack

Python · pandas · NumPy · requests · BeautifulSoup · SQLite · Matplotlib · Seaborn · Folium · Plotly Dash · scikit-learn

## Run it locally

```bash
git clone https://github.com/MazenHassanDev/falcon_9_ibm.git
cd falcon_9_ibm
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install pandas numpy requests beautifulsoup4 matplotlib seaborn folium dash plotly scikit-learn jupyter

jupyter lab                     # open the notebooks in order (00 → 07)
python 06-spacex-dash-app.py    # dashboard at http://127.0.0.1:8050
```

## Repo structure

```
├── 00–07 notebooks / dash app   # numbered in pipeline order
├── data/          # raw, cleaned and feature datasets (CSV) + SQLite database
├── images/        # Folium and Dash screenshots
├── presentation/  # final capstone slides (PDF)
└── README.md
```

---

Made by **Mazen Hassan** · [GitHub](https://github.com/MazenHassanDev)
