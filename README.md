# ✈️ Airline Loyalty Program Analysis

## 📌 Project Overview

This project focuses on analyzing an Airline Loyalty Program using Python, Pandas, Matplotlib, Seaborn, and ipywidgets within a Jupyter Notebook workflow.

The project uses three datasets: `Calendar.csv`, `Customer Flight Activity.csv`, and `Customer Loyalty History.csv`.

The main objective is to understand customer behavior, loyalty membership, flight activities, customer retention, and Customer Lifetime Value (CLV) through an interactive dashboard.

The dashboard features a landscape layout with a left-side filter panel, a custom header banner, KPI cards, and multiple data visualizations to present meaningful business insights.

## 🎯 Project Objectives

- Analyze the total number of airline customers.
- Understand customer retention and membership status.
- Compare customers across different loyalty card tiers (Star, Nova, Aurora).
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

The dashboard includes the following visualizations:

1. **Executive KPI Cards** – Displays important business metrics using `plot_kpi_cards` and `compute_kpis`.
2. **Customer Count by Loyalty Card Tier** – Compares Star, Nova, and Aurora members.
3. **Total Flights by Gender** – Shows flight distribution between male and female customers.
4. **Membership Status Analysis** – Displays active and cancelled membership percentages using a gauge chart.
5. **Monthly Flight Trends** – Visualizes total flights from January to December.
6. **Average Flights and Points Redeemed by Loyalty Tier** – Compares average flights and redeemed points across loyalty tiers.
7. **Total CLV by Province** – Analyzes customer lifetime value across different provinces.
8. **Total CLV by Education Level** – Compares customer lifetime value across education categories.
9. **Salary Distribution** – Displays the salary distribution of loyalty program members using a histogram.

## 🔎 Interactive Dashboard Filters

The dashboard provides an interactive left-side filter panel using `ipywidgets`.

The available filters are:

- **Gender:** All, Female, Male
- **Tier:** All, Star, Nova, Aurora
- **Status:** All, Active, Cancelled
- **Province:** Dropdown selection
- **Education:** Dropdown selection

Users can apply different filters to explore customer segments and analyze specific business metrics.

The **Reset All Filters** button resets all filter selections to their default value, allowing users to return to the complete dashboard view.

## 🛠️ Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization and dashboard layout |
| Seaborn | Statistical data visualization |
| ipywidgets | Interactive dashboard filters |
| IPython.display | Displaying dashboard components |
| Jupyter Notebook | Development and execution environment |

### Important Python Components

- `merged_df` – Merged dataset
- `flight_clean` – Cleaned flight activity data
- `cust_meta` – Customer metadata
- `monthly_df` – Monthly flight summary
- `compute_kpis` – KPI calculations
- `plot_*` functions – Dashboard visualization functions

## 📂 Project Structure

```text
airline-loyalty-program-analysis/
│
├── Graphs/
│
├── Calendar.csv
│
├── Customer Flight Activity.csv
│
├── Customer Loyalty History.csv
│
├── Dashboard.png
│
├── airlineproject.ipynb
│
└── README.md
```

## 💡 Key Business Insights

Based on the dashboard analysis:

- The airline loyalty program has **16,737 total customers**.
- The active customer retention rate is **87.7%**.
- The **Star** loyalty tier has the highest customer count, with 7,637 members.
- The Nova tier has 5,671 members, while Aurora has 3,429 members.
- A total of 14,670 members are active, while 2,067 members are cancelled.
- Monthly flight activity varies throughout the year.
- Customer Lifetime Value differs across provinces and education levels.
- The salary distribution chart provides insights into the income profile of loyalty program members.

## ▶️ How to Run the Project

Follow these steps to run the project on your local system.

### Step 1: Clone the GitHub Repository

```bash
git clone https://github.com/your-username/airline-loyalty-program-analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd airline-loyalty-program-analysis
```

### Step 3: Install Required Libraries

Install the required Python libraries using pip.

```bash
pip install pandas numpy matplotlib seaborn ipywidgets jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Project Notebook

Open `airlineproject.ipynb` in Jupyter Notebook.

### Step 6: Run the Notebook

1. Load the three CSV datasets:
   - `Calendar.csv`
   - `Customer Flight Activity.csv`
   - `Customer Loyalty History.csv`
2. Execute the data cleaning and preparation steps.
3. Run the data merging and analysis cells.
4. Execute the KPI calculation and plotting functions.
5. Set `LOGO_PATH` to the correct logo image path if using a logo.
6. Run the interactive dashboard cell to display the complete dashboard.

**Note:** Keep all three CSV files in the project directory or update their file paths in the notebook accordingly.

## 🖼️ Dashboard Preview

The interactive dashboard is designed with a professional landscape layout.

### Dashboard Design

- **Header:** Custom navy-blue banner (`#1B4965`) with project title and airline logo.
- **Background:** Light grey (`#F4F6F9`).
- **KPI Section:** Five KPI cards displaying important business metrics.
- **Chart Layout:** Three rows of visualizations covering customer behavior, flight trends, CLV, and salary distribution.
- **Filter Panel:** Left-side interactive filter section.
- **Reset Control:** Reset All Filters button to restore the default dashboard view.

### Dashboard Screenshot

![Airline Loyalty Program Dashboard](Dashboard.png)

## 📝 Conclusion

This project demonstrates how Python and data visualization libraries can be used to analyze airline loyalty program performance.

The interactive dashboard provides valuable insights into customer retention, loyalty card tiers, monthly flight trends, customer lifetime value, and member salary distribution.

By combining data cleaning, analysis, and interactive visualization, this project helps transform raw airline customer data into meaningful business insights.

## 👤 Author

- **Name:** Suhana M V
- **Role / Program:** Data Analytics
- **GitHub:** Your GitHub Profile
- **Project Category:** Data Analytics
- **Programming Language:** Python
