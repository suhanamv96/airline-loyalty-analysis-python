# ✈️ Airline Loyalty Program Analysis

## 📌 Project Overview

This project focuses on analyzing an Airline Loyalty Program using Python and Data Analytics.

The objective is to understand customer behavior, loyalty membership, flight activities, customer retention, and Customer Lifetime Value (CLV) through an interactive dashboard.

The dashboard presents business insights using KPIs, charts, graphs, and interactive filters.

## 🎯 Project Objectives

- Analyze the total number of airline customers.
- Understand customer retention and membership status.
- Compare customers across different loyalty card tiers.
- Analyze monthly flight trends.
- Compare flight activities by gender.
- Evaluate Customer Lifetime Value (CLV) by province and education level.
- Understand salary distribution among loyalty program members.
- Analyze average flights and points redeemed by loyalty tier.

## 📊 Key Performance Indicators (KPIs)

| Metric | Value |
|---|---:|
| Total Customers | 16,737 |
| Active Retention | 87.7% |
| Total Flights | 508,808 |
| Total Distance | 762.86M km |
| Points per $1 CDN | 5.55 pts |

## 📈 Dashboard Features

1. Customer Count by Loyalty Card Tier
2. Total Flights by Gender
3. Membership Status Analysis (Active vs. Cancelled)
4. Monthly Flight Trends
5. Average Flights and Points Redeemed by Loyalty Tier
6. Total CLV by Province
7. Total CLV by Education Level
8. Salary Distribution of Loyalty Program Members

## 🔎 Interactive Filters

The dashboard provides the following filters:

- Gender: All, Female, Male
- Tier: All, Star, Nova, Aurora
- Status: All, Active, Cancelled
- Province
- Education

Users can apply filters to explore different customer segments and reset all filters using the Reset All Filters option.

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Visualization

*The final list should reflect the actual libraries used in the Python source code.*

## 📂 Project Structure

```text
airline-loyalty-program-analysis/
│
├── dashboard.py
├── data/
│   └── airline_loyalty_data.csv
├── screenshots/
│   └── dashboard.png
├── notebooks/
│   └── data_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 💡 Key Business Insights

- The dashboard reports an active retention rate of 87.7%.
- Star is the largest loyalty card tier, with 7,637 customers.
- Active members account for 14,670 customers.
- Flight activity changes across different months.
- Customer Lifetime Value varies across provinces and education levels.
- The salary distribution chart helps understand the income profile of loyalty program members.

## ▶️ How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/airline-loyalty-program-analysis.git
```

### Step 2: Open the project folder

```bash
cd airline-loyalty-program-analysis
```

### Step 3: Install the required libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the dashboard

Use the command appropriate for your Python dashboard framework.

For a regular Python script:

```bash
python dashboard.py
```

For a Streamlit application:

```bash
streamlit run dashboard.py
```

## 🖼️ Dashboard Preview

![Airline Loyalty Program Dashboard](screenshots/dashboard.png)

## 📝 Conclusion

This project demonstrates how Python and data visualization can be used to analyze airline loyalty program performance.

The dashboard helps understand customer retention, loyalty tiers, flight behavior, customer lifetime value, and member salary distribution.

**Project Category:** Data Analytics

**Programming Language:** Python
