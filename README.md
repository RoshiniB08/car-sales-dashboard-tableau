# 🚗 Interactive U.S. Automotive Sales Dashboard — Tableau

An interactive, multi-page Tableau dashboard that turns a 10,000+ record car sales dataset into a decision-support tool for national sales directors, regional dealer managers, and marketing/CRM analysts. Built as part of an MSc Data Analytics project, focused on translating raw transactional data into KPIs, regional insights, and a guided data story.

### 🔗 [**View the Live Interactive Dashboard on Tableau Public →**](https://public.tableau.com/app/profile/roshini.babu5297/viz/SalesDashboard_17605611691190/Story4-CustomerProductInsights)

![Dashboard Preview](images/dashboard.png)

---

## 📌 Project Overview

Car dealerships operate in a fast-moving, competitive market where regional performance, brand mix, and customer behavior shift constantly. This project builds a **Tableau Public dashboard** for an automobile dealership chain that consolidates sales, product, and customer data into a single interactive view, enabling faster and more confident decisions.

The workbook contains:
- **1 master dashboard** combining KPIs, regional performance, and customer insights
- **3 focused sub-dashboards** (KPI-only, Regional & Brand Performance, Customer & Product Insights)
- **4 Tableau Stories** guiding stakeholders from a high-level overview to detailed, department-level insight

**Author:** Roshini Babu — MSc Data Analytics, Berlin School of Business & Innovation (in collaboration with University for the Creative Arts)

---

## 🎯 Business Problem

Three user groups need different views of the same underlying data:

| User | Need |
|---|---|
| **National Sales Director** | Integrated view of units sold, revenue, and market share to track organizational targets and flag underperforming regions |
| **Regional Dealer Managers** | Territory-level visibility into brand mix and inventory planning |
| **Marketing / CRM Analysts** | Demographic breakdowns (income, gender) to optimize campaign targeting and product placement |

Static reports can't serve all three audiences at once — this project replaces them with a single interactive Tableau workbook supporting filtering, drill-down, and scenario exploration.

---

## 🗂️ Dataset Information

- **Source:** [Kaggle – Car Sales Dataset](https://www.kaggle.com/)
- **Size:** ~10,000+ individual sales records
- **Granularity:** One row per vehicle sale
- **Key fields:** Car ID, Date, Customer Name, Gender, Annual Income, Dealer Name, Dealer Region, Company, Model, Engine, Transmission, Color, Body Style, Price

> The raw dataset is not redistributed in this repository in line with Kaggle's terms of use. Download it directly from Kaggle and connect it in Tableau using the steps below.

---

## 🧹 Data Cleaning

Preprocessing was split between Excel and Tableau's Data Source pane:

**In Excel (pre-Tableau):**
- Split the raw comma-separated source into 16 individual columns using *Text to Columns*

**In Tableau (Data Source screen):**
- Converted `Date` from string → Date type
- Set `Price` → Number (Whole), renamed to **Sale Price (USD)**
- Kept `Car ID` as a String/ID field
- Set `Annual Income` → Number (Whole)
- Kept `Dealer Region` as a String dimension
- Normalized `Price` and `Annual Income` where needed for cross-record comparability

---

## 🧮 Calculated Fields

A set of derived measures were built to extend the raw dataset into an analytical model:

| Field | Formula |
|---|---|
| Net Sales | `[Price] * (1 - [Discount]/100) * (1 + [Tax Rate]/100)` |
| Gross Margin | `[Net Sales] - [Shipping Cost]` |
| Profit Margin % | `IF [Net Sales] != 0 THEN [Gross Margin] / [Net Sales] END` |
| Average Product Price | `AVG([Price])` |
| Average Discount % | `AVG([Discount]/100)` |
| Average Shipping Cost | `AVG([Shipping Cost])` |
| Return Impact | `[Net Sales] * ([Return Rate]/100)` |
| Adjusted Revenue | `[Net Sales] - [Return Impact]` |
| Inventory Value | `[Stock Level] * [Price]` |
| Profit per Product | `[Gross Margin] - [Return Impact]` |
| Profit Category | `IF [Profit per Product] > 0 THEN "Profitable" ELSE "Loss-Making" END` |
| Cost Efficiency Ratio | `IF [Net Sales] != 0 THEN [Shipping Cost] / [Net Sales] END` |
| Popularity Group | `IF [Popularity Index] >= 80 THEN "Top Performing" ELSEIF >= 50 THEN "Moderate" ELSE "Low Popularity" END` |
| Income Band | Buckets `Annual Income` into $100K bands (0–100K … 800K–900K+) |
| Auto / Manual Transmission % | `COUNT(IF [Transmission]='Auto/Manual' THEN 1 END) / COUNT([Transmission])` |
| Male / Female Buyers % | `COUNT(IF [Gender]='Male/Female' THEN 1 END) / COUNT([Gender])` |
| Vehicles Sold | `COUNTD([Car ID])` |
| Total Sales | `SUM([Sale Price (USD)])` |

**Parameters** were also created for interactivity:
- **Year Selector** — view a single year or all years
- **Transmission Type** — filter to Auto, Manual, or Both
- **Select Top N Models** — isolate the top-performing models by volume

---

## 📊 KPIs

Six headline KPIs summarize national performance at a glance:

| KPI | Value |
|---|---|
| 💰 Total Sales Revenue | **$671.5M** |
| 🚗 Vehicles Sold Count | **23,906** |
| 💲 Average Sale Price | **$28,090** |
| ⚙️ Auto Transmission Sales | **12.6K \| 52.6%** |
| 📄 Manual Transmission Sales | **11.3K \| 47.4%** |
| 👥 Gender Ratio | **Male 78.6% / Female 21.4%** |

---

## 🖼️ Dashboard Preview

**Full Sales Performance Dashboard**

![Dashboard](images/dashboard.png)

**KPI Summary Row**

![KPI Cards](images/kpi.png)

**Regional Map — Revenue by Dealer Region**

![Regional Map](images/overview.png)

The workbook also includes three additional single-purpose dashboards (KPI-only, Regional & Brand Performance, and Customer & Product Insights) and four Tableau Stories that walk a viewer from a national overview down to regional and customer-level detail.

---

## 💡 Business Insights

- Revenue and unit sales show **stable, consistent growth** across the reporting period rather than sharp swings, suggesting steady pricing strategy execution.
- There are **clear regional disparities** — Austin and Janesville dealer regions generate significantly higher revenue than Scottsdale, Greenville, Aurora, Pasco, and Middletown, pointing to localized strengths and untapped expansion opportunity elsewhere.
- **Auto transmission vehicles (52.6%)** narrowly outsell manual transmission (47.4%), signaling a gradual market shift toward automatic and hybrid vehicles.
- The customer base skews heavily toward **male buyers (78.6%)**, highlighting a potential opportunity to grow female customer engagement through targeted marketing.
- **Black, Pale White, and Red** are the dominant vehicle colors, together representing the large majority of sales — indicating conservative, mainstream color preferences among buyers.
- Sales volume is concentrated in the **highest income band (900K+)**, suggesting the current product mix or pricing may be skewed toward higher-income buyers.

---

## ✅ Recommendations

1. Investigate underperforming dealer regions (Scottsdale, Greenville, Aurora, Pasco, Middletown) for local marketing or inventory gaps.
2. Expand automatic/hybrid inventory in line with the observed transmission-type shift.
3. Develop targeted campaigns to grow the female customer segment.
4. Explore mid-income segments to diversify the buyer base beyond the top income band.
5. Use the Top N Models parameter regularly to rotate marketing focus toward consistently strong performers.

---

## 🛠️ Skills Demonstrated

- Data cleaning & preprocessing (Excel + Tableau Data Source pane)
- Calculated field design (LOD-style logic, conditional `IF`/`ELSEIF`, ratio and percentage calculations)
- Parameter-driven interactivity (year, transmission type, Top N filtering)
- KPI design and number formatting (currency, percentage)
- Dashboard layout following the **Overview → Detail → Context** design paradigm
- Geographic (map) visualization
- Dashboard actions (filter actions, highlight actions)
- Data storytelling using Tableau Story Points
- Chart selection: bar, stacked bar, donut, line, map, KPI cards

---

## 📥 Installation Guide

1. Install [Tableau Public](https://public.tableau.com/) or Tableau Desktop (free trial or licensed).
2. Download the **Car Sales Dataset** from Kaggle.
3. Open Tableau → **Connect → Text File / Excel** → select the downloaded dataset.
4. Recreate the calculated fields listed above (**Analysis → Create Calculated Field**), or explore the pre-built version directly on [Tableau Public](https://public.tableau.com/app/profile/roshini.babu5297/viz/SalesDashboard_17605611691190/Story4-CustomerProductInsights).
5. Set field types as described in the [Data Cleaning](#-data-cleaning) section.
6. Open the **Sales Performance Dashboard** sheet to explore the interactive filters and parameters.

```
interactive-sales-dashboard-tableau/
├── README.md
├── images/
│   ├── dashboard.png
│   ├── kpi.png
│   └── overview.png
└── LICENSE
```

> **Note on the workbook file:** The live, fully interactive dashboard is published on Tableau Public (see link above) — that link lets anyone explore filters, tooltips, and parameters in the browser with no download required. A `.twbx` packaged workbook is not included in this repo because it depends on a live Excel connection that breaks once separated from the original local file path; the Tableau Public link is the canonical, always-working version of this project.
>
> If you want a local copy to edit: open the live viz on Tableau Public → click **Download → Tableau Workbook** in the bottom-right toolbar, then use **File → Save As** in Tableau Desktop/Public once the data source is re-pointed to your own copy of the dataset.

---

## 🔮 Future Improvements

- Integrate predictive analytics (e.g., regression/forecasting in Python or Tableau) to project future sales trends
- Connect to a live data source or API for real-time dashboard refresh
- Add advanced customer segmentation via clustering
- Compare online vs. offline sales channels
- Expand interactivity with additional cross-filter actions and parameter-driven "what-if" scenarios

---

## 📚 References / Bibliography

- Costello, T. and Blackshear, L., 2019. *Prepare Your Data for Tableau: A Practical Guide to the Tableau Data Prep Tool.* Apress.
- Hoelscher, J. and Mortimer, A., 2018. Using Tableau to visualize data and drive decision-making. *Journal of Accounting Education*, 44, pp.49–59.
- Joshi, P.M. and Mahalle, P.N., 2022. *Data Storytelling and Visualization with Tableau: A Hands-On Approach.* CRC Press.
- Mittal, M. and Raheja, N.G., 2024. *Data Visualization and Storytelling with Tableau.* CRC Press.
- Patel, A., 2021. *Data Visualization Using Tableau.*
- Stirrup, J., Nandeshwar, A., Ohmann, A. and Floyd, M., 2016. *Tableau: Creating Interactive Data Visualizations.* Packt Publishing.
- Vasundhara, S., 2021. Data visualization view with Tableau. *Stoch Model Appl*, 25, pp.178–87.

---

## 📄 License

This repository is shared for portfolio and educational purposes. Dataset rights belong to the original Kaggle publisher.
