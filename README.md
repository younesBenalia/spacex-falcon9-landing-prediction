# SpaceX Falcon 9 First-Stage Landing Prediction

An end-to-end data science project predicting whether the SpaceX Falcon 9 first stage will land successfully, covering data collection, SQL and geospatial exploratory analysis, an interactive Plotly Dash dashboard, and cross-validated machine learning models.

## Project Overview

Reusing the first-stage booster significantly reduces rocket launch costs. This project builds a complete pipeline to gather historical SpaceX launch data, uncover factors that drive landing success (payload mass, orbit type, launch site, and booster version), and train classifiers to predict landing outcomes.

## Repository Structure

| File | Description |
| --- | --- |
| `jupyter-labs-spacex-data-collection-api.ipynb` | Collects historical SpaceX launch records via REST API. |
| `jupyter-labs-webscraping.ipynb` | Scrapes supplementary Falcon 9 launch records from the web. |
| `labs-jupyter-spacex-Data wrangling.ipynb` | Cleans, formats, and prepares target labels for modeling. |
| `jupyter-labs-eda-dataviz.ipynb` | Exploratory data analysis and visual feature comparisons. |
| `jupyter-labs-eda-sql-coursera_sqllite.ipynb` | SQL-based exploratory analysis using SQLite. |
| `lab_jupyter_launch_site_location.ipynb` | Interactive geospatial maps (Folium) analyzing launch sites, marker clusters, and proximity to coastlines/cities. |
| `spacex_dash_app.py` | Interactive Plotly Dash web dashboard for exploring launch outcomes and payload mass correlations. |
| `SpaceX_Machine_Learning_Prediction_Part_5.jupyterlite.ipynb` | Trains, tunes, and evaluates 4 classifiers using 10-fold `GridSearchCV`. |

## Key Components

- **Data Collection & Wrangling:** Combined REST API calls and web scraping to construct a clean, analysis-ready launch dataset.
- **SQL & Visual EDA:** Queried launch records with SQLite and visualized success rates across payload mass, orbits, and launch sites.
- **Geospatial Analysis:** Built interactive **Folium** maps using `MarkerCluster` and `DivIcon` to visualize launch outcomes and measure distances to nearby coastlines and cities.
- **Interactive Dashboard:** Developed a **Plotly Dash** app featuring:
  - A launch-site dropdown (`ALL` or individual sites) updating a success/failure pie chart.
  - A payload mass range slider (`0`–`10,000 kg`) filtering a payload vs. landing outcome scatter plot colored by booster version.

## Modeling & Results

All four models were tuned with **10-fold `GridSearchCV`** and evaluated on a held-out test split:

| Model | Best CV Accuracy (10-Fold) | Test Accuracy |
| --- | :---: | :---: |
| Decision Tree | **87.5%** | 83.3% |
| K-Nearest Neighbors (KNN) | 84.8% | 83.3% |
| Support Vector Machine (SVM) | 84.8% | 83.3% |
| Logistic Regression | 84.6% | 83.3% |

## Tech Stack

- **Data & SQL:** Python, Pandas, NumPy, SQLite
- **Visualization & Dashboard:** Matplotlib, Seaborn, Plotly, Dash, Folium
- **Machine Learning:** Scikit-Learn (`GridSearchCV`, `LogisticRegression`, `SVC`, `DecisionTreeClassifier`, `KNeighborsClassifier`)

## Running the Dashboard Locally

1. Install dependencies:
   ```bash
   pip install pandas dash plotly
   ```
2. Update the dataset path inside `spacex_dash_app.py` to point to your local copy of `spacex_launch_dash.csv`.
3. Launch the app:
   ```bash
   python spacex_dash_app.py
   ```
