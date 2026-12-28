# Zomato Exploratory Data Analysis(EDA) Project

Exploratory Data Analysis (EDA) of a Zomato restaurant dataset in Python using Pandas, NumPy, Matplotlib, and Seaborn.

## Project Overview

This project examines restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate cost for two people at the restaurant-record level.

## Objectives

- Inspect the dataset structure and summary statistics.
- Prepare the rating values and column names for analysis.
- Check for missing values and duplicate records.
- Compare restaurant types by votes, record count, average rating, and estimated cost.
- Explore ratings against customer votes and online-ordering availability.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview

The supplied CSV file (`zomato_data(1).csv`) contains 148 rows and 7 columns (145 unique restaurant names; 0 missing values; 0 duplicate rows).

| Field | Meaning |
| --- | --- |
| `Restaurant Name` | Restaurant name |
| `Online_Order` | Online order availability (`Yes` / `No`) |
| `Book_Table` | Table booking availability (`Yes` / `No`) |
| `Rate` | Rating in `x/5` format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two |
| `Listed_In(Type)` | Restaurant category (`Buffet`, `Cafes`, `Dining`, `other`) |

## Data Cleaning

- **Rating conversion:** Parsed `Rate` strings (such as `4.1/5`) before `/` and converted them to `float64`.
- **Column standardization:** Lowercased column names and renamed `approx_cost(for two people)` to `approx_cost`.
- **Quality checks:** Verified 0 missing values across all columns and 0 duplicate rows.

## EDA Questions & Findings

1. **Total votes by restaurant type:** Dining leads with 20,363 votes, followed by `other` (9,367), Cafes (6,434), and Buffet (3,028).
2. **Table booking availability:** 8 records (5.4%) offer table booking; 140 records (94.6%) do not.
3. **Top 5 records by votes:** Empire Restaurant (4,884), Meghana Foods (4,401), Onesta (2,556 — appears twice in the top 5), and Kabab Magic (1,720).
4. **Ratings vs. votes:** Moderate positive correlation ($r \approx 0.49$); association does not imply causation.
5. **Average rating by restaurant type:** `other` (3.91), Buffet (3.84), Cafes (3.77), and Dining (3.57).
6. **Most common restaurant type:** Dining accounts for 110 of 148 records (74.3%).
7. **Rating distribution:** Mean 3.63, median 3.7, mode 3.8; observed range is 2.6 to 4.6.
8. **Average cost for two by restaurant type:** Buffet (671.43), `other` (668.75), Cafes (545.65), and Dining (357.27).
9. **Online ordering and ratings:** Records with online ordering average 3.86 (median 3.9) vs. 3.49 (median 3.4) without it.
10. **Online ordering by restaurant type:** Dining has the most records without online ordering (77 `No`, 33 `Yes`), followed by Cafes (8 `No`, 15 `Yes`), Buffet (3 `No`, 4 `Yes`), and `other` (2 `No`, 6 `Yes`).

## Key Insights

- Dining is the largest category (74.3% of records) and has the highest total votes (20,363).
- Table booking is uncommon (5.4% `Yes`, 94.6% `No`).
- Empire Restaurant (4,884) and Meghana Foods (4,401) have the highest vote counts.
- Ratings and votes show a moderate positive correlation (~0.49).
- The `other` category has the highest mean rating (~3.91), while overall ratings average ~3.63 with a mode of 3.8.
- Buffet has the highest average approximate cost for two (671.43).
- Restaurants with online ordering average 3.86 compared to 3.49 for those without it.
- Dining has the most records marked `No` for online ordering (77).

## Conclusion

In this 148-record sample, Dining dominates by count and total votes, Buffet has the highest average cost for two, `other` has the highest mean rating with few records, table booking is rare, and online ordering is associated with higher ratings. These findings describe only the supplied 148 records and should not be generalized to all Zomato restaurants.

## Author
Rohini Bandgar
