# Sales Insights - Data Analysis using Tableau and SQL

This project provides comprehensive sales insights for an India-based hardware company. It utilizes Tableau and SQL to transform raw data into actionable business intelligence, focusing on revenue trends, profit margins, and market performance.

For more details on data analysis methodologies, refer to the project documentation and technical guides included in this repository.

### About Project

- Performed a deep-dive sales insights analysis for a national hardware supplier.
- Developed ETL mappings using SQL to extract data from unstructured sources, transforming it into a staging area for data cleaning.
- Designed a star schema data model within Tableau to facilitate efficient querying and visualization.
- Developed a comprehensive Tableau dashboard to perform multi-dimensional analysis, producing quantitative visualizations to identify parameters affecting company performance year-over-year.

## Technologies Used

* Advanced Excel: Data validation and preliminary analysis.
* MySQL / SQL Server: Database management, ETL processes, and complex querying.
* Tableau / Power BI: Data visualization, dashboarding, and reporting.
* Statistics: Statistical modeling and trend analysis for data-driven decision making.

## Project Standards and Certifications

The methodology used in this project follows industry standards for data visualization and database management, drawing from core competencies in:

- Data Visualization with Tableau
- Databases and SQL for Data Science
- Statistics for Data Science with Python
- Data Visualization with Advanced Excel

## Project Overview - Hardware Company Sales Insights

### Problem Statements

The Sales Director requires a clear view of company performance across various Indian states to optimize pricing strategies and discount allocations.

- Q1. Revenue breakdown by cities.
- Q2. Revenue breakdown by years and months.
- Q3. Top 5 customers by revenue and sales quantity.
- Q4. Top 5 Products by revenue.
- Q5. Net Profit and Profit Margin by Market.

### Approach - Project Planning and Aims Grid

#### 1. Purpose
To unlock sales insights that were previously hidden from the sales team, providing decision support and automating manual data gathering processes.

#### 2. Stakeholders
- Sales Director
- I.T. Team
- Customer Service Team
- Data and Analytics Team

#### 3. End Result
An automated dashboard providing quick and up-to-date sales insights to support data-driven decision making.

#### 4. Success Criteria
- Dashboards uncovering sales order insights with the latest available data.
- Sales team enabled to make better decisions, targeting a 10% cost saving of total spend.
- Sales analysts saving 20% of their business time by eliminating manual data gathering.

### Setup Process

Step 1: Download the database files (db_dump.sql or db_dump.xlsx) from the repository.

Step 2: Import the data into MySQL and perform ETL (Extract, Transform, Load) as required.

Step 3: Use Tableau Public or Tableau Desktop to perform the Data Analysis.

Step 4: Connect Tableau to the MySQL database or Excel source.

Step 5: Configure the data model and save the workbook (.twb or .twbx).

## Data Analysis Using SQL

1. Show all customer records:
   SELECT * FROM customers;

2. Show total number of customers:
   SELECT count(*) FROM customers;

3. Show transactions for Chennai market (market code for Chennai is Mark001):
   SELECT * FROM transactions where market_code='Mark001';

4. Show distinct product codes sold in Chennai:
   SELECT distinct product_code FROM transactions where market_code='Mark001';

5. Show transactions where currency is US dollars:
   SELECT * from transactions where currency="USD";

6. Show transactions in 2020 joined by date table:
   SELECT transactions.*, date.* FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020;

7. Show total revenue in year 2020:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and (transactions.currency="INR" or transactions.currency="USD");

8. Show total revenue in year 2020, January:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and date.month_name="January" and (transactions.currency="INR" or transactions.currency="USD");

9. Show total revenue in 2020 in Chennai:
   SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.market_code="Mark001";

## Data Analysis Using Tableau

### Dashboard Features

#### Star Schema Implementation
The project utilizes a star schema to connect fact tables (transactions) with dimension tables (customers, products, markets, and dates), ensuring optimal performance for the Tableau engine.

#### Revenue Analysis
The primary dashboard provides a high-level view of revenue trends, allowing users to filter by region, year, and month to identify growth opportunities.

#### Profit Analysis
A specialized view focusing on net profit and profit margin percentages across different market segments, helping stakeholders identify high-performing regions and those requiring operational adjustments.

## Project References

1. Tableau Project Dashboard: Sales Insights - Data Analysis
2. OLTP and OLAP: Database management concepts
3. Star Schema: Fact Table and Dimension Table documentation

## Related Data Projects

- Spotify Data Analysis using Python
- Statistics for Data Science using Python
- Python Libraries for Data Science

---

## Maintainer

### Sravan Sunketa
**Senior Data Analyst**

Senior Data Analyst with over 5 years of experience leveraging SQL, Python, and statistical analysis to drive decision-making across large-scale consumer and e-commerce platforms. With a professional background including roles at Meta and Amazon, I specialize in delivering measurable impact through recommendation analytics, forecast accuracy, and reporting automation.

Expertise includes:
- Product Analytics and A/B Testing
- Advanced SQL and Python (Pandas, NumPy)
- Executive Dashboarding and Business Intelligence
- Forecasting and Operational Efficiency

**Contact Information:**
- Email: sravananalysts@gmail.com
- LinkedIn: linkedin.com/in/sravan-b-a7a017417
- GitHub: sravansunketa