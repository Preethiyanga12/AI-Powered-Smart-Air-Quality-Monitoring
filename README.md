# AI-Powered-Smart-Air-Quality-Monitoring
An AI-powered air quality monitoring and analysis system for Coimbatore using OpenAQ API v3, Python, Machine Learning, Random Forest Regression, and Streamlit to forecast next-hour PM2.5 concentration.
## Project Overview
This project focuses on monitoring, analyzing, and predicting air quality in Coimbatore, Tamil Nadu, using Machine Learning techniques. Air quality observations are collected through the OpenAQ API v3 and processed using Python.

The system uses a Random Forest Regression model to forecast next-hour PM2.5 concentration and provides an interactive Streamlit dashboard for exploring predictions.

## Objectives
- Collect air quality data from Coimbatore monitoring stations.
- Clean and preprocess environmental data.
- Perform Exploratory Data Analysis (EDA).
- Analyze pollutant trends and relationships.
- Develop a next-hour PM2.5 forecasting model.
- Build an interactive Streamlit dashboard.
- Store air quality observations using SQLite.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Scikit-learn
- Random Forest Regression
- Streamlit
- SQLite
- Google Colab
- OpenAQ API v3

## Dataset Information
- Location: Coimbatore, Tamil Nadu, India
- Data Source: OpenAQ API v3
- Monitoring Stations: 2
- Cleaned Observations: 35,495
- Data Collection Period: June–December 2026

## Machine Learning
**Algorithm:** Random Forest Regression

**Prediction Target:** Next-hour PM2.5 concentration.

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Key Features
- Air quality data collection
- Data cleaning and preprocessing
- Pollutant trend visualization
- Statistical analysis
- PM2.5 forecasting
- Feature importance analysis
- Interactive Streamlit dashboard
- SQLite database integration

## Project Structure
```text
Air-Quality-Monitoring/
│
├── app.py
├── air_quality_pm25_model.pkl
├── air_quality_features.pkl
├── Coimbatore_Air_Quality_Cleaned.csv
├── air_quality.db
├── requirements.txt
├── Model_Evaluation_Results.csv
├── PM25_Prediction_Results.csv
└── Feature_Importance_Results.csv
```

## How to Run
1. Clone this repository.
2. Install
