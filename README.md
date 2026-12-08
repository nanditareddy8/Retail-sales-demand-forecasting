# 📊 Retail Sales & Demand Forecasting Engine

> **A complete end-to-end Data Science & Business Intelligence pipeline that predicts future revenue and visualizes business health.**
> 
<img width="788" height="680" alt="Screenshot 2026-12-08 203723" src="https://github.com/user-attachments/assets/76f60aff-6553-4619-af45-2b54306b0d0b" />



## 🎯 The Business Problem
Retail managers constantly face a guessing game: *How much inventory do we need next month? Which products actually make money?* 
Without accurate forecasting, businesses either overstock (losing money on storage) or understock (losing sales). 

**My Goal:** Analyze historical sales data, predict the next 30 days of revenue using Machine Learning, and package it into a dashboard that a CEO could understand in 5 seconds.

---

## 🛠️ The Tech Stack
*   **Data Wrangling:** Python (Pandas, NumPy)
*   **Machine Learning:** Meta Prophet (Time-Series Forecasting)
*   **Visualization:** Power BI
*   **Environment:** Google Colab & Power BI Desktop

---

## 🧠 How It Works (The Pipeline)

1.  **Data Cleaning & EDA (Python):** Loaded 1,000+ transaction records, handled data types, and aggregated daily revenue. 
2.  **Machine Learning (Prophet):** Trained a time-series model on historical daily sales. The model learned the weekly seasonality and generated a 30-day forecast along with 80% confidence intervals (`yhat_lower` & `yhat_upper`).
3.  **Data Export:** Exported the clean dataset and the ML predictions into CSVs.
4.  **BI Dashboard (Power BI):** Connected the data and built an interactive dashboard to visualize KPIs, product performance, and the ML forecast.

---

## 💡 The Business Impact (Key Insights)

*   💰 **$322.97K Total Revenue** generated across 1,000 transactions.
*   🏆 **Top Performers:** "Food & Beverages" and "Sports & Travel" are the highest-earning product lines.
*   👥 **Customer Split:** Revenue is almost a perfect 50/50 split between "Members" and "Normal" customers, indicating a massive opportunity for a loyalty conversion campaign.
*   📈 **Forecast:** The ML model projects stable demand for the next 30 days. The business can confidently maintain current stock levels without fear of stockouts.

---

## 📂 Project Files
*   `Retail_Sales_Forecasting.ipynb` - The Python notebook (EDA + Prophet ML model).
*   `Retail_Sales_Forecasting_Dashboard.pbix` - The Power BI file.
*   `dashboard_screenshot.png` - Dashboard image.

---
*Created by [Your Name] - Let's connect on [LinkedIn](your-linkedin-url)!*
