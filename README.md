# 🚗 Car Price Predictor

A **Streamlit** web app that predicts the selling price of a used car using a trained Random Forest scikit-learn pipeline.

## Live Demo
- **Deployed App:** [car-price-predictor.streamlit.app](https://car-price-predictor-jlyvrglnbbkpwptpzt3emf.streamlit.app/)

## Features
- Interactive inputs for brand, fuel type, seller type, transmission, ownership history, and more.
- Loads the pre-trained `rf_pipeline.pkl` model for instant price predictions.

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
