
# Customer Behavior Analysis

_Analyzed retail customer transaction data to uncover spending patterns, subscription impact, and key revenue drivers. Delivered business insights using Python, PostgreSQL, and Power BI._

---

## Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#data-analysis-using-sql">Data Analysis using SQL</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#business-recommendations">Business Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

<h2 id="overview">Overview</h2>

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across various product categories. The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.


---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

A leading retail company wants to better understand its customers’ shopping behavior in order to improve sales, customer satisfaction, and long-term loyalty. The management team has noticed changes in purchasing patterns across demographics, product categories, and sales channels (online vs. offline). They are particularly interested in uncovering which factors, such as discounts, reviews, seasons, or payment preferences, drive consumer decisions and repeat purchases. 
You are tasked with analyzing the company’s consumer behavior dataset to answer the following overarching business question: 
“How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?”
 
---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- [ Dataset](Data/customer_shopping_behavior.csv)
- Cleaned using Python
- Missing values handled, data types corrected, and features prepared for analysis
-  Data cleaned and standardized for analysis


---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- **Python (Pandas, NumPy, Matplotlib):** Data cleaning and exploratory analysis  
- **PostgreSQL:** Business queries and structured data analysis  
- **Power BI:** Interactive dashboard and KPI visualization    
- **GitHub:** Version control and documentation

---

<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Handled missing values using median imputation
- Standardized column names to snake_case
- Removed redundant features (e.g., promo_code_used)
- Created derived features such as age_group and purchase_frequency
- Verified data consistency between discount and revenue fields
- Loaded cleaned dataset into PostgreSQL for advanced SQL analysis

---
<h2><a class="anchor" id="data-analysis-using-sql"></a>Data Analysis using SQL</h2>


Performed structured business analysis in PostgreSQL to answer strategic business questions:

- Revenue contribution by gender
- High-spending customers using discounts
- Top 5 highest-rated products
- Shipping type spending comparison
- Subscribers vs non-subscribers revenue analysis
- Discount-dependent product identification
- Customer segmentation (New, Returning, Loyal)
- Top 3 products per category
- Repeat buyers and subscription relationship
- Revenue contribution by age group

---

<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

An interactive Power BI dashboard was developed to visualize:

- Total revenue and average purchase amount
- Revenue breakdown by subscription status
- Customer segmentation insights
- Discount impact analysis
- Product performance metrics

The dashboard enables stakeholders to make informed marketing and pricing decisions.

![Customer Behavior Dashboard](Image/Customer_Behavior_Dashboard.png)

---

<h2><a class="anchor" id="business-recommendations"></a>Business Recommendations</h2>

- **Boost Subscriptions:** Promote exclusive benefits for subscribers.
- **Customer Loyalty Programs:** Reward repeat buyers to move them into the “Loyal” segment.
- **Review Discount Policy:** Balance sales boosts with margin control. 
- **Product Positioning:** Highlight top-rated and best-selling products in campaigns. 
- **Targeted Marketing:** Focus efforts on high-revenue age groups and express-shipping users.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Hemangi Parab**  
Data Analyst  
📧 Email: hemangiparab05@gmail.com  

