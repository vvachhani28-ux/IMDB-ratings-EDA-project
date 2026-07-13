# IMDB Movie Data — Exploratory Data Analysis

Exploratory Data Analysis (EDA) on an IMDB movie dataset, covering data cleaning, runtime/rating/revenue/vote analysis, yearly trends, director and genre breakdowns, rating categorization, correlation analysis, and visualization of key patterns.

## Dataset

**File:** `7-IMDB-Movie-Data.csv`
**Rows:** One row per movie
**Key columns:**

| Column | Description |
|---|---|
| `Title` | Movie title |
| `Genre` | Genre(s) associated with the movie |
| `Director` | Director's name |
| `Year` | Release year |
| `Runtime (Minutes)` | Runtime of the movie in minutes |
| `Rating` | IMDB user rating (out of 10) |
| `Votes` | Number of user votes contributing to the rating |
| `Revenue (Millions)` | Box office revenue in millions of dollars |
| `Metascore` | Critic score (Metacritic) |

## Objectives

- Load and inspect the raw dataset
- Handle missing values and check for duplicates
- Identify long-runtime movies (180+ minutes)
- Find the highest- and lowest-rated movies, and the average rating overall
- Find the highest-grossing movies, average revenue, and total revenue
- Find the most-voted movies
- Analyze trends over release year: movie counts, total revenue, average rating, total votes
- Identify the most prolific and highest-rated directors
- Explore the most common genres
- Engineer a categorical rating label (`Excellent` / `Good` / `Average`)
- Compute correlations between runtime, rating, votes, revenue, and metascore
- Visualize yearly release counts, rating and revenue distributions, a correlation heatmap, and top directors

## Project Structure

```
.
├── EDA_Project_7.ipynb     # Main analysis notebook
├── README.md                # This file
└── Project_Report.docx      # Detailed written report
```

## Workflow / Steps Performed

1. **Setup** — Import `pandas`, `numpy`, `matplotlib`, `seaborn`; load the CSV (originally from Google Drive in Colab).
2. **Data Cleaning**
   - Dropped all rows containing missing values with `dropna()`
   - Verified the resulting shape before and after cleaning
3. **Basic Inspection**
   - `head(10)`, `tail(10)` for a first look
   - `shape`, `info()`, `describe()`, `columns` for structure and summary statistics
   - `isnull().sum()` and `duplicated().sum()` to confirm data quality post-cleaning
4. **Runtime Analysis**
   - Filtered movies with `Runtime (Minutes)` of 180 or more
   - Counted how many such long-runtime movies exist using `len()`
5. **Rating Analysis**
   - Found the single highest-rated movie with `nlargest(1, 'Rating')`
   - Found the top 10 highest-rated movies (title + rating)
   - Found the single lowest-rated movie with `nsmallest(1, 'Rating')`
   - Computed the average rating across all movies
6. **Revenue Analysis**
   - Found the highest-grossing movie with `nlargest(1, 'Revenue (Millions)')`
   - Found the top 10 highest-grossing movies (title + revenue)
   - Computed average revenue and total revenue across all movies
7. **Votes Analysis**
   - Found the most-voted movie and the top 10 most-voted movies
8. **Yearly Trend Analysis**
   - Number of movies released per year (`value_counts().sort_index()`)
   - Total revenue by year, sorted descending
   - Average rating by year, sorted descending
   - Total votes by year, sorted descending
9. **Director Analysis**
   - Frequency of movies per director (`value_counts()`), and the top 10 most prolific directors
   - Average rating per director, sorted descending, to find the most consistently well-reviewed directors
10. **Genre Analysis**
    - Top 10 most common genres
11. **Feature Engineering: Rating Category**
    - Created a custom function to bucket ratings into `Excellent` (≥8), `Good` (≥6), or `Average` (<6)
    - Applied it to create a new `Rating_Category` column, then counted movies in each bucket
12. **Correlation Analysis**
    - Correlation matrix across `Runtime (Minutes)`, `Rating`, `Votes`, `Revenue (Millions)`, and `Metascore`
13. **Visualizations**
    - Bar chart: movies released per year
    - Histogram: rating distribution
    - Histogram: revenue distribution
    - Heatmap: correlation matrix of all numeric features
    - Bar chart: top 10 directors by movie count

## Tools & Libraries

- **Python 3**
- `pandas`, `numpy` — data manipulation
- `matplotlib`, `seaborn` — visualization
- Jupyter Notebook / Google Colab

## How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Place `7-IMDB-Movie-Data.csv` in the working directory (update the file path in the notebook if not using Google Drive/Colab)
4. Launch the notebook:
   ```bash
   jupyter notebook EDA_Project_7.ipynb
   ```

## Key Insights

- A dedicated subset of movies runs 180 minutes or longer, representing the "epic length" tail of the runtime distribution.
- Average movie rating clusters in a fairly narrow range, with a small number of standout films pulling the top and bottom of the distribution.
- Revenue is heavily right-skewed — a handful of blockbuster movies account for a disproportionate share of total box office revenue.
- Certain years show notably higher total revenue, average rating, or vote counts, reflecting either stronger release slates or a small number of hit films that year.
- A small group of directors are both prolific and consistently highly rated, distinguishing them from directors with only one or two credits in the dataset.
- The custom `Excellent` / `Good` / `Average` rating bucketing offers an intuitive, human-readable way to segment movie quality beyond the raw numeric score.
- The correlation matrix and heatmap reveal how strongly (or weakly) runtime, votes, revenue, and metascore move together with rating — useful for understanding what factors are, and aren't, associated with higher user ratings.

## Further Reading

See `Project_Report.docx` for a detailed explanation of each step, the reasoning behind cleaning and feature-engineering decisions, and interpretation of every chart and grouped statistic.

## License

This project is for educational/portfolio purposes.
