# Customer Data Analysis – Power BI Dashboard

An end-to-end retail customer data analysis project using Microsoft Power BI, covering approximately 99K transactions across 10 shopping malls in Istanbul, Turkey, from 2021 to 2023.

The project focuses on customer shopping behaviour, sales performance, product categories, payment preferences, and demographic analysis through an interactive 3-page dashboard.

## 1. Project Overview

**Objective:** Analyze customer purchasing patterns and sales performance to identify business trends and provide actionable recommendations.

**Dataset:** Retail transaction data containing customer, product, payment, date, and shopping mall information.

**Tools & Technologies:**
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Data Cleaning and Transformation
- Data Visualization

**Currency:** Turkish Lira (TL)

## 2. Dataset Information

The dataset contains approximately 99,457 transaction records.

| Column | Description |
|---|---|
| invoice_no | Invoice number |
| customer_id | Unique customer identifier |
| age | Customer age |
| gender | Customer gender |
| category | Product category |
| quantity | Number of units purchased |
| price | Product price in TL |
| payment_method | Payment method |
| invoice_date | Transaction date |
| shopping_mall | Shopping mall name |

## 3. Power BI Dashboard

The project consists of three interactive dashboard pages.

### Page 1 – Executive Summary

![Executive Summary](screenshots/page1.png)

This dashboard provides an overview of overall business performance.

**Key KPIs:**
- Total Revenue: 251.51M TL
- Total Transactions: 99K
- Average Transaction Value: 2.53K TL

**Visualizations:**
- Total Revenue by Category
- Total Revenue by Year and Quarter
- Year and Quarter slicers

**Key Finding:** Clothing, Shoes, and Technology are the top three revenue-generating categories.

### Page 2 – Customer Insights

![Customer Insights](screenshots/page2.png)

This page analyzes customer demographics and purchasing behaviour.

**Visualizations:**
- Total Customers by Gender
- Customer Count by Age Group
- Average Transaction Value by Age Group
- Total Revenue by Gender
- Total Revenue by Age Group
- Total Quantity Sold by Age Group

**Key Findings:**
- Female customers represent approximately 60% of customers.
- Male customers represent approximately 40%.
- The 51+ age group has the highest customer count.
- The 51+ age group leads in revenue and units sold.
- The 36–50 age group has the highest average transaction value.

### Page 3 – Category & Payment Analysis

![Category and Payment Analysis](screenshots/page3.png)

This page focuses on product category performance and payment behaviour.

**Visualizations:**
- Total Quantity Sold by Gender
- Payment Method Distribution
- Payment Method by Gender
- Payment Method by Age Group
- Revenue by Category and Gender
- Revenue by Category and Age Group
- Revenue by Shopping Mall

**Key Findings:**
- Cash is the most commonly used payment method.
- Female customers contribute a higher share of revenue.
- Category distribution is broadly similar across gender and age groups.
- Mall of Istanbul and Kanyon are among the leading malls by revenue.

## 4. Key Business Insights

| Metric | Result |
|---|---:|
| Total Revenue | 251.51M TL |
| Total Transactions | 99K |
| Average Transaction Value | 2.53K TL |
| Female Revenue | 150.21M TL |
| Male Revenue | 101.3M TL |
| Female Units Sold | 178,659 |
| Male Units Sold | 120,053 |
| Highest Revenue Age Group | 51+ |
| Highest Revenue Category | Clothing |

### Category-wise Revenue

| Category | Revenue |
|---|---:|
| Clothing | 114M TL |
| Shoes | 67M TL |
| Technology | 58M TL |
| Cosmetics | 7M TL |
| Toys | 4M TL |

### Age Group Analysis

The 51+ age group is the strongest customer segment, leading in:
- Customer Count: 36,101
- Quantity Sold: 108,534 units
- Revenue: Approximately 91M TL

### Payment Method Distribution

- Cash: Approximately 45%
- Credit Card: Approximately 35%
- Debit Card: Approximately 20%

## 5. Business Recommendations

Based on the analysis, the following recommendations can help improve business performance:

1. **Focus on Top Categories:** Prioritize inventory and marketing strategies for Clothing, Shoes, and Technology.
2. **Customer Retention:** Develop loyalty programs and targeted offers for the 51+ customer segment.
3. **Gender-Based Marketing:** Design targeted campaigns based on observed purchasing patterns.
4. **Payment Optimization:** Maintain reliable cash and card payment facilities while testing digital payment incentives.
5. **Shopping Mall Performance:** Compare mall performance using revenue, customer footfall, conversion rates, and category demand.
6. **Category Expansion:** Test promotional bundles and cross-selling opportunities for lower-revenue categories.

## 6. Dashboard Interactivity

The Power BI report includes:
- Year slicer
- Quarter slicer
- Cross-filtering between visuals
- Interactive charts
- Customer demographic comparisons
- Revenue and quantity analysis

## 7. Important Notes & Limitations

- Revenue for 2023 Q1 (approximately 21.5M TL) is lower than previous quarters. This may reflect incomplete data and should be validated before interpreting it as a business decline.
- The mall revenue chart displays five malls, representing approximately 189M TL of the total revenue. It is not the complete ranking of all ten malls.
- Profitability and profit margin analysis are outside the scope of this project because product cost data is unavailable.
- Detailed data cleaning steps and exact DAX definitions are not included in the dashboard export.

## 8. Future Improvements

- Add monthly revenue and year-over-year analysis.
- Develop a complete shopping mall performance comparison.
- Add customer segmentation and retention analysis.
- Include profitability analysis when cost data becomes available.
- Improve dashboard navigation and filtering.

## 9. Conclusion

This project demonstrates how Power BI can transform raw retail transaction data into meaningful business insights.

Through interactive dashboards and demographic analysis, the project identifies important revenue drivers, customer purchasing patterns, product category performance, and payment preferences.

The findings and recommendations can support better inventory planning, customer engagement, marketing strategies, and data-driven business decisions.

---

**Project Category:** Data Analytics | Business Intelligence

**Tools:** Power BI | DAX | Power Query

**Author:** Abhishek Vishwakarmaeflects incomplete data.
