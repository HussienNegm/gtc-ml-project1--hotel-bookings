# GTC ML Project 1 - Hotel Bookings

## 📌 Project Overview
This project is part of the GTC Machine Learning training.  
The goal is to **clean and preprocess hotel booking data** in preparation for building a model that predicts booking cancellations.  
The quality of preprocessing directly impacts the accuracy of future models.

## 🚀 Steps Completed
- Loaded dataset and generated summary statistics.
- Identified missing values and visualized them using bar plots and `missingno` matrix.
- Imputed missing values:
  - `company` and `agent` → replaced with 0.
  - `country` → filled with most frequent value (mode).
  - `children` → filled with median.
- Detected and handled outliers:
  - `adr` capped at 1000.
  - `lead_time` capped at 365.
- Fixed data types and formatted date columns.
- Created new engineered features:
  - `total_guests` = adults + children + babies
  - `total_nights` = stays_in_weekend_nights + stays_in_week_nights
  - `is_family` flag for family bookings
- Dropped data leakage columns (`reservation_status`, `reservation_status_date`).
- One-hot encoded categorical features.
- Frequency encoded high-cardinality column `country`.
- Split dataset into train and test sets (80/20 split).

## 📂 Repository Contents
- `hotel_bookings.csv` → Original dataset
- `hotel_bookings_cleaning.ipynb` → Jupyter Notebook with cleaning and preprocessing
- `README.md` → Project documentation

## 📊 Next Steps
The cleaned dataset can now be used to train a machine learning model for predicting booking cancellations.
