# Customer Shopping Behavior Analysis

## Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across various product categories.

The objective is to uncover insights into customer spending patterns, customer segmentation, product preferences, discount usage, and subscription behavior to support strategic business decisions.

The project combines Python-based data cleaning, SQL-based business analysis, and Power BI dashboard development.

## Project Objectives

- Analyze customer purchasing and spending patterns.
- Understand customer demographics and purchasing behavior.
- Identify high-spending customers using discounts.
- Evaluate product ratings and category preferences.
- Compare revenue across gender and age groups.
- Analyze subscription behavior and customer loyalty.
- Identify repeat buyers and discount-dependent products.
- Present business insights through an interactive Power BI dashboard.

## Tools & Technologies

- **Python:** Data analysis and preprocessing
- **Jupyter Notebook:** Development environment
- **Pandas:** Data manipulation and cleaning
- **PostgreSQL:** Database integration and storage
- **SQL:** Business analysis and querying
- **Power BI:** Interactive dashboard and visualization

## Dataset Overview

The dataset contains **3,900 purchase records and 18 columns**.

### Key Features

| Category | Attributes |
|---|---|
| Customer Demographics | Age, Gender, Location, Subscription Status |
| Purchase Details | Item Purchased, Category, Purchase Amount, Season, Size, Color |
| Shopping Behavior | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases |
| Customer Experience | Review Rating, Shipping Type |

**Data Quality:** The original dataset contained 37 missing values in the Review Rating column.

## Data Cleaning & Preparation

The following steps were performed using Python:

1. Imported the dataset using Pandas.
2. Explored dataset structure using `df.info()` and `df.describe()`.
3. Identified missing values in the Review Rating column.
4. Imputed missing ratings using the median rating of each product category.
5. Standardized column names using snake_case.
6. Created an `age_group` column by grouping customer ages.
7. Created a `purchase_frequency_days` column from purchase data.
8. Checked redundancy between `discount_applied` and `promo_code_used` and dropped `promo_code_used`.
9. Connected Python to PostgreSQL and loaded the cleaned DataFrame for SQL analysis.

## Exploratory Data Analysis & SQL Business Questions

The project addresses the following 10 business questions using SQL:

1. **Revenue by Gender:** How does total revenue compare between male and female customers?
2. **High-Spending Discount Users:** Which customers used discounts but still spent above the average purchase amount?
3. **Top 5 Products by Rating:** Which products have the highest average review ratings?
4. **Shipping Type Comparison:** How do average purchase amounts compare between Standard and Express shipping?
5. **Subscribers vs. Non-Subscribers:** How do average spending and total revenue differ based on subscription status?
6. **Discount-Dependent Products:** Which five products have the highest percentage of discounted purchases?
7. **Customer Segmentation:** How many customers belong to New, Returning, and Loyal segments?
8. **Top 3 Products per Category:** Which products are most frequently purchased within each category?
9. **Repeat Buyers & Subscriptions:** Are customers with more than five purchases more likely to subscribe?
10. **Revenue by Age Group:** How much revenue does each customer age group contribute?

## Key Findings

### 1. Revenue Analysis
- Male customers generated 157,890 in revenue.
- Female customers generated 75,191 in revenue.

### 2. Product Ratings
The top five products by average review rating were:

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### 3. Shipping Analysis
- Standard Shipping: 58.46 average purchase amount.
- Express Shipping: 60.48 average purchase amount.

### 4. Subscription Analysis
| Subscription Status | Customers | Average Spend | Total Revenue |
|---|---:|---:|---:|
| Yes | 1,053 | 59.49 | 62,645 |
| No | 2,847 | 59.87 | 170,436 |

### 5. Discount-Dependent Products

The five products with the highest percentage of discounted purchases were:

| Product | Discount Rate (%) |
|---|---:|
| Hat | 50.00 |
| Sneakers | 49.66 |
| Coat | 49.07 |
| Sweater | 48.17 |
| Pants | 47.37 |

### 6. Customer Segmentation

| Customer Segment | Number of Customers |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

### 7. Revenue by Age Group

| Age Group | Total Revenue |
|---|---:|
| Young Adult | 62,143 |
| Middle-aged | 59,197 |
| Adult | 55,978 |
| Senior | 55,763 |

## Power BI Dashboard

An interactive Power BI dashboard was developed to present the analysis visually.

The dashboard includes:

- Total Customer Count
- Total Revenue
- Average Purchase Amount
- Average Review Rating
- Customer Distribution by Subscription Status
- Revenue by Gender
- Top 10 Products by Revenue
- Revenue by Category
- Revenue by Age Group

Interactive filters include Category, Gender, Shipping Type, and Payment Method.

## Conclusion

This project demonstrates an end-to-end customer shopping behavior analysis workflow, starting from Python-based data preparation and progressing through PostgreSQL integration, SQL business analysis, and Power BI visualization.

The analysis provides insights into customer segments, revenue contribution, product ratings, discount behavior, shipping preferences, and subscription patterns.

The findings also support business recommendations around subscription growth, customer loyalty, discount optimization, product positioning, and targeted marketing.

## Author
## Shreeraam Sivaraman
