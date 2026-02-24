# 🌾 Analysis and Visualization of Cropping Trends in Mancherial District

## 📌 Project Overview

This project analyzes agricultural cropping trends in Mancherial district using Power BI.  
The objective is to transform raw agricultural crop data into meaningful insights for policy planning, seasonal forecasting, and crop diversification analysis.

The analysis focuses on:
- Rabi and Kharif seasons
- Mandal-wise crop variations
- Trend analysis
- Volatility and correlation
- Crop share and growth indicators
- Forecast-based planning insights

---

## 📊 Problem Statement

Agricultural planning requires understanding:
- Seasonal variability
- Crop diversification patterns
- Mandal-wise volatility
- Deviations from normal sown area

This project converts six raw CSV datasets into a cleaned, structured dataset and builds analytical dashboards to support evidence-based agricultural decisions.

---

## 🗂️ Dataset

- 6 raw CSV files containing crop-wise area data
- Data cleaned and merged into a unified dataset
- Source: Mancherial district crop statistics

### Data Preprocessing Steps

- Removed null values
- Removed duplicates
- Standardized column names
- Converted data types
- Merged datasets into a single analytical table
- Created derived metrics

---

## 📐 Derived Columns (Feature Engineering using DAX)

- `Area_Diff`
- `Percent_Change`
- `Crop_Share`
- `Growth_Indicator`
- `Area_Ratio`
- `Productivity_Index`

---

## 📊 Visualizations Used

- Line Charts (Trend Analysis)
- Stacked Column Charts (Season vs Crop Share)
- Treemap (Mandal-wise Percent Change)
- Scatter Plot (Correlation & Volatility)
- Forecast Line
- Bar Charts (Flexibility Analysis)

---

## 🔎 Key Insights

- Paddy consistently showed high sown area.
- Pulses like Bengal Gram increased in later years.
- Strong correlation between normal and actual area.
- Water-intensive crops showed higher volatility.
- Some mandals transitioned from cereals to pulses.
- Forecast suggests gradual reduction in paddy area (~5–8%).

---

## 📌 Policy Recommendations

- Promote crop diversification.
- Encourage oilseeds and pulses in water-scarce mandals.
- Use forecasting dashboards for proactive planning.
- Provide assistance in high-volatility regions.
- Update datasets seasonally for accurate monitoring.

---

## 🛠️ Tools & Technologies

- Power BI Desktop
- DAX
- Microsoft Excel (Data Cleaning)
- CSV Datasets

---

## 📂 Project Structure
├── dataset/
│ ├── raw/
│ ├── cleaned/
├── poster
├── README.md
└── .gitignore

## 📜 License

This project is for academic and research purposes.