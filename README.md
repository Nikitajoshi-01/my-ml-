# Delhi AQI Prediction Model

## Overview

This project aims to forecast Delhi's Air Quality Index (AQI) using historical air quality and weather data. The system leverages Machine Learning and Deep Learning techniques to analyze environmental factors and predict future AQI trends, enabling data-driven insights into urban air pollution.

## Dataset

The project utilizes publicly available air quality datasets collected from sources such as OpenAQ and CPCB. The dataset contains historical records of:

* AQI
* PM2.5
* PM10
* NO2
* SO2
* CO
* O3
* Temperature
* Humidity
* Other meteorological features

## Features

* Data preprocessing and cleaning
* Missing value handling
* Feature engineering for environmental indicators
* Exploratory Data Analysis (EDA)
* AQI trend visualization
* Time-series forecasting
* Model comparison and evaluation
* Prediction of future AQI levels

## Machine Learning Models

* XGBoost Regressor
* Prophet Forecasting Model
* LSTM Neural Network

## Evaluation Metrics

The models are evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

## Technology Stack

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* TensorFlow / Keras
* Prophet
* Matplotlib

## Project Structure

```text
├── data/
├── notebooks/
├── models/
├── src/
├── results/
├── requirements.txt
└── README.md
```

## Future Improvements

* Real-time AQI forecasting
* Integration with weather APIs
* Deployment as a web application
* Advanced deep learning architectures for improved prediction accuracy

## Author

Nikita Joshi & swati Raunta 
B.Tech Computer Science Engineering
National Institute of Technology Kurukshetra
