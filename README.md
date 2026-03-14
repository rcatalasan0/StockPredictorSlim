# 📈 Stock Market Predictor – Defense Sector

## Overview
A capstone project that develops a **Stock Market Predictor**, built with a Random Forest Regressor. It is currently within the plans to create alternate versions of this model (or at least provide the option to swap it out in-app) feature other regression methods.

This still features a lot of leftover code from the previous builds. I will be working on removing extraneous features (i.e. login features, health check, etc.) to provide a more straightforward product.

---

## Features
- Real-time + historical stock data ingestion  
- Machine learning models for price prediction  
- Interactive dashboards and visualizations

---

## How to Run

 1. Run the Python script "app.py" to start the Flask server.
 2. Wait for the server to be set up then enter the link that ends with "/prediction-tool"
 3. It should open up a web browser set to that http link. You can predict stocks there!

---

## Changelog

 - Predictor now uses 20 years of stock data to make predictions rather than 5.
  - Does not significantly damper performance; will need to do additional testing.
 - Removed files and bits of code concerning login/authentication features, health check, and the postgres sql server.