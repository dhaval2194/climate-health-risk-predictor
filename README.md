# 🌍 AI-Powered Climate Health Risk Prediction System

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-Web%20App-lightgrey?style=flat-square&logo=flask)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat-square&logo=scikit-learn)
![Model R²](https://img.shields.io/badge/R%C2%B2%20Score-88.28%25-brightgreen?style=flat-square)
![MSc Thesis](https://img.shields.io/badge/MSc%20Thesis-University%20of%20East%20London-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

> An end-to-end machine learning system that predicts disease risk across 21 climate-sensitive conditions based on meteorological and epidemiological data. Built as an MSc Computer Science thesis project at the University of East London (2025–2026).

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Results](#key-results)
- [Diseases Covered](#diseases-covered)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Model Performance](#model-performance)
- [Dataset](#dataset)
- [Flask Web Application](#flask-web-application)
- [Future Work](#future-work)
- [Author](#author)

---

## Overview

Climate change is increasingly linked to the spread and severity of infectious and non-infectious diseases. This project builds a **Random Forest Regressor** model trained on combined meteorological and epidemiological datasets to predict disease risk levels by location and season.

The system is deployed as a **Flask web application** where users can input their location and season to receive real-time disease forecasts, symptom information, and preventive health advice.

---

## Key Results

| Metric | Value |
|--------|-------|
| **Model** | Random Forest Regressor |
| **R² Score** | **88.28%** |
| **MAE** | **3.08** |
| **Diseases Predicted** | 21 |
| **Cities Covered** | 20+ |
| **Data Sources** | NOAA, Weather Underground, WHO, CDC |

> Outperformed all baseline models including Decision Tree, Linear Regression, and K-Nearest Neighbours in both accuracy and prediction error.

---

## Diseases Covered

The model predicts risk scores for 21 climate-sensitive diseases across four categories:

| Category | Diseases |
|----------|----------|
| **Vector-borne** | Malaria, Dengue Fever, Zika Virus, Chikungunya, West Nile Virus |
| **Respiratory** | Influenza, Pneumonia, Asthma (climate-triggered), COVID-19 variants |
| **Waterborne** | Cholera, Typhoid, Hepatitis A, Leptospirosis |
| **Heat-related** | Heat Stroke, Dehydration, Valley Fever |
| **Other** | Lyme Disease, Hantavirus, Rift Valley Fever, Leishmaniasis, Meningitis |

---

## Tech Stack

```
Machine Learning    →  Python, Scikit-learn, Random Forest Regressor
Data Processing     →  Pandas, NumPy
Visualisation       →  Matplotlib, Seaborn
Web Application     →  Flask, HTML/CSS, Jinja2
Development Tools   →  Jupyter Notebook, Google Colab
Version Control     →  Git, GitHub
```

---

## Project Structure

```
climate-health-risk-predictor/
│
├── data/
│   ├── raw/                    # Raw meteorological & epidemiological data
│   ├── processed/              # Cleaned and merged dataset (CSV)
│   └── sources.md              # Data source references (NOAA, WHO, CDC)
│
├── model/
│   ├── train_model.py          # Model training script
│   ├── evaluate_model.py       # Performance metrics & comparison
│   ├── random_forest.pkl       # Saved trained model
│   └── feature_importance.png  # Feature importance chart
│
├── app/
│   ├── app.py                  # Flask application entry point
│   ├── predict.py              # Prediction logic
│   └── templates/
│       ├── index.html          # Main UI — location & season input
│       └── result.html         # Disease forecast output page
│
├── notebooks/
│   ├── 01_EDA.ipynb            # Exploratory data analysis
│   ├── 02_model_training.ipynb # Model training & tuning
│   └── 03_comparison.ipynb     # Baseline model comparison
│
├── static/
│   └── charts/                 # Output charts and visualisations
│
├── requirements.txt
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/dhaval2194/climate-health-risk-predictor.git
cd climate-health-risk-predictor

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the Flask app
python app/app.py
```

Then open your browser at `http://localhost:5000`

### Requirements

```
flask
scikit-learn
pandas
numpy
matplotlib
seaborn
joblib
jupyter
```

---

## Model Performance

The Random Forest Regressor was compared against three baseline models:

| Model | R² Score | MAE | RMSE |
|-------|----------|-----|------|
| **Random Forest** ✅ | **88.28%** | **3.08** | **—** |
| Decision Tree | ~74% | ~5.2 | — |
| Linear Regression | ~61% | ~7.1 | — |
| K-Nearest Neighbours | ~69% | ~5.8 | — |

Random Forest achieved the highest accuracy and the lowest prediction error across all 21 disease categories, making it the best-fit model for this multi-output regression task.

---

## Dataset

A custom dataset was built by combining two data streams:

**Meteorological data** — sourced from NOAA and Weather Underground, covering temperature, humidity, rainfall, wind speed, and seasonal patterns across 20+ cities globally.

**Epidemiological data** — sourced from WHO and CDC, covering historical disease incidence rates, outbreak records, and seasonal disease patterns.

The two streams were merged by city, season, and year to create a unified feature matrix used for model training and evaluation.

> Note: Due to data licensing, the raw dataset is not included. A sample synthetic dataset is provided in `data/processed/sample_data.csv` for demonstration purposes.

---

## Flask Web Application

The prediction system is served via a Flask web app with the following features:

- **Input**: User selects location and current season
- **Output**: Risk scores for all 21 diseases, ranked by severity
- **Details**: Symptom descriptions and preventive health advice per disease
- **Visualisation**: Bar chart of top 5 highest-risk diseases for the selected input

---

## Future Work

- Integrate live weather API (OpenWeatherMap) for real-time inputs
- Expand dataset to 50+ cities with more granular climate zones
- Add user geolocation detection via browser
- Deploy on cloud platform (Heroku / AWS / Render)
- Add multilingual support for global accessibility

---

## Author

**Dhaval Patel**
MSc Computer Science — University of East London, United Kingdom

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhaval%20Patel-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/dhaval-patel-70778a3a9)
[![GitHub](https://img.shields.io/badge/GitHub-dhaval2194-black?style=flat-square&logo=github)](https://github.com/dhaval2194)
[![Email](https://img.shields.io/badge/Email-dhavalkpatel001%40gmail.com-red?style=flat-square&logo=gmail)](mailto:dhavalkpatel001@gmail.com)

---

> *Built as part of MSc Computer Science Thesis — University of East London, 2025–2026*
