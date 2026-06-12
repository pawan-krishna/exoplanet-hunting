# Exoplanet Predictor 🪐

This project uses Machine Learning to predict whether a celestial object observed by the Kepler Space Telescope is a **Confirmed Exoplanet** or a **False Positive**.

## Overview
The project trains a Random Forest Classifier on the Kepler dataset (`Kepler.csv`). The model uses 10 features, including orbital period, transit duration, impact parameter, transit depth, planetary radius, stellar radius, and equilibrium temperature, among others.

## Files
- `project_4.py` / `project_5.py`: Python scripts containing the data preprocessing, Random Forest model training, and a Streamlit web application.
- `Project_4.ipynb`: The original Jupyter Notebook used for exploratory data analysis and model development.
- `Kepler.csv`: The dataset containing observations from the Kepler Space Telescope.
- `random_forest_kepler_model.pkl`: The trained Random Forest model saved as a pickle file for inference.

## How to Run the Web App
1. Make sure you have the required libraries installed:
   ```bash
   pip install pandas scikit-learn streamlit numpy
   ```
2. Run the Streamlit application:
   ```bash
   streamlit run project_4.py
   ```
   *(Note: The script currently includes both the model training and the Streamlit app. When run, it will train the model and then launch the web interface.)*

## Web Interface
The Streamlit app provides an intuitive UI where you can enter celestial object data (like Orbital Period, Transit Duration, Stellar Surface Gravity) and get a real-time prediction on whether the object is a confirmed exoplanet.
