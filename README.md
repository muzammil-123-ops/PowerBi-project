# PowerBi-project
# SHOPPING MALL DATA ANALYSIS

## Project Overview

This project analyzes shopping mall data to understand how malls are distributed across states and cities, what types of malls exist, what facilities and capacity they offer, how they are rated, and how mall openings have changed over time. The analysis was performed in Power BI and presented through an interactive dashboard.

## Dataset Description

The dataset contains 1,000 mall records from 5 states and 6 cities. Each record includes the mall ID and name, state, city, locality, mall type, floors, total shops, parking capacity, food court, multiplex, hypermarket, rating, reviews and opening year (1995–2025).

## Tools Used

* Microsoft Power BI Desktop
* Power Query
* DAX (measures and calculated columns)
* Microsoft Excel (data source)
* Slicers and drill-through

## Data Cleaning

The following data-cleaning steps were performed before creating the dashboard:

* Checked the dataset for missing values.
* Checked for duplicate records.
* Set the correct data type for each column in Power Query.
* Checked numerical columns such as floors, total shops, parking capacity, rating and reviews.
* Created calculated fields where required for analysis.

Data cleaning was important because inaccurate or inconsistent data could affect calculations, charts and dashboard findings.

## Business Questions

1. How many malls are there in each state?
2. How many shops are there in each state?
3. How many malls are there of each mall type?
4. How have mall openings changed over the years?
5. How are malls distributed across different cities?

## Dashboard

The dashboard provides an interactive overview of the shopping mall dataset.

## Dashboard Features

* Total malls KPI
* Total shops KPI
* Average rating KPI
* State-wise mall analysis
* State-wise shop analysis
* City-wise mall analysis
* Mall-type distribution
* Mall opening trend
* Parking capacity analysis
* Top highest rated malls
* Average rating by mall type
* Mall details table with drill-through
* Interactive slicers for filtering the dashboard

## Dashboard Screenshot

### Executive Overview

<img width="1161" height="651" alt="Screenshot 2026-12-26 143556" src="https://github.com/user-attachments/assets/ee144860-2228-49b6-9dba-ad2df5a546d3" />


### Location & Mall Development Analysis

<img width="932" height="620" alt="Screenshot 2026-12-26 143619" src="https://github.com/user-attachments/assets/c94ae12a-c145-4c02-8546-2fef9bfd7499" />


### Customer & Mall Performance

<img width="932" height="620" alt="Screenshot 2026-12-26 143619" src="https://github.com/user-attachments/assets/8b10ad3f-3aaf-40cb-9269-7a1dcfc7edd8" />


## Key Findings

* The dataset contains 1,000 malls with 274,022 shops in total.
* Karnataka has the most malls (215), followed by Maharashtra (212).
* Bengaluru is the leading city with 215 malls.
* Luxury is the most common mall type (272), although all four types are fairly balanced.
* Karnataka has the most shops (60,618).
* The 2000s saw the most mall openings (335), and 2018 was the peak single year (43).
* The average mall has about 274 shops, 5 floors and parking capacity of 1,614.
* The average rating is approximately 4.28 out of 5.
* Total reviews are about 25.3 million.
* 51.4% of malls have a food court, 50.7% a multiplex and 49.4% a hypermarket.

## Recommendations

* Study cities with fewer malls, such as Mumbai and Pune, for possible expansion, along with population and demand data.
* Add missing facilities where local demand supports them, since about half of malls lack a food court, multiplex or hypermarket.
* Review lower-rated malls to identify areas for improvement.
* Compare parking capacity with shop count and visitor numbers for better planning.
* Track opening trends to support future investment decisions.

## Original Dataset

https://www.kaggle.com/datasets/kuldeepjangra/india-real-estate-intelligence-dataset-20252026?select=Shopping_Malls.csv
