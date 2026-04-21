# Predicting Temperature in London

As the climate changes, predicting the weather becomes increasingly crucial for businesses and urban planning. This project focuses on predicting the **mean temperature** in London using historical weather data (1979-2020) and various regression models tracked with **MLflow**.

## Project Overview

The goal is to experiment with different regression techniques to find the most accurate model for predicting daily mean temperatures. We use a combination of `scikit-learn` for modeling and `MLflow` for experiment tracking and model management.

## Dataset

The dataset used is `london_weather.csv`, which contains daily measurements including:
- **Date**: Recorded date of measurement.
- **Cloud Cover**: Measurement in oktas.
- **Sunshine**: Duration in hours.
- **Global Radiation**: Irradiance in $W/m^2$.
- **Max/Min/Mean Temperature**: Recorded temperatures in °C.
- **Precipitation**: Measurement in mm.
- **Pressure**: Measurement in Pa.
- **Snow Depth**: Measurement in cm.

## Workflow

1.  **Data Loading & Cleaning**: 
    - Handling date conversions and missing values using `SimpleImputer`.
    - Exploratory Data Analysis (EDA) including time-series plotting and correlation heatmaps.
2.  **Feature Engineering**: 
    - Extracting temporal features (year, month).
    - Selecting relevant features: `month`, `cloud_cover`, `sunshine`, `precipitation`, `pressure`, and `global_radiation`.
3.  **Preprocessing**:
    - Splitting data into training and testing sets.
    - Standardizing features using `StandardScaler`.
4.  **Experiment Tracking with MLflow**:
    - Running multiple experiments with different models:
        - **Linear Regression**
        - **Decision Tree Regressor** (varying `max_depth`)
        - **Random Forest Regressor** (varying `max_depth`)
    - Logging parameters (e.g., `max_depth`), metrics (RMSE), and the models themselves.
5.  **Results Retrieval**:
    - Comparing model performance by searching MLflow runs.

## Key Technologies

- **Python**: Primary programming language.
- **Pandas/NumPy**: Data manipulation.
- **Matplotlib/Seaborn**: Data visualization.
- **Scikit-learn**: Machine learning algorithms and preprocessing.
- **MLflow**: Experiment tracking and model versioning.

## How to Run

1.  Ensure you have the required libraries installed:
    ```bash
    pip install pandas numpy scikit-learn mlflow matplotlib seaborn
    ```
2.  Open [notebook.ipynb](notebook.ipynb) in a Jupyter environment.
3.  Run the cells sequentially to process the data, train models, and view MLflow logs.
4.  To view the MLflow UI, run `mlflow ui` in your terminal and navigate to `http://localhost:5000`.

## Project Structure

- [london_weather.csv](london_weather.csv): Raw dataset.
- [notebook.ipynb](notebook.ipynb): Main analysis and modeling notebook.
- `mlruns/`: Directory containing MLflow experiment data.
- [tower_bridge.jpeg](tower_bridge.jpeg): Asset used in the notebook.
