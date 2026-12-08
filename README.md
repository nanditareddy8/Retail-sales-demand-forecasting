# 🛍️ Retail Sales & Demand Forecasting Dashboard

## 📌 Project Overview
An end-to-end Data Analytics and Data Science project designed to analyze retail transaction data, identify top-performing product segments, and forecast future daily revenue to support inventory and business planning.

## 🛠️ Tech Stack
*   **Data Analysis & Machine Learning:** Python (Pandas, Prophet, Matplotlib)
*   **Business Intelligence:** Power BI
*   **Data Source:** Supermarket Sales Dataset (CSV)

## 🚀 Key Features & Steps
1.  **Exploratory Data Analysis (EDA):** Cleaned and analyzed 1,000+ retail transactions to identify revenue distribution across different product lines.
2.  **Time-Series Forecasting:** Aggregated daily sales and trained a Meta Prophet model to project the next 30 days of revenue. Evaluated confidence intervals (yhat_lower and yhat_upper) to account for demand uncertainty.
3.  **Interactive Dashboard:** Built a Power BI dashboard to visualize:
    *   **KPIs:** Total Revenue ($322.97K), Average Customer Rating, Total Transactions.
    *   **Product Insights:** Revenue breakdown by Product Line (Bar Chart).
    *   **Customer Segmentation:** Member vs. Normal customer revenue split (Donut Chart).
    *   **Forecast:** Actual historical sales vs. predicted future sales (Line Chart).

## 💡 Key Business Insights
*   **Top Performer:** "Food and Beverages" and "Sports and Travel" are the highest revenue-driving product lines.
*   **Customer Loyalty:** Revenue is almost evenly split between "Member" and "Normal" customers (49% vs 51%), indicating a strong opportunity to convert normal shoppers into members.
*   **Demand:** The 30-day forecast projects stable daily revenue around the $3K-$4K mark, allowing for predictable inventory stocking.

## 📂 Repository Structure
*   `Retail_Sales_Forecasting.ipynb`: Python notebook containing data cleaning, EDA, and Prophet forecasting.
*   `Retail_Sales_Forecasting_Dashboard.pbix`: Power BI dashboard file.
*   `dashboard_screenshot.png`: Preview image of the dashboard.
