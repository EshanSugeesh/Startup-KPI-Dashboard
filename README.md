# 🚀 Startup KPI Dashboard: Data-Driven OKR Tracking

### 📊 A business intelligence dashboard simulating SaaS startup metrics for OKR-based decision-making

**Live Demo:** 👉 [View Live Dashboard on Streamlit](https://eshan-startup-kpi-dashboard.streamlit.app/)

## 🧠 Overview

This interactive dashboard showcases key business metrics for a growing SaaS startup (such as SalesCode.ai).  
It visualizes **monthly trends**, **growth KPIs**, and **customer metrics** to help founders track Objectives and Key Results (OKRs) and make data-driven decisions.

## 💡 Features

- 📈 **KPI Tracking:** Revenue, Active Users, Customer Acquisition Cost (CAC), Churn Rate, and Customer Growth Rate  
- 🧮 **Auto-Calculated Metrics:** Customer Lifetime Value (LTV) and month-over-month growth performance  
- 🎨 **Interactive Visualization:** Revenue and user cohort trends built with Streamlit and Matplotlib  
- 🧠 **Scenario Simulation:** Generates realistic synthetic operational data for modeling startup performance  

## 🛠️ Tech Stack

| Tool | Purpose |
|------|----------|
| **Python (Pandas, NumPy)** | Synthetic data generation and metric calculation |
| **Matplotlib** | Visual analytics and trend plotting |
| **Streamlit** | Interactive web dashboard interface |
| **GitHub + Streamlit Cloud** | Version control, deployment, and hosting |

## 🧩 Project Structure

```text
Startup-KPI-Dashboard/
├── app.py              # Main Streamlit dashboard application
├── dashboard_data.py   # Synthetic SaaS KPI data generator
├── kpi_data.csv        # Generated operational dataset
└── requirements.txt    # Python package dependencies
```

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/EshanSugeesh/Startup-KPI-Dashboard.git](https://github.com/EshanSugeesh/Startup-KPI-Dashboard.git)
   cd Startup-KPI-Dashboard
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```

## 👨‍💻 Author

**Eshan Sugeesh E R**  
📍 IIT (BHU) Varanasi  
🎯 Focused on Product Analytics, Data Science & Strategy

## 🏁 Future Enhancements

- 📅 Real-time data ingestion from REST APIs or Google Sheets
- 📉 Multi-month user retention and cohort analysis
- 🧾 Automated SaaS financial ratio benchmarking (LTV:CAC, Net Dollar Retention)
- ☁️ Cloud warehouse integration with AWS or Snowflake
