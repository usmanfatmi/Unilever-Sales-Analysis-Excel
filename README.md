# Unilever Sales Performance Analysis | Microsoft Excel

## Project Overview

This project presents a comprehensive analysis of Unilever's sales performance from 2022 to 2024 using Microsoft Excel. The analysis focuses on identifying revenue trends, evaluating product performance, understanding regional and channel distribution, and examining promotional sales patterns.

An interactive Excel dashboard was developed to transform 190,757 sales records into actionable business insights and support data-driven decision-making.

This project was completed as part of the Data Analytics with Generative AI program at PW Skills (Offline Batch).

---

## Dashboard Preview

![Unilever Sales Performance Dashboard](dashboard.png)

[Download Interactive Excel Dashboard](Unilever_Sales_Analysis.xlsx)

---

## Business Objectives

- Evaluate overall sales performance and year-over-year revenue growth.
- Identify top-performing product categories, brands, and SKUs.
- Analyze monthly and yearly sales trends.
- Assess regional revenue distribution.
- Compare performance across different sales channels.
- Examine promotional and non-promotional sales contributions.
- Develop actionable recommendations based on analytical findings.

---

## Dataset Overview

| Attribute | Details |
|-----------|---------|
| Dataset | Unilever Sales Dataset |
| Analysis Period | 2022–2024 |
| Total Records | 190,757 |
| Original Columns | 14 |
| Product Categories | 5 |
| Sales Channels | 3 |
| Regions | 3 |
| File Format | Microsoft Excel (.xlsx) |

The dataset contains transaction-level information related to products, pricing, sales channels, inventory, promotions, delivery, and sales quantities.

---

## Tools and Techniques

| Tools and Techniques | Application |
|----------------------|-------------|
| Microsoft Excel | Data processing and analysis |
| Excel Formulas | Calculated fields and business metrics |
| Pivot Tables | Data aggregation and summarization |
| Pivot Charts | Visual representation of sales trends |
| Slicers | Interactive data filtering |
| KPI Cards | Performance monitoring |
| Data Cleaning | Data quality assessment |
| Dashboard Development | Interactive business reporting |

---

## Data Preparation

The following steps were performed to prepare the dataset for analysis:

- Reviewed data quality and consistency.
- Validated date formats and numerical data types.
- Created additional calculated columns for analysis.
- Extracted year and month information from transaction dates.
- Calculated revenue using unit price and units sold.
- Identified and retained three negative units-sold records due to insufficient business context.
- Created Pivot Tables to summarize business performance.
- Developed an interactive dashboard using Pivot Charts and Slicers.

### Key Calculations

| Metric | Calculation |
|--------|-------------|
| Revenue | Unit Price × Units Sold |
| Total Revenue | Sum of Revenue |
| Total Units Sold | Sum of Units Sold |
| YoY Sales Growth | ((Current Year Revenue − Previous Year Revenue) / Previous Year Revenue) × 100 |
| Revenue Contribution | (Individual Revenue / Total Revenue) × 100 |

---

## Key Performance Indicators

| Performance Metric | Result |
|--------------------|--------|
| Total Revenue | ₹1,99,51,300.58 |
| Total Units Sold | 37,99,824 |
| YoY Sales Growth (2024 vs 2023) | -1.05% |
| Highest Revenue Category | Yogurt |
| Highest Revenue Brand | SnBrand2 |
| Highest Revenue SKU | YO-029 |

---

## Annual Sales Performance

| Year | Total Revenue | Units Sold |
|------|---------------|------------|
| 2022 | ₹31,66,961.51 | 6,04,945 |
| 2023 | ₹84,36,253.56 | 16,05,008 |
| 2024 | ₹83,48,085.51 | 15,89,871 |
| **Total** | **₹1,99,51,300.58** | **37,99,824** |

Revenue declined by ₹88,168.05 in 2024 compared to 2023, representing a year-over-year decrease of approximately 1.05%.

The dataset begins on January 21, 2022. Annual comparisons involving 2022 should therefore be interpreted with caution.

---

## Dashboard Components

The interactive dashboard consists of seven analytical visualizations.

| Visualization | Business Purpose |
|---------------|------------------|
| Monthly Revenue and Units Sold Trend | Identify sales patterns and seasonal variations |
| Category-wise Revenue | Evaluate product category performance |
| Brand Performance | Identify leading revenue-generating brands |
| Regional Revenue Distribution | Compare geographical performance |
| Sales Channel Distribution | Evaluate channel-wise revenue contribution |
| Promotional Analysis | Compare promotional and non-promotional revenue |
| Top 20 SKUs by Revenue | Identify high-performing products |

### Interactive Filters

- Year
- Brand
- Product Category
- Sales Channel
- Region
- Promotion Flag

These filters enable users to explore sales performance across multiple business dimensions.

---

## Key Business Insights

### 1. Revenue Performance

Total revenue across the analysis period reached ₹1,99,51,300.58.

Revenue declined by 1.05% in 2024 compared to 2023. Although the first four months of 2024 recorded higher revenue than the corresponding months of 2023, revenue remained lower from May through December.

July recorded the largest year-over-year monthly revenue decline of ₹90,754.81.

### 2. Category Performance

Yogurt emerged as the highest revenue-generating category, contributing approximately 41.23% of total revenue.

Its substantial contribution highlights the importance of maintaining product availability and monitoring demand within this category.

### 3. Brand Performance

SnBrand2 was the highest revenue-generating brand, contributing approximately ₹28,60,430.84 in revenue.

Analyzing its product mix and sales distribution may help identify opportunities to improve the performance of other brands.

### 4. Regional Performance

| Region | Revenue Contribution |
|--------|----------------------|
| PL-South | 33.41% |
| PL-North | 33.40% |
| PL-Central | 33.19% |

Revenue was distributed almost equally across all three regions, indicating limited geographical concentration.

### 5. Sales Channel Performance

| Sales Channel | Revenue Contribution |
|---------------|----------------------|
| Retail | 33.36% |
| E-commerce | 33.35% |
| Discount | 33.29% |

All three sales channels contributed nearly equally to overall revenue.

### 6. Promotional Analysis

| Promotion Status | Revenue Contribution |
|------------------|----------------------|
| Promotional | 25.57% |
| Non-Promotional | 74.43% |

Non-promotional transactions accounted for the majority of total revenue. Additional campaign and discount information would be required to evaluate promotional effectiveness.

### 7. SKU Performance

YO-029 was the highest revenue-generating SKU, contributing approximately ₹9,31,878.44 in revenue.

Monitoring the availability and demand patterns of leading SKUs can support inventory planning and product assortment decisions.

---

## Business Insights and Recommendations

![Business Insights and Recommendations](insights.png)

---

## Strategic Recommendations

### Revenue Growth

Investigate the decline in revenue during the second half of 2024 by examining monthly sales volume, product mix, and inventory availability.

### Product Management

Prioritize inventory availability for high-performing categories and SKUs while reviewing the performance of lower-contributing products.

### Brand Performance

Analyze the product portfolio and distribution strategies of leading brands to identify potential improvement opportunities for underperforming brands.

### Regional Strategy

Maintain balanced regional coverage while identifying category-level and product-level growth opportunities within individual regions.

### Channel Optimization

Evaluate sales channel efficiency using additional operational costs, customer acquisition costs, and profitability metrics when available.

### Promotional Strategy

Compare promotional and non-promotional performance across similar products and time periods. Incorporate campaign costs and discount information to assess promotional effectiveness.

### Inventory Planning

Use historical monthly sales patterns to improve demand planning and reduce potential stock shortages.

---

## Data Limitations

- Three records containing negative units sold were retained because their business meaning could not be verified.
- Cost and profit information was unavailable, limiting profitability analysis.
- Promotional flags alone cannot establish the causal impact of promotional campaigns.
- The dataset begins on January 21, 2022, limiting full-year comparisons for that year.

---

## Repository Structure

| File | Description |
|------|-------------|
| [Sales_Dataset.xlsx](Sales_Dataset.xlsx) | Original sales dataset |
| [Unilever_Sales_Analysis.xlsx](Unilever_Sales_Analysis.xlsx) | Complete Excel analysis and interactive dashboard |
| [dashboard.png](dashboard.png) | Sales performance dashboard preview |
| [insights.png](insights.png) | Business insights and recommendations |
| [README.md](README.md) | Project documentation |

---

## How to Use

1. Download the Excel workbook from this repository.
2. Open the workbook using Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the interactive slicers to explore different business dimensions.
5. Review the Pivot Tables for detailed analysis.
6. Navigate to the Insights worksheet to review business recommendations.

---

## Skills Demonstrated

- Data Cleaning and Validation
- Data Transformation
- Exploratory Data Analysis (EDA)
- Pivot Tables and Pivot Charts
- Interactive Dashboard Development
- Key Performance Indicator Development
- Data Visualization
- Sales Performance Analysis
- Business Intelligence
- Analytical Problem Solving
- Data Storytelling
- Data-Driven Decision Making

---

## Project Conclusion

This project demonstrates the application of Microsoft Excel in analyzing large sales datasets and developing interactive business intelligence dashboards.

The analysis identified key revenue contributors, sales performance trends, regional distribution patterns, and opportunities for further investigation.

The dashboard provides a centralized reporting solution for monitoring business performance and supporting informed business decisions.

---

## Acknowledgement

This project was completed as part of the Data Analytics with Generative AI program at PW Skills (Offline Batch).

The dataset was used for educational and portfolio purposes.

---

## Author

**Usman Fatmi**

Aspiring Data Analyst | B.Com Student | Data Analytics with Generative AI – PW Skills

College of Commerce, Arts & Science, Patna  
Patliputra University

**Technical Skills:** Microsoft Excel, SQL, PostgreSQL, Python, NumPy, Pandas and Power BI

[LinkedIn](https://www.linkedin.com/in/usman-fatmi-704a622a3/) | [GitHub](https://github.com/usmanfatmi)