# Boston Airbnb Price Analysis

## Overview
This project analyzes Airbnb listings in Boston to understand which factors most strongly influence nightly pricing. Using exploratory data analysis (EDA), visualizations, and correlation analysis, the project identifies key price drivers such as property size, room type, and neighborhood location.

## Objectives
- Understand the distribution of Airbnb prices in Boston
- Identify the strongest drivers of price (e.g., bedrooms, accommodates, bathrooms)
- Compare pricing across neighborhoods and room types
- Evaluate whether Superhost status is associated with higher prices
- Summarize findings with clear, data-driven insights

## Dataset
- **Source:** Airbnb Boston listings dataset (Kaggle / Inside Airbnb format)
- **Rows:** 3,585 listings
- **Columns (raw):** 95
- **Columns (cleaned for analysis):** Reduced to the most relevant pricing features

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Git & GitHub

## Project Structure
```text
boston-airbnb-analysis/
├── data/
│   ├── raw/
│   │   └── listings.csv
│   └── processed/
│       └── boston_airbnb_cleaned.csv
├── notebooks/
│   └── Boston_Airbnb_Price_Analysis.ipynb
├── visuals/
│  
├── reports/
└── README.md
Key Analysis Steps

Data Loading & Overview

Inspected dataset structure and missing values

Data Cleaning

Converted price from string to numeric

Selected relevant features for pricing analysis

Handled missing values for key numeric fields

Exploratory Data Analysis

Price distribution

Price vs bedrooms/accommodates

Price by room type

Price by neighborhood

Correlation Analysis

Identified strongest numeric drivers of price

Superhost Analysis

Compared price distributions for Superhost vs non-Superhost listings

Key Findings

Property size and location are the strongest drivers of price. Listings with more bedrooms, bathrooms, and higher guest capacity generally cost more per night.

Neighborhood has a meaningful impact on price. Central and high-demand neighborhoods tend to have higher average prices, while more residential areas offer more affordable listings.

Correlation analysis supports these conclusions. Price is strongly correlated with size-related variables (bedrooms, bathrooms, accommodates).

Superhost status shows only a slight price difference. Superhosts may charge a modest premium, but the overlap in price distributions suggests Superhost status alone is not a major pricing determinant.

Conclusion

Overall, Boston Airbnb prices are most influenced by structural property features and neighborhood location. Review-related metrics and Superhost status have weaker relationships with price compared to size and location variables.

Future Improvements

Add a simple regression model to quantify price drivers

Create an interactive Tableau dashboard (price by neighborhood, room type, and listing size)

Add geospatial visualizations using latitude/longitude

Author

Aditi Allady
GitHub: https://github.com/alladyaditi
