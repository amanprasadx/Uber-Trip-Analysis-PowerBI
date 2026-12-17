# 🚖 Uber Trip Analysis | Power BI Dashboard

## 📌 Project Overview

The **Uber Trip Analysis** project is an interactive Power BI dashboard designed to analyze Uber trip data and understand booking trends, revenue performance, trip distance, customer behavior, and operational efficiency.

This project uses data analysis and visualization to convert raw trip records into meaningful business insights that can support better decision-making.

## 🎯 Business Problem

Uber generates a large volume of trip data every day. Analyzing this information manually can make it difficult to identify important business trends and operational challenges.

### Key Business Problems

- Difficulty tracking daily and monthly booking trends.
- Limited visibility into revenue and booking performance.
- Challenges identifying popular pickup and drop-off locations.
- Difficulty understanding customer travel patterns.
- Challenges analyzing peak booking days and hours.
- Need for better insights into vehicle and payment preferences.

## 💡 Business Solutions

This Power BI dashboard provides:

- Interactive analysis of bookings and revenue.
- Daily, weekly, and hourly booking trend analysis.
- Identification of frequent pickup and drop-off locations.
- Vehicle type and payment method analysis.
- Trip distance and trip duration analysis.
- Detailed trip-level information for further investigation.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dataset preparation |
| Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| Data Modeling | Table relationships |
| Data Visualization | Business insights |

## 📊 Key Performance Indicators (KPIs)

The dashboard tracks the following KPIs:

- Total Bookings
- Total Booking Value
- Average Booking Value
- Total Trip Distance
- Average Trip Distance
- Average Trip Time

## 🖥️ Dashboard Overview

### 1. Overview Analysis

Provides an overview of booking performance, revenue, trip distance, and average trip duration.

![Uber Overview Dashboard](Screenshots/Overview%20Analysis.png)

**Key metrics displayed:**

| KPI | Value |
|---|---:|
| Total Bookings | 64.0K |
| Total Booking Value | $922.7K |
| Average Booking Value | $14.4 |
| Total Trip Distance | 203K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 15 Min |

*These values represent the June 2024 Manhattan filter shown in the dashboard.*

### 2. Time Analysis

Analyzes booking trends across different days and time periods to understand demand patterns.

![Uber Time Analysis](Screenshots/Time%20Analysis.png)

**Key metrics displayed:**

| KPI | Value |
|---|---:|
| Total Bookings | 103.7K |
| Total Booking Value | $1.6M |
| Average Booking Value | $15.0 |
| Total Trip Distance | 349K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 16 Min |

*These values represent the June 2024, All Cities filter shown in the dashboard.*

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

### 3. Details Tab

Provides detailed trip-level information for deeper analysis.

![Uber Trip Details](Screenshots/Details%20Tab.png)

Information includes:

- Trip ID
- Pickup Date
- Vehicle Type
- Payment Type
- Passenger Count
- Trip Distance
- Booking Value
- Pickup Location
- Drop-off Location

## 🧩 Data Modeling

The project uses the following tables:

1. **Trip Details** – Main trip transaction data.
2. **Location Table** – Pickup and drop-off location information.
3. **Calendar Table** – Date-based analysis.
4. **Dynamic Measure** – Supports dynamic measure selection.

![Data Modeling](Data_Modeling/Data%20Modeling.png)

**Relationships:**

- Pickup LocationID relationship – Active.
- Drop-off LocationID relationship – Inactive.
- Calendar date relationship – Used for date analysis.
- Dynamic Measure table – Disconnected table.

## 🧮 DAX Analysis

DAX is used to create measures and perform advanced calculations.

**Important DAX functions used:**

- SUMMARIZE()
- ADDCOLUMNS()
- CALCULATE()
- USERELATIONSHIP()
- TOPN()
- CONCATENATEX()
- COUNT()

### Most Frequent Pickup Point

Identifies the most frequently used pickup locations.

![Most Frequent Pickup](DAX_Analysis/Most%20Frequent%20Pickup.png)

### Most Frequent Drop-off Point

Identifies the most frequently used drop-off locations.

![Most Frequent Drop Off](DAX_Analysis/Most%20Frequent%20Drop%20Off.png)

## 🔍 Key Business Insights

Based on the displayed dashboard results:

1. Sunday recorded the highest daily bookings at 19.2K.
2. Friday recorded the lowest daily bookings at 9.3K.
3. Uber Pay accounted for approximately 68% of payments.
4. Day trips represented approximately 66% of trips.
5. UberX recorded the highest number of vehicle bookings.

**Business Recommendations**

- Improve driver availability during high-demand periods.
- Monitor low-booking days to understand demand changes.
- Analyze popular pickup and drop-off locations for better driver allocation.
- Monitor payment preferences to improve customer convenience.
- Use trip duration and distance data to evaluate operational performance.

## 📁 Project Folder Structure

```text
Uber-Trip-Analysis-PowerBI/
│
├── README.md
├── Dashboard/
│   └── AM_Uber Trips Dashboard.pbix
├── Dataset/
│   └── Uber Trip Details.xlsx
├── Problem_Statement/
│   └── Uber Problem Statement.pptx
├── Data_Modeling/
│   └── Data Modeling.png
├── DAX_Analysis/
│   ├── Most Frequent Pickup.png
│   └── Most Frequent Drop Off.png
└── Screenshots/
    ├── Overview Analysis.png
    ├── Time Analysis.png
    └── Details Tab.png
```

## 📥 Project Files

- [Download Power BI Dashboard](Dashboard/AM_Uber%20Trips%20Dashboard.pbix)
- [Download Dataset](Dataset/Uber%20Trip%20Details.xlsx)
- [View Business Problem Statement](Problem_Statement/Uber%20Problem%20Statement.pptx)
- [View Data Model](Data_Modeling/Data%20Modeling.png)
- [View Pickup Point DAX](DAX_Analysis/Most%20Frequent%20Pickup.png)
- [View Drop-off Point DAX](DAX_Analysis/Most%20Frequent%20Drop%20Off.png)

## 🌐 Live Dashboard

**Power BI Service:** Replace this line with your published Power BI report URL after publishing.

## 👨‍💻 Author

**Aman Prasad**

- GitHub: [amanprasadx](https://github.com/amanprasadx)
- LinkedIn: [Aman Prasad](https://www.linkedin.com/in/aman-prasad-07293b212/)
- Email: amanprasad3984@gmail.com

## ⭐ Conclusion

The Uber Trip Analysis project demonstrates how Power BI, Excel, data modeling, and DAX can be used to analyze trip data and generate actionable business insights.

This project highlights practical skills in data cleaning, data modeling, KPI development, DAX calculations, and interactive dashboard creation.

**If you find this project useful, please give the repository a ⭐!**
