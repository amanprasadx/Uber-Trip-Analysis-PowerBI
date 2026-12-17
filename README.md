# 🚖 Uber Trip Analysis Dashboard | Power BI
**Developer:** Aman Prasad  
**Domain:** Transportation & Mobility Analytics  
**Tools:** Power BI | Power Query | DAX | Excel  
---
## 📌 1. Project Overview
The Uber Trip Analysis project focuses on analyzing trip-level data to understand booking trends, revenue performance, customer travel behaviour and operational efficiency.
An interactive Power BI dashboard was developed to transform raw trip data into meaningful business insights and support data-driven decision-making.
## 🎯 2. Business Problem Statement
Uber generates thousands of trip records every day, making it difficult for stakeholders to understand booking trends, revenue performance, customer travel behaviour and operational efficiency.
The project addresses the following business challenges:
- Difficulty identifying peak demand periods.
- Challenges in optimizing driver allocation.
- Limited visibility into booking and revenue performance.
- Slow decision-making due to manual reporting.
### Business Objectives
- Monitor overall booking performance.
- Analyze revenue and trip distance.
- Compare payment methods and vehicle categories.
- Identify popular pickup and drop-off locations.
- Analyze peak booking hours and days.
- Understand customer travel patterns.
---
## 📊 3. Dashboard KPI Analysis
The project contains three interactive dashboard pages.
### Dashboard 1 – Overview Analysis
**Filter Applied:** June 2024 | Manhattan
| KPI | Dashboard Value |
|---|---:|
| Total Bookings | 64.0K |
| Total Booking Value | $922.7K |
| Average Booking Value | $14.4 |
| Total Trip Distance | 203K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 15 Min |
**Visualizations:**
- Booking analysis by payment type.
- Day vs Night trip analysis.
- Vehicle type performance.
- Daily booking trends.
- Pickup and drop-off location analysis.
- Dynamic measure selection.
### Dashboard 2 – Time Analysis
**Filter Applied:** June 2024 | All Cities
| KPI | Dashboard Value |
|---|---:|
| Total Bookings | 103.7K |
| Total Booking Value | $1.6M |
| Average Booking Value | $15.0 |
| Total Trip Distance | 349K Miles |
| Average Trip Distance | 3 Miles |
| Average Trip Time | 16 Min |
**Visualizations:**
- Pickup time analysis.
- Bookings by day of the week.
- Hour vs Day heatmap.
- Peak booking hour analysis.
- Weekly demand trends.
### Daily Booking Analysis
| Day | Total Bookings |
|---|---:|
| Monday | 14.7K |
| Tuesday | 15.1K |
| Wednesday | 15.7K |
| Thursday | 11.2K |
| Friday | 9.3K |
| Saturday | 18.7K |
| Sunday | 19.2K |
**Observation:** Sunday has the highest displayed booking volume, while Friday has the lowest.
### Dashboard 3 – Details Tab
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
---
## 🛠️ 4. Tools & Technologies
| Tool | Purpose |
|---|---|
| Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| Excel | Dataset management |
| Data Modeling | Table relationships |
| Data Visualization | Business insights |
---
## 🗂️ 5. Data Modeling
The data model contains four tables:

1. Trip Details – Main transaction table.
2. Location Table – City, location and LocationID.
3. Calendar Table – Date-based analysis.
4. Dynamic Measure – Dynamic metric selection.
### Relationship Configuration
- Pickup LocationID: Active relationship.
- Drop-off LocationID: Inactive relationship.
- Calendar Table: Date relationship.
- Dynamic Measure: Disconnected table.
### Important DAX Functions
- SUMMARIZE()
- ADDCOLUMNS()
- CALCULATE()
- USERELATIONSHIP()
- TOPN()
- CONCATENATEX()
- COUNT()
### Key DAX Measures

- Most Frequent Pickup Point
- Most Frequent Drop-off Point

---
## 📈 6. Business Insights

Based on the displayed dashboard values:

1. Sunday records the highest daily booking volume at 19.2K.
2. Friday records the lowest daily booking volume at 9.3K.
3. Uber Pay represents approximately 68% of bookings in the Overview dashboard.
4. Day Trips account for approximately 66% of bookings in the Overview dashboard.
5. UberX has the highest booking volume among the displayed vehicle categories.
6. The Time Analysis dashboard shows approximately 103.7K bookings across all cities.
*Note: These observations reflect the displayed dashboard filters and figures, not independently validated results.*
---
## 📁 7. Project Folder Structure

```text
uber-trip-analysis-powerbi/
│
├── README.md
│
├── Dashboard/
│   └── Uber_Trips_Dashboard.pbix
│
├── Problem_Statement/
│   └── Uber_Problem_Statement.pptx
│
├── Data_Modeling/
│   └── Data_Modeling.webp
│
├── DAX/
│   ├── Most_Frequent_Pickup.webp
│   ├── Most_Frequent_Dropoff.webp
│   └── Location_Analysis_DAX.txt
│
└── Screenshots/
    ├── 01_Overview.webp
    ├── 02_Time_Analysis.webp
    └── 03_Details_Tab.webp
```
---
## 📂 8. Project Files & Documentation
### Power BI Dashboard
[Uber Trips Dashboard (.pbix)](./Dashboard/Uber_Trips_Dashboard.pbix)
### Business Problem Statement
[Uber Problem Statement (.pptx)](./Problem_Statement/Uber_Problem_Statement.pptx)
### Data Modeling
[Data Modeling Documentation](./Data_Modeling/Data_Modeling.webp)
### DAX Calculations
- [Most Frequent Pickup Point](./DAX/Most_Frequent_Pickup.webp)
- [Most Frequent Drop-off Point](./DAX/Most_Frequent_Dropoff.webp)
- [Location Analysis DAX Code](./DAX/Location_Analysis_DAX.txt)
### Dashboard Screenshots
- [Overview Analysis](./Screenshots/01_Overview.webp)
- [Time Analysis](./Screenshots/02_Time_Analysis.webp)
- [Details Tab](./Screenshots/03_Details_Tab.webp)
---
## 🌐 9. Live Power BI Dashboard
🚀 **[View Interactive Uber Trip Dashboard](PASTE_YOUR_LIVE_POWER_BI_LINK_HERE)**
*Replace the placeholder with your published Power BI report URL.*
---
## ⚠️ 10. Data Validation
- Check missing and duplicate records.
- Validate Trip IDs and Location IDs.
- Verify active and inactive relationships.
- Compare KPI values using consistent filters.
- Validate DAX calculations against source records.
---
## 🏁 11. Conclusion
The Uber Trip Analysis project demonstrates practical skills in Power BI dashboard development, data cleaning, DAX calculations, data modeling and business analytics.
The interactive dashboards help stakeholders understand booking performance, revenue trends, customer travel patterns and operational efficiency.
---
### 👨‍💻 Developed By
**Aman Prasad**
Data Analytics | Power BI | SQL | Python
## Connect Me 
**Gmail: amanprasad3984@gmail.com
**Linkedin: https://www.linkedin.com/in/aman-prasad-07293b212/ 

⭐ If you find this project useful, consider giving this repository a star!
