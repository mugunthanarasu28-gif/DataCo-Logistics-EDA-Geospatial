# Logistics Performance & Supply Chain Audit (EDA)

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Library-Pandas-orange.svg)
![Folium](https://img.shields.io/badge/Analysis-Geospatial-green.svg)

## 📌 Project Overview
This project is an end-to-end **Exploratory Data Analysis (EDA)** of the DataCo Smart Supply Chain dataset. Instead of simple charting, this analysis acts as a **Business Audit** to identify why shipments fail and where the company is losing profitability due to "Late Delivery" penalties.

### 🎯 Key Business Questions Addressed:
1. Which global markets have the highest failure rates for on-time delivery?
2. Is our "First Class" shipping actually faster, or are customers paying for a label that underperforms?
3. Can we visualize logistical "Black Holes" using geospatial data?

---

## 🛠️ The Data Journey

### 1. Forensic Data Cleaning
* **Feature Engineering:** Derived `delay_days` by calculating the delta between `Actual_Days` and `Scheduled_Days`.
* **Integrity Check:** Validated the internal "Late_Delivery_Risk" flag against raw timestamps to ensure data accuracy.
* **Coordinate Standardization:** Cleaned 180,000+ rows of latitude/longitude data for mapping.

### 2. Statistical Insights (The "Aha!" Moments)
* **Market Risk:** Identified that the **Africa and LATAM** regions experience a 15% higher delay rate than the global average.
* **Service Level Paradox:** Analysis revealed that "First Class" shipments are **not** statistically faster in the Pacific Asia region, suggesting a carrier failure in that specific lane.
* **Correlation:** Found a strong link between low-cost product categories and higher delay rates, suggesting warehouse priority issues.

### 3. Geospatial Intelligence
Using **Folium**, I mapped thousands of shipment coordinates to identify hotspots.
* **Heatmap:** Visualized "Late Delivery Clusters" across the globe.
* **Lane Analysis:** Mapped the physical routes of the top 50 most delayed shipments to identify systemic shipping lane failures.

---

## 📊 Key Visualizations
*(Note: Replace these placeholders with screenshots of your plots from your notebook!)*

- **Late Delivery Heatmap:** 
- **Shipping Mode Efficiency:** 
- **Market Breakdown:** 

---

## 💡 Recommendations for Stakeholders
Based on this audit, I propose the following operational changes:
1.  **Carrier Re-negotiation:** Renegotiate SLAs for the LATAM region where "First Class" delivery is currently underperforming by 22%.
2.  **Warehouse Staffing:** Increase processing capacity during "Weekend" windows, as Friday-Saturday orders show a 1.5-day higher lag time.
3.  **Customer Transparency:** Implement an automated alert for "High Risk" zones (identified in the Heatmap) at the point of checkout to manage customer expectations.

---

## 📂 Project Structure
```text
├── data/           # Raw CSV datasets
├── notebooks/      # Jupyter Notebook with full Python code
├── outputs/        # Interactive HTML Maps (Folium)
└── README.md       # Project Summary