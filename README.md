# Tartu Apartment Rent Prediction

This repository contains the data and code for predicting apartment rental prices in Tartu, Estonia. It is a group project for the **Machine Learning (MTAT.03.227)** course at the University of Tartu (Autumn 2026).

## Project Overview
Predicting rental prices based on real estate listings scraped from KV.ee. The goal is to evaluate which features (size, rooms, location, amenities) drive rental prices in Tartu and identify the performance ceiling of tabular regression models.

## Project Structure
* `raw/` - Raw scraped datasets from KV.ee across multiple scraping iterations.
* `clean/` - Final preprocessed datasets (`tartu_basic.csv` and `tartu_extra.csv`).
* `1_data_preprocessing.ipynb` - Data cleaning, leak-free deduplication, outlier removal, and keyword feature engineering.
* `2_baseline_models.ipynb` - Establishing the Linear Regression baseline and statistical error analysis.
* `3_eda_and_clustering.ipynb` - Exploratory data analysis, feature correlations, and K-Means neighborhood clustering.

## Datasets
Since there are no open public datasets for the Tartu real estate market, we created a custom dataset by scraping current listings from the KV.ee real estate portal. 

The data is divided into two folders:
* `raw/` - The original scraped CSV files.
* `clean/` - The preprocessed and cleaned datasets used for machine learning.
  * **tartu_basic.csv** - Contains basic features: `Price`, `Size`, `Rooms`, and `Neighborhood`.
  * **tartu_extra.csv** - Contains basic features + engineered binary features extracted from listing descriptions (e.g., `New_Renovated`, `Furnished`, `Balcony_Terrace`, `Sauna`, `Parking`).

 ## Model Progression & Results (Mean Absolute Error)
* **Initial Raw Baseline:** ~108 EUR
* **Cleaned Baseline (Linear Regression - Basic):** 72.73 EUR
* **Engineered Features (Linear Regression - Extra):** 75.36 EUR
* **Ridge Regression (L2 Regularization):** 74.50 EUR
* **Tuned Random Forest (Final Best Model):** **74.30 EUR**

## Key Findings
* **Feature Ceiling:** Performance plateaus around ~74 EUR MAE. Without computer vision features (interior photos, finishing quality), tabular features reach an information bottleneck.
* **Amenities Impact:** Saunas increase median rent by +48%, balconies by +26%, and renovation status by +16%, whereas furniture has no statistically significant effect.
* **Neighborhood Clustering:** K-Means clustering revealed 3 distinct price tiers in Tartu, significantly improving model explanatory power.

## Team T11
* Paul-Henry Paltmann (Data Engineering, Preprocessing, Baseline Pipeline)
* Kirke Tarjus (Exploratory Data Analysis, Visualizations, Presentation)
* Leelo Aino Jürgenstein (Advanced Tree-Based Modeling, Hyperparameter Tuning, Presentation)

