# Retail Sales Data Agent | Databricks Genie
AI-powered Retail Sales Data Agent using Databricks Genie, SQL, and natural language queries to analyse sales performance, customer behaviour, product trends, and generate actionable business insights.

# Project Overview
This project demonstrates the development of an AI-powered Retail Sales Data Agent using Databricks Genie. The agent allows business users, sales managers and decision-makers to explore retail sales data using natural-language questions rather than having to write SQL queries for every analysis.

The project transforms retail transaction data into business insights about revenue, sales trends, product-category performance, customer purchasing behaviour and customer segments. The agent was configured with custom instructions, tested with business questions, and its outputs were independently checked against SQL queries.

# Project Objective
The primary objective was to build a Retail Sales Data Agent in Databricks that can answer questions about retail sales performance and provide clear, useful insights to support data-driven business decisions.
The agent was designed to help users: 
- Understand overall sales and revenue performance.
- Compare revenue across time periods.
- Identify high and low performing product categories.
- Explore purchasing patterns across customer groups.
- Examine product performance by age group and gender.
- Interpret customer spending behaviour.
- Use the results to inform practical business recommendations.
  
# Tools and Technologies
- Databricks: data environment used to upload, inspect and query the retail dataset.
- Databricks Genie: natural-language data agent used to answer business questions.
- SQL: used to query the source data and independently validate selected agent responses.
- Retail sales dataset: transaction-level data used for the analysis.

# Dataset Overview
The project uses a retail sales transaction dataset containing the
following fields:

  Column             Description
Transaction ID     Unique identifier for each sales transaction.
Date               Date on which the products were purchased.
Customer ID        Identifier assigned to each customer.
Gender             Customer gender as recorded in the dataset.
Age                Customer age in years.
Product Category   Category of the product purchased.
Quantity           Number of product units purchased.
Price per Unit     Price of one unit of the product.
Total Amount       Total transaction amount.

# Steps Followed
The project followed the end-to-end workflow set out in the BrightLearn Retail Data Agent task:
1. Upload the dataset - imported the retail sales data into Databricks.
2. Review the columns - inspected the dataset structure, fields and data types.
3. Prepare the table - made the dataset available as a table for analysis.
4. Create the agent - configured a Databricks Genie agent and connected it to the relevant data source.
5. Write agent instructions - defined the agent's role, scope, output format, constraints and approach to ambiguity.
6. Test the agent - asked ten business questions covering sales, products and customers.
7. Validate responses - checked selected answers independently using SQL.
8. Document the project - recorded the setup, instructions, tests, insights and recommendations.
9. Publish to GitHub - prepared the project documentation for sharing.

# Agent Instructions
The Genie agent was configured as a Revenue Insights Data Agent for sales leaders and finance partners. Its instructions established the
following rules:
- Role: Help sales leaders explore commercial performance and turn raw data into clear, decision-ready answers.
- Objective: Answer revenue and sales-performance questions accurately, using the approved metric definitions and ensuring that numbers can be traced to a source table.
- Core tasks: Answer revenue questions, produce period-over-period comparisons, generate top-N rankings and highlight notable changes.
- Ranking logic: Rank by net revenue in descending order. Break ties using unit volume and then alphabetical order. Do not invent ranking criteria that are not available in the source data.
- Output format: Provide a one-sentence headline, a key-numbers table of no more than ten rows, and a context paragraph of fewer than 60 words. Format currency as ZAR, rounded to thousands.
- Audience and tone: Use a confident, concise business tone suitable for sales leaders and finance partners. Avoid unnecessary SQL terminology and engineering jargon.
- Data constraints: Use only the approved fact_sales, fact_refunds, dim_product and dim_customer tables. Do not query archived, raw, staging or temporary tables. Exclude internal test accounts and do not provide forecasts.
- Errors and ambiguity: If data is missing, explain the limitation and provide a best-effort response. If a question is ambiguous, state the assumption. If a query returns no rows, report "no matching records" rather than reporting zero.

# Sample Business Questions Tested
The agent was tested with ten questions:
1. How many transactions occurred over the period?
2. What is the total revenue?
3. What are the monthly revenue trends?
4. What are the best- and worst-performing products?
5. What is the revenue trend by day of the week?
6. What quantity was sold by gender?
7. How does product performance differ by gender?
8. What is the quantity sold by product category and gender?
9. How do products perform across different age groups?
10. What is the customer spending behaviour?

# Key Insights
The analysis documented the following findings:
- Transactions and customers: The agent reported 1,000 transactions and 1,000 unique customers over the period.
- Total revenue: Total retail sales revenue was reported as R456,000. This figure was also checked using a SQL aggregation.
- Monthly performance: May 2023 was the highest-revenue month at approximately R53,000, while September 2023 was the lowest at approximately R24,000.
- Product categories: Electronics generated approximately R157,000, Clothing approximately R156,000 and Beauty approximately R144,000.
- Day-of-week performance: Saturday recorded the highest revenue at approximately R79,000, while Thursday recorded the lowest at approximately R54,000.
- Purchases by gender: Female customers purchased 1,298 units compared with 1,216 units purchased by male customers.
- Age-group patterns: The 25-34 age group led Clothing revenue, the 55-64 age group led Electronics revenue, and the 45-54 age group led Beauty revenue.
- Spending segments: The report identified high spenders (over R500) as approximately 30% of customers and contributors of around 80% of total revenue.

# Validation
Selected agent responses were checked against the underlying data using SQL. The project report documents a validation of total revenue: the agent returned R456,000, and a SQL SUM of the Total Amount field returned R456,000. The report also documents a SQL comparison of revenue by product category and a check of the dataset's date range. These checks provide away to compare the agent's explanations with results calculated directly from the source table.

# Business Recommendations
Based on the analysis documented in the project:
1. Retain and develop high-value customers. High spenders account for a substantial share of revenue. A loyalty programme, personalised offers and product bundles could encourage repeat purchases.
2. Align category promotions with observed customer segments. Use the differences in category performance across age groups and gender to inform targeted promotions and merchandising decisions.
3. Plan around sales patterns. Consider staffing, stock availability and promotional activity around stronger trading days, while investigating weaker periods such as September and Thursday.
4. Encourage larger baskets. Product bundles and suitable upselling offers may help increase the value of lower-spend transactions. These recommendations are suggestions based on the patterns reported in this dataset; they are not forecasts.
   
# Conclusion
This project provided practical experience in building and configuring a natural-language data agent in Databricks. It involved preparing a retail dataset, defining agent instructions, testing business questions and validating selected responses with SQL. The project demonstrates how a data agent can make retail information more accessible to business users and support data-informed decision-making.
