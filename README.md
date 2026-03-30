# FedEx Logistics Analysis Dashboard

## Overview
This project is an Excel-based logistics dashboard built from a raw FedEx shipment dataset. The goal was to take messy, unstructured data and turn it into a clean, interactive dashboard that shows key insights around shipment performance, freight costs, and vendor activity.

Before building the dashboard, I used Power Query to clean the `Fedex Dataset.csv` file and make sure there were no errors or inconsistencies that could affect the analysis. Once the data was structured properly, I built out KPIs, PivotTables, and charts to create a one-page dashboard that’s easy to read and interact with.

---

## Tools Used
- Excel  
- Power Query  
- PivotTables  
- Pivot Charts  
- Slicers  

---

## Dataset
- `Fedex Dataset.csv` (raw logistics shipment data)

---

## Data Cleaning (Power Query)
I started the project by cleaning the dataset in Power Query to make sure everything was accurate before building the dashboard.

What I did:
- Imported the raw CSV file into Power Query  
- Fixed data types across columns  
- Checked for missing or inconsistent values  
- Removed errors that could break calculations or visuals  
- Standardized the dataset so it could be used reliably in PivotTables  

This step was important because even small data issues can lead to wrong KPIs or misleading charts. Cleaning the data upfront made the dashboard much more accurate and stable.

---

## Key KPIs
I created a set of KPIs to summarize the most important logistics metrics:

- **Total Shipments** → overall shipment volume  
- **Total Freight Cost** → total transportation spend  
- **Total Commodity Value** → total value of goods shipped  
- **On-Time Delivery Rate** → % of shipments delivered on time  
- **Average Schedule Delay** → average delay across shipments  
- **Freight Cost per KG** → cost efficiency based on shipment weight  

---

## Analysis Included

### Freight Cost by Country (Top 10)
Shows which countries are driving the highest freight costs. Helps identify where most shipping spend is concentrated.

### On-Time Rate by Shipment Mode
Compares delivery performance across different shipment methods to see which ones are most reliable.

### Schedule Delay Analysis
Breaks down delays to highlight where shipments are falling behind schedule.

### Vendor Performance Analysis
Gives visibility into vendor activity and contribution to overall shipment volume.

### Monthly Freight Trend
Shows how freight activity or costs change over time to identify trends or spikes.

---

## Build Process
After cleaning the data, I built the dashboard step by step:

- Loaded cleaned data into Excel  
- Created calculated columns for KPIs  
- Built PivotTables to summarize data  
- Created charts for each analysis section  
- Added slicers to allow filtering  
- Designed a clean one-page dashboard layout  

The goal was to keep everything simple, clear, and easy to use.

---

## Dashboard Features
- One-page layout  
- KPI summary section  
- Multiple charts for analysis  
- Interactive slicers for filtering  
- Clean and readable design  

---

## Business Value
This dashboard makes it easier to understand logistics performance without digging through raw data. It helps quickly identify:

- shipping volume  
- freight cost trends  
- delivery performance  
- delay patterns  
- vendor contribution  
- cost-heavy regions  

It also reduces the need to manually analyze large datasets by consolidating key metrics and visuals into one view, making it faster to identify issues and trends.

---

## Skills Demonstrated
- Data cleaning using Power Query  
- Building dashboards in Excel  
- PivotTables and data summarization  
- Data visualization  
- Creating KPIs from raw data  
- Turning messy data into useful insights  

---

## Project Impact
- Reduced manual data analysis by consolidating multiple shipment metrics into a single dashboard  
- Improved visibility into freight cost trends, delivery performance, and vendor activity  
- Enabled faster identification of delays and high-cost regions through interactive filtering and visuals  

---
## Key Insights & Findings

After analyzing the dataset and building the dashboard, several key patterns stood out:

- The dataset included **7,745 total shipments** with a total freight spend of approximately **$67.3M**, highlighting the scale of logistics operations being analyzed.

- Overall on-time delivery rate was around **85.6%**, indicating generally strong performance, but still leaving room for improvement in reliability.

- Delivery performance varied significantly by shipment mode:
  - **Air shipments performed best (~88.9% on-time)**
  - **Truck shipments performed worst (~75.6% on-time)**
  
  This suggests a clear tradeoff between cost and reliability depending on the transportation method.

- Freight spending was highly concentrated in a few countries. The top contributors included:
  - Nigeria (~$14.1M)
  - Rwanda (~$5.9M)
  - Côte d'Ivoire (~$5.8M)
  - Zambia (~$5.5M)
  - Uganda (~$5.4M)

  This indicates that a small number of regions drive a large portion of total logistics cost.

- The average freight cost per KG was approximately **$38.33**, with noticeable variation across shipments, suggesting potential inefficiencies in shipment sizing or routing.

- Schedule delays showed variability across shipments, with patterns suggesting certain shipment types or routes contribute more heavily to delays.

---

## What This Means

- High reliance on a few countries for freight spend could present optimization opportunities or risk concentration  
- Shipment mode selection has a clear impact on delivery performance  
- Truck-based shipments may require process improvements due to lower on-time rates  
- Freight cost per KG variability suggests opportunities for cost optimization  
- The dashboard enables faster identification of these patterns compared to manual data review  

---

## Project Preview
<img width="1178" height="563" alt="Dashboard" src="https://github.com/user-attachments/assets/618a6f70-0d5d-48e0-a952-ed7e7b5c7f5e" />
---

## Final Thoughts
This project shows my ability to take raw logistics data, clean it properly, and turn it into a dashboard that’s actually useful for decision-making. It reflects the kind of work I’m interested in within supply chain and operations roles.
