# FestRide Competitive Analytics Dashboard (2025)

## 📌 The Business Challenge
FestRide operates in Ghana's highly competitive ride-hailing market, dominated by four major players: **Bolt**, **Uber**, **Shaxi**, and **Yango**. Leadership needs data-driven insights to strengthen its competitive strategy. This project delivers an interactive **Competitive Analytics Dashboard** in Microsoft Excel covering **January to December 2025**.

---

## 🎯 Project Objectives
1. **Industry Overview:** Display industry-wide Total Revenue, Total Bookings, and Active Drivers across all competitors.
2. **Revenue Market Share:** Show each competitor's percentage share of total industry revenue.
3. **Booking Market Share:** Show each competitor's percentage share of total bookings.
4. **Monthly Trends:** Track how revenue and booking volumes change month by month throughout 2025.
5. **Competitor Comparison:** Compare Bolt, Uber, Shaxi, and Yango side by side on total revenue, total bookings, and active driver count.

---

## 📊 Key KPIs Tracked
| KPI | Description |
| :--- | :--- |
| **Total Revenue** | Money generated across all four competitors; shows who earns the most. |
| **Total Bookings** | Rides completed industry-wide; shows who holds the highest volume. |
| **Active Drivers** | Drivers available across all platforms; indicates operational capacity. |
| **Market Share** | Each competitor's percentage of total revenue and total bookings. |

---

## 🖥️ Dashboard Preview
![FestRide Competitive Analysis Dashboard](excel-dashboard.png)

### Dashboard Features
- **Interactive Slicers:** Filter by **Month (Jan–Dec)** across the dashboard and toggle by **Company (Bolt, Shaxi, Uber, Yango)** on the monthly trend chart.
- **Competitor Scorecards:** Side-by-side metrics for Total Revenue, Total Bookings, and Active Drivers.
- **Market Leaders Charts:** Horizontal bar charts comparing revenue and booking share across all four competitors.
- **Revenue & Bookings by Month:** Combo chart tracking monthly performance trends throughout 2025.

---

## 📂 Dataset Overview
The workbook (`Dataset.xlsx`) is structured into three sheets:
- **`Dataset`:** Raw monthly data for each competitor with columns:
  - `Month`, `Company`, `Total_Rides`, `Total_Revenue`, `Avg_Fare`, `Avg_Rating`, `Active_Drivers`, `Avg_Driver_Earnings`
- **`Analysis`:** Pivot tables and supporting calculations powering the dashboard.
- **`Dashboard V1`:** The interactive executive dashboard.

![Dataset Preview](./dataset_2.jpg)

---

## 🚀 How to Use
1. Download `Dataset.xlsx` from this repository.
2. Open it in **Microsoft Excel** (enable content/editing if prompted).
3. Use the **Month** and **Company** slicers on the `Dashboard V1` tab to explore specific timeframes and competitors.

---

## 🛠️ Tools Used
- **Microsoft Excel** (Tables, PivotTables, Power Pivot, Slicers, Combo Charts, Bar Charts)
