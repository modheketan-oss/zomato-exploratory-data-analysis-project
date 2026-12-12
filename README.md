# Zomato Exploratory Data Analysis

An exploratory data analysis (EDA) of a Zomato restaurant dataset using Python. The project cleans the data and answers ten questions about restaurant types, ratings, votes, cost, online ordering and table booking.

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Data Cleaning](#data-cleaning)
- [Questions Answered](#questions-answered)
- [Key Findings](#key-findings)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)

## Project Overview

The goal is to understand what drives restaurant popularity and quality on Zomato. The notebook walks through loading the data, cleaning it, and exploring it with summary statistics and visualisations (pie chart, bar chart, scatter plot, histogram, count plot, box plot and heatmap).

## Dataset

File: `zomato_data.csv` (148 rows, 7 columns, no missing values, no duplicate rows)

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Whether online ordering is available (Yes/No) |
| `Book_Table` | Whether table booking is available (Yes/No) |
| `Rate` | Rating out of 5 (stored as text like `4.1/5`) |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people |
| `Listed_In(Type)` | Category: Buffet, Cafes, Dining, other |

## Tech Stack

- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## Project Structure

```
.
├── zomato_jupyter.ipynb   # Main analysis notebook
├── zomato_data.csv        # Dataset
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. Install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn notebook
   ```

3. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook zomato_jupyter.ipynb
   ```

4. Make sure `zomato_data.csv` is in the same folder as the notebook, then run all cells.

## Data Cleaning

- Converted `Rate` from text (`"4.1/5"`) to a numeric float.
- Lower-cased all column names.
- Renamed `approx_cost(for two people)` to `approx_cost`.
- Checked for missing values and duplicate rows (none found).

## Questions Answered

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do most customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode, online or offline, gets better ratings?
10. Which restaurant types have more offline-ordering records?

## Key Findings

- **Dining dominates.** It has 110 of 148 restaurants and 20,363 votes, but the lowest average rating (3.57) and lowest average cost (about 357).
- **Popularity is concentrated.** Mean votes (about 265) is far above the median (43.5). Empire Restaurant (4,884) and Meghana Foods (4,401) lead.
- **Table booking is rare.** Only 8 restaurants offer it.
- **Online ordering varies by type.** Dining is the only category where offline-only restaurants outnumber online ones (77 vs 33).
- **Ratings:** "other" (3.91) and Buffet (3.84) score highest on average, and 3.8 is the most common rating.
- **Cost:** Buffet (about 671) and "other" (about 669) are the most expensive types.

## Limitations

- Small dataset (148 rows); some categories have very few restaurants (Buffet: 7, other: 8).
- A few restaurant names appear more than once (for example, Onesta), which can affect rankings.
- The rating vs votes relationship is assessed visually only.
- The dataset lists restaurants, not individual orders, so question 6 is answered indirectly.

## Future Improvements

- Calculate the correlation between rating and votes.
- Run a statistical test comparing ratings of online vs offline restaurants.
- Handle repeated restaurant names before ranking.
- Use a larger dataset with location and cuisine information.
- Build a simple regression model to see what influences rating or votes.
