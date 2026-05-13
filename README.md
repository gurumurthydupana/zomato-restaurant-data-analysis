# Zomato Restaurant Data Analysis Dashboard

## Project Overview
This project analyzes a dataset of **11,094 restaurant records** from Zomato to uncover insights into customer preferences, restaurant ratings, pricing trends, cuisines, and delivery performance. The analysis was performed using **Power BI** to build an interactive dashboard that enables dynamic filtering and exploration of business metrics.

The goal of this project is to demonstrate how data analytics and visualization can help restaurant businesses and food delivery platforms make data-driven decisions.

---

## Business Objective
The main objective of this project is to identify patterns and trends that can help answer key business questions such as:

- Which cuisines are most popular among customers?
- Which locations have the highest-rated restaurants?
- How does average cost influence ratings and reviews?
- Which restaurants receive the most votes and reviews?
- What factors contribute to better customer ratings?
- Which areas present potential market opportunities?

The insights generated from this analysis can support pricing decisions, marketing strategies, and expansion planning.

---

## Dataset Information

### Dataset Size
- **Rows:** 11,094 restaurants
- **Columns:** 9 features

### Dataset Columns
| Column Name | Description |
|----------|----------|
| Restaurant | Name of the restaurant |
| Location | Area or locality |
| Cuisines | Type of cuisines offered |
| Average_Cost | Average cost for two people |
| Minimum_Order | Minimum order amount |
| Rating | Customer rating |
| Votes | Number of customer votes |
| Reviews | Number of customer reviews |
| Delivery_Time | Estimated delivery time |

### Source
The dataset is publicly available from online data repositories such as Kaggle and contains restaurant-level information from Zomato.

---

## Tools and Technologies Used

- **Power BI** – Data modeling, DAX calculations, and dashboard development
- **Microsoft Excel** – Initial dataset storage and preprocessing
- **SQL** – Data querying and transformation concepts
- **Data Analysis Techniques** – Data cleaning, EDA, KPI analysis, and visualization

---

## Data Cleaning and Preprocessing

Before building the dashboard, the following preprocessing steps were performed:

- Removed currency symbols (₹) from cost columns.
- Converted ratings, votes, and reviews to numeric values.
- Extracted numerical values from delivery time.
- Handled missing and invalid values.
- Standardized column formats and naming conventions.

These steps ensured the dataset was consistent and ready for analysis.

---

## Dashboard Features

The Power BI dashboard includes the following components:

### KPI Cards
- Total Restaurants
- Total Votes
- Average Rating
- Average Cost for Two

### Interactive Filters
- Rating
- Location
- Cuisine

### Visualizations
- Restaurant locations map
- Top cuisines by number of restaurants
- Ratings by location
- Price distribution analysis
- Restaurant details table

---

## Key Business Questions Answered

1. Which cuisines have the highest average ratings?
2. Which locations have the most restaurants?
3. What is the relationship between pricing and customer ratings?
4. Which restaurants receive the highest engagement (votes and reviews)?
5. Which locations offer strong market potential?

---

## Key Insights

- Certain cuisines consistently achieve higher customer ratings.
- Popular locations attract a larger concentration of restaurants.
- Higher-priced restaurants do not always receive better ratings.
- Delivery time can influence customer satisfaction.
- Customer votes and reviews are strong indicators of popularity.

---

## Repository Structure

```text
zomato-restaurant-data-analysis/
│── README.md
│── ZOMATO.pbix
│── zomato_dataset.xlsx
│
└── images/
    └── dashboard_overview.png
