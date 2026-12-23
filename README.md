# 🚗 Car Price Predictor

[![Live Demo](https://img.shields.io/badge/Live_Demo-Streamlit_App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://car-price-predictor-jlyvrglnbbkpwptpzt3emf.streamlit.app/)
![Status](https://img.shields.io/badge/Deployment-Deployed-00B894?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

A **Streamlit** web app that predicts the selling price of a used car using a trained Random Forest scikit-learn pipeline.

## Features
- Interactive inputs for brand, fuel type, seller type, transmission, ownership history, and more.
- Loads the pre-trained `rf_pipeline.pkl` regression pipeline for instant price predictions.

## Files
- `app.py` — Streamlit web interface and prediction logic.
- `rf_pipeline.pkl` — Trained scikit-learn Random Forest pipeline.
- `requirements.txt` — Python dependencies (`streamlit`, `pandas`, `numpy`, `scikit-learn==1.6.1`).

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deployment Status
**Deployed** on Streamlit Community Cloud.
