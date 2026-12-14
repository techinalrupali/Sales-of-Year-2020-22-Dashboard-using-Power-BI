# Sales-of-Year-2020-22-Dashboard-using-Power-BI

This project is an interactive Sales Analysis Dashboard created using Power BI to analyze 2020–2022 sales data and identify actionable insights related to revenue, cost, unit quantities, product categories, brands, regional performance across states, and supervisor oversight.

## 📊 Sales of Year 2020-22 Dashboard – Power BI Project

### 📌 Project Overview

The **Sales of Year 2020-22 Dashboard** is a Power BI data analytics project designed to analyze multi-year sales and cost performance across computer hardware/peripherals and generate meaningful business insights.

This dashboard provides an executive view of total sales, total cost, total quantity sold, transaction volume, state coverage, category-wise unit volume, brand revenue share, and supervisor filtering using KPI cards, bar charts, pie/donut visuals, and an interactive map.

The main objective of this project is to transform raw sales data into clear visual insights that help stakeholders track volume vs. revenue drivers, geographic reach, and operational performance from 2020 to 2022.

### 🎯 Project Objectives

* Track overall business performance across **Total Sales (99M)**, **Total Cost (76M)**, **Total Quantity (13K)**, **Transactions (5,095)**, and **States Covered (35)**.
* Analyze unit volume (`Quantity`) across all product categories from **Monitor** down to **Printer**.
* Evaluate geographic revenue distribution across Indian states using a **Sum of Sales by State** map.
* Compare revenue share across major hardware and component brands via **Total_Sales by Brand**.
* Enable interactive filtering by **Supervisor** (Aadil Khan, Aarvi Gupta, Advika Joshi, Ajay Sharma, Roshan Kumar, Vijay Singh, and additional team members).
* Identify high-volume vs. high-value product and brand dynamics to support inventory, pricing, and regional sales strategy.

### 🛠️ Tools & Technologies Used

* Microsoft Power BI Desktop
* Power BI KPI Cards & Interactive Slicers / Visual Filters
* Column Charts, Map Visuals & Share/Pie Visuals
* Data Cleaning and Data Modeling
* Exploratory Data Analysis (EDA)
* Data Visualization & Insight Generation

### 📊 Dashboard KPIs

The dashboard includes the following key performance indicators:

| KPI | Value |
| :--- | :--- |
| Total_Sales | 99M |
| Total_Cost | 76M |
| Total_Quantity | 13K |
| Transaction (`Transactiion`) | 5,095 |
| Total_State | 35 |

### 📈 Dashboard Visualizations

The dashboard contains four core analytical views plus supervisor selector controls:

1. **Supervisor Selector Panel**: Displays supervisors with profile portraits (including Aadil Khan, Aarvi Gupta, Advika Joshi, Ajay Sharma, Roshan Kumar, and Vijay Singh) to filter/inspect sales performance.
2. **Quantity by Category Wise**: Compares unit quantities sold across 12 categories (`Monitor`, `Mouse`, `CPU`, `Graphic Card`, `Keyboard`, `Cabinet`, `HDD`, `SSD`, `RAM`, `MotherBoard`, `Computer Case`, `NIC`, and `Printer` — 13 items shown along the axis).
3. **Sum of Sales by State**: Plots sales concentration geographically across India using proportional map markers.
4. **Total_Sales by Brand**: Shows percentage sales share across brands including `Intel`, `Samsung`, `Dell`, `Nvidia`, `Western Digital`, `Acer`, `Gigabyte`, `Hynix`, `Seagate`, `MSI`, and `Asus`.

### 🔍 Key Insights

* **Strong Top-Line & Gross Margin Cushion**: Total sales reached **99M** against a total cost of **76M** (an implied **~23M** gross margin gap, or **~23.2%** gross margin on sales), across **13K** units and **5,095** transactions.
* **High Average Order Value & Unit Price**: Across **5,095** transactions and **13K** units, average order value is roughly **~19.4K** and average unit realization is roughly **~7.6K** per unit—indicating bulk/B2B or higher-ticket hardware orders.
* **Broad Geographic Footprint**: Sales span **35 states**, with visible clusters in northern/central, western, and southern regions of India on the map.
* **Category Volume Leaders vs. Long Tail**: **Monitor (1,843)**, **Mouse (1,496)**, and **CPU (1,450)** lead unit volume, followed closely by **Graphic Card (1,155)**, **Keyboard (1,142)**, **Cabinet (1,140)**, **HDD (1,119)**, and **SSD (1,103)**.
* **Steep Drop-Off After Core Peripherals & Storage**: Unit volume drops sharply after SSD (**1,103**) to **RAM (743)** and then below 400 units for **MotherBoard (385)**, **Computer Case (379)**, **NIC (359)**, and **Printer (357)**.
* **Balanced Multi-Brand Revenue Mix**: Brand revenue share is fairly distributed rather than controlled by a single brand, with the top slices around **18.89%**, **16.28%**, **14.34%**, and **13.21%** (totalling **~62.72%** across the top four segments), followed by **8.11%**, **6.6%**, **5.93%**, **5.58%**, **4.87%**, and **2.97%**.
* **Supervisor-Driven Accountability**: Multiple supervisors—including **Aadil Khan**, **Aarvi Gupta**, **Advika Joshi**, **Ajay Sharma**, **Roshan Kumar**, and **Vijay Singh**—are surfaced for team-level performance tracking.

### 📂 Project Files

* `Sales of Year 2020-22 Dashboard.pbix` – Power BI report file containing the data model, visuals, and interactive dashboard.
* `Sales of Year 2020-22 Dashboard.jpg` – Snapshot/image export of the completed Power BI dashboard.
* `README.md` – Documentation covering project overview, objectives, KPIs, visuals, insights, schema, and usage steps.

### 🗂️ Dataset Columns

*Note: Exact column names may vary slightly depending on your source table; below are the core fields reflected in the dashboard.*

| Column Name | Description |
| :--- | :--- |
| `Order_Date` / `Year` | Date or year of the sale (covering 2020–2022) |
| `Supervisor` | Name of the sales supervisor managing the account/team |
| `Category` | Product category (e.g., Monitor, Mouse, CPU, Graphic Card, SSD, RAM) |
| `Brand` | Manufacturer/brand name (e.g., Intel, Samsung, Dell, Nvidia, MSI, Asus) |
| `State` | Indian state where the sale occurred (35 states total) |
| `Quantity` | Number of units sold (`13K` total) |
| `Sales` | Revenue/sales amount (`99M` total) |
| `Cost` | Cost of goods/sold amount (`76M` total) |
| `Transaction_ID` | Unique identifier for each transaction (`5,095` total) |

### 💡 Skills Demonstrated

* Data Cleaning and Data Transformation
* Data Modeling & Dimensional Thinking
* Exploratory Data Analysis (EDA)
* KPI Card & Executive Dashboard Design
* Geospatial & Categorical Data Visualization
* Business & Revenue Insight Generation
* Analytical Storytelling

### 🚀 How to Use This Project

1. Download or clone this repository to your local machine.
2. Open the `.pbix` file in **Microsoft Power BI Desktop** (or view the dashboard image/published report).
3. Select a **Supervisor** or interact with visuals to cross-filter quantities, state sales, and brand shares.
4. Review the KPI cards and charts to compare volume drivers against revenue and cost.

### 🧑‍💻 Author

**Rupali Birajdar**  
Aspiring Data Analyst | Power BI | Excel | SQL | Python | Tableau
