# 🚖 Uber Trip Analysis Dashboard | Power BI

**Developer:** Aman Prasad  
**Domain:** Transportation & Mobility Analytics  
**Tools:** Power BI | Power Query | DAX | Microsoft Excel

---

## 📌 1. Project Overview

The Uber Trip Analysis project focuses on analyzing trip-level data to understand booking trends, revenue performance, customer travel behaviour, and operational efficiency.

An interactive Power BI dashboard was developed to transform raw trip data into meaningful business insights and support data-driven decision-making.

## 🎯 2. Business Problem Statement

Uber generates thousands of trip records, making it difficult for stakeholders to understand booking trends, revenue performance, customer travel behaviour, and operational efficiency.

### Key Business Challenges

- Difficulty identifying peak demand periods.
- Challenges in optimizing driver allocation.
- Limited visibility into booking and revenue performance.
- Slow decision-making due to manual reporting.
- Difficulty identifying popular pickup and drop-off locations.

### Business Objectives

- Monitor overall booking performance.
- Analyze revenue and trip distance.
- Compare payment methods and vehicle categories.
- Identify popular pickup and drop-off locations.
- Analyze peak booking hours and days.
- Understand customer travel patterns.

## 📊 3. Dashboard Preview

### Dashboard 1 – Overview Analysis

![Uber Trip Overview Dashboard](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Overview%20Analysis.png)

**Filter Applied:** June 2024 | Manhattan

| KPI | Dashboard Value |
|---|---:|
| Total Bookings | 64.0K |
| Total Booking Value | $922.7K |
| Average Booking Value | $14.4 |
| Total Trip Distance | 203K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 15 Min |

**Key Analysis:**
- Booking analysis by payment type.
- Day vs. Night trip analysis.
- Vehicle type performance.
- Daily booking trends.
- Pickup and drop-off location analysis.
- Dynamic measure selection.

### Dashboard 2 – Time Analysis

![Uber Trip Time Analysis Dashboard](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Time%20Analysis.png)

**Filter Applied:** June 2024 | All Cities

| KPI | Dashboard Value |
|---|---:|
| Total Bookings | 103.7K |
| Total Booking Value | $1.6M |
| Average Booking Value | $15.0 |
| Total Trip Distance | 349K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 16 Min |

**Daily Booking Analysis**

| Day | Total Bookings |
|---|---:|
| Monday | 14.7K |
| Tuesday | 15.1K |
| Wednesday | 15.7K |
| Thursday | 11.2K |
| Friday | 9.3K |
| Saturday | 18.7K |
| Sunday | 19.2K |

**Key Analysis:**
- Pickup time analysis.
- Bookings by day of the week.
- Hour vs. Day heatmap.
- Peak booking hour analysis.
- Weekly demand trends.

### Dashboard 3 – Details Tab

![Uber Trip Details Dashboard](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Details%20Tab.png)

Provides detailed trip-level information:

- Trip ID
- Pickup Date
- Vehicle Type
- Payment Type
- Passenger Count
- Trip Distance
- Booking Value
- Pickup Location
- Drop-off Location

## 🛠️ 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| Microsoft Excel | Dataset management |
| Data Modeling | Table relationships |
| Data Visualization | Business insights |

## 🧩 5. Data Modeling

The data model contains four tables:

1. **Trip Details** – Main transaction table.
2. **Location Table** – City, location, and LocationID.
3. **Calendar Table** – Date-based analysis.
4. **Dynamic Measure** – Dynamic metric selection.

### Data Model Preview

![Uber Data Modeling](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Data%20Modeling.png)

### Relationship Configuration

- Pickup LocationID: Active relationship.
- Drop-off LocationID: Inactive relationship.
- Calendar Table: Date relationship.
- Dynamic Measure: Disconnected table.

## 🧮 6. DAX Analysis

Important DAX functions used:

- `SUMMARIZE()`
- `ADDCOLUMNS()`
- `CALCULATE()`
- `USERELATIONSHIP()`
- `TOPN()`
- `CONCATENATEX()`
- `COUNT()`

### Most Frequent Pickup Point

![Most Frequent Pickup Point](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Most%20Frequent%20Pickup.png)

Identifies the most frequently used pickup locations.

### Most Frequent Drop-off Point

![Most Frequent Drop Off Point](https://raw.githubusercontent.com/amanprasadx/Uber-Trip-Analysis-PowerBI/main/Most%20Frequent%20Drop%20Off.png)

Identifies the most frequently used drop-off locations.

## 📈 7. Business Insights

Based on the displayed dashboard values:

1. Sunday records the highest daily booking volume at 19.2K.
2. Friday records the lowest daily booking volume at 9.3K.
3. Uber Pay represents approximately 68% of bookings in the Overview dashboard.
4. Day Trips account for approximately 66% of bookings in the Overview dashboard.
5. UberX has the highest booking volume among the displayed vehicle categories.

### Business Recommendations

- Improve driver availability during high-demand periods.
- Monitor low-booking days to understand demand changes.
- Analyze popular pickup and drop-off locations.
- Monitor payment preferences to improve customer convenience.
- Use trip duration and distance data to evaluate operational performance.

*Note: These observations reflect the displayed dashboard filters and figures.*

## 📁 8. Project Folder Structure

```text
Uber-Trip-Analysis-PowerBI/
│
├── README.md
├── AM_Uber Trips Dashboard.pbix
├── Data Modeling.png
├── Details Tab.png
├── Most Frequent Drop Off.png
├── Most Frequent Pickup.png
├── Overview Analysis.png
├── Time Analysis.png
├── Uber Problem Statement.pptx
└── Uber Trip Details.xlsx
```

## 📥 9. Project Files & Downloads

| Project Resource | Link |
|---|---|
| Power BI | https://github.com/amanprasadx/Uber-Trip-Analysis-PowerBI/raw/refs/heads/main/AM_Uber%20Trips%20Dashboard.pbix?utm_source=chatgpt.com
| Excel Dataset | [Download Excel](Uber%20Trip%20Details.xlsx) |
| Business Problem Statement | [View PPTX](Uber%20Problem%20Statement.pptx) |
| Data Model | [View Image](Data%20Modeling.png) |
| Most Frequent Pickup | [View Image](Most%20Frequent%20Pickup.png) |
| Most Frequent Drop-off | [View Image](Most%20Frequent%20Drop%20Off.png) |
| Overview Dashboard | [View Image](Overview%20Analysis.png) |
| Time Analysis Dashboard | [View Image](Time%20Analysis.png) |
| Details Dashboard | [View Image](Details%20Tab.png) |

## 🌐 10. Live Power BI Dashboard

Add your published Power BI Service report link here after publishing:

**[View Interactive Uber Trip Dashboard](PASTE_YOUR_PUBLISHED_POWER_BI_URL_HERE)**

## 🏁 11. Conclusion

The Uber Trip Analysis project demonstrates practical skills in Power BI dashboard development, data cleaning, DAX calculations, data modeling, and business analytics.

The interactive dashboards help stakeholders understand booking performance, revenue trends, customer travel patterns, and operational efficiency.

---

## 👨‍💻 Developed By

**Aman Prasad**

- GitHub: https://github.com/amanprasadx
- LinkedIn: https://www.linkedin.com/in/aman-prasad-07293b212/
- Email: amanprasad3984@gmail.com

⭐ If you find this project useful, please consider giving this repository a star!
