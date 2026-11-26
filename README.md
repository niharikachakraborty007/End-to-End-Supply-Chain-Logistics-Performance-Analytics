# End-to-End Supply Chain & Logistics Performance Analytics
### Power BI | DataCo SMART Supply Chain Dataset

## Project Overview

This project analyses supply chain and logistics performance using the DataCo SMART Supply Chain dataset. The objective is to transform raw transactional data into an interactive business intelligence solution that helps evaluate sales performance, delivery efficiency, product profitability, customer behaviour and geographical performance.

The project follows an end-to-end analytics workflow, covering data cleaning, transformation, data modelling, DAX measure development and interactive dashboard design using Power BI.

## Power BI Dashboard

**[Download the Interactive Power BI Report (.pbix) – Version 1.0](https://github.com/niharikachakraborty007/End-to-End-Supply-Chain-Logistics-Performance-Analytics/releases/tag/v1.0)**

Download the report, open it using Power BI Desktop, and explore the four interactive dashboard pages.

## Business Objectives

- Monitor overall sales, profit and order performance.
- Evaluate delivery performance and identify logistics inefficiencies.
- Analyse shipping modes, delivery delays and shipping risks.
- Identify high-performing product categories and products.
- Understand customer segments and geographical sales distribution.
- Provide actionable visibility into supply chain performance through interactive reporting.

## Dataset Overview

- **Dataset:** DataCo SMART Supply Chain Dataset
- **Original records:** 180,519
- **Original columns:** 53
- **Final fact table records:** 180,519
- **Final fact table columns:** 42
- **Distinct orders:** 65,752
- **Distinct products:** 118
- **Distinct customers:** 20,652

The dataset contains order-level and order-item-level information, product details, customer information, shipping data and geographical attributes.

## Tools and Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modelling
- Star Schema

## Data Preparation and Modelling

Data preparation was performed in Power Query.

Key activities included:

- Removed personally identifiable and unnecessary columns.
- Eliminated redundant fields and duplicate information.
- Standardised data types, including identifier fields.
- Created date-only fields for order and shipping dates.
- Generated a composite geographical key to connect location records.
- Created dimension tables and removed duplicate dimension records.
- Built a calendar table with year, month, quarter and weekday attributes.

### Data Model

The model uses a star-schema approach, with the transactional fact table connected to dimension tables.

**Fact table**
- DataCoSupplyChainDataset

**Dimension tables**
- DimDate
- DimProduct
- DimCustomer
- DimLocation

The date dimension supports order-date analysis through an active relationship and shipping-date analysis through an inactive relationship.

## Key Performance Indicators

The project includes DAX measures to monitor:

- Total Sales
- Total Profit
- Total Orders
- Profit Margin %
- Average Order Value
- Average Items per Order
- Late Delivery Rate
- On-Time Delivery Rate
- Average Delivery Days
- Shipping Performance Gap
- High-Risk Orders
- Month-over-Month Sales Growth
- Year-to-Date Sales
- Previous Year Sales

## Dashboard Pages

### 1. Executive Overview

Provides a consolidated view of business performance through sales, profitability, order volume and delivery KPIs.

Includes:
- Executive KPI cards
- Monthly Sales and Profit Trend
- Annual Profit Trend
- Delivery Status Distribution

### 2. Delivery & Logistics Performance

Evaluates delivery efficiency and shipping performance.

Includes:
- Shipping Mode Performance
- Actual vs Scheduled Shipping Days
- Monthly Late Delivery Rate Trend
- High-Risk Orders by Shipping Mode

### 3. Product & Category Analytics

Examines product and category contribution to sales and profitability.

Includes:
- Top 10 Product Categories by Sales
- Top 10 Product Categories by Profit
- Sales Contribution by Product Category
- Top 15 Products by Sales with profitability metrics

### 4. Geographical & Customer Analytics

Explores customer segments and geographical sales distribution.

Includes:
- Top 10 Countries by Sales
- Customer Segment Distribution
- Customer Segment Performance
- Top 10 Customers by Sales
- Sales Contribution by Region

## Dashboard Preview

### Executive Overview
![Executive Overview](images/01-executive-overview.png)

### Delivery & Logistics Performance
![Delivery and Logistics Performance](images/02-delivery-logistics.png)

### Product & Category Analytics
![Product and Category Analytics](images/03-product-category.png)

### Geographical & Customer Analytics
![Geographical and Customer Analytics](images/04-geographical-customer.png)

## Key Analytical Findings

- Late delivery accounts for approximately 54.83% of order-item records.
- The explicitly recorded on-time delivery rate is approximately 17.84%.
- Average actual delivery time is approximately 3.50 days.
- The difference between average actual and scheduled shipping time is approximately 0.57 days.
- The Consumer segment represents approximately 51.89% of the distribution shown in the Customer Segment Distribution visual.
- The high-risk order measure identifies 36,048 distinct orders.

## Interactivity and Reporting Features

- Synchronized year slicers across dashboard pages.
- Product category filtering.
- Cross-filtering between visualisations.
- Four interactive analytical pages with synchronized slicers and cross-filtering.
- KPI cards and contextual tooltips.
- Top N analysis for products, categories, countries and customers.

## Dataset Attribution

This project uses the DataCo SMART Supply Chain dataset.

**Original publication:** Fabian Constante, Fernando Silva and António Pereira (2019).

**Source:** [Mendeley Data – DataCo SMART Supply Chain for Big Data Analysis](https://data.mendeley.com/datasets/8gx2fvg2k6/5)

**DOI:** 10.17632/8gx2fvg2k6.5

The dataset is credited to its original publishers. All data preparation, modelling, DAX calculations and dashboard development in this project were performed as part of this independent analytics project.

## Project Outcome

The project demonstrates the application of Power BI to an end-to-end supply chain analytics use case, combining data preparation, dimensional modelling, DAX calculations and interactive reporting.

It provides a structured view of operational and commercial performance, helping users explore delivery inefficiencies, sales contribution, profitability and customer distribution.

---

**Tools:** Power BI Desktop | Power Query | DAX | Data Modelling

**Project Type:** End-to-End Business Intelligence / Supply Chain Analytics
