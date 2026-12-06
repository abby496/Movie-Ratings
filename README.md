# Movie Ratings Analysis and Predictive Modeling

**Stanford Pre-Collegiate Summer Institutes – Introduction to Data Science**  
**Summer 2026**

## Project Overview

This project explores movie ratings across different genres and investigates whether movie characteristics, such as genre and popularity, can help explain or predict movie ratings.

Using R, I performed exploratory data analysis, created visualizations, and experimented with machine-learning approaches, including classification and regression decision trees. I also explored random forest modeling.

## Research Questions

1. How do average movie ratings vary across different genres?
2. Can movie genres and popularity help explain or predict movie ratings?

## Datasets

The project uses two sets of data:

- **Movie Ratings Dataset (`movie_ratings.csv`):** Movie titles, genres, and ratings used for the initial genre-based analysis.
- **MovieLens 100K Dataset:** A publicly available dataset containing approximately 100,000 user ratings for 1,682 movies. Movie ratings were combined with movie metadata, including genre information, to explore predictive modeling.

For the initial visualization, I also generated 500 synthetic movie records with randomly assigned genres and ratings to expand the dataset.

## Methods and Tools

**Programming Language:** R

**Libraries:**
- `ggplot2` – Data visualization
- `dplyr` – Data manipulation
- `rpart` – Classification and regression decision trees
- `rpart.plot` – Decision-tree visualization
- `tree` – Decision-tree modeling exploration

**Analysis:**

1. **Exploratory Data Analysis:** Combined movie-rating records and calculated average ratings by genre.
2. **Data Visualization:** Created a bar chart using ggplot2 to compare average movie ratings across genres.
3. **Classification:** Explored decision-tree classification to distinguish highly rated movies (ratings of 4 or higher) from other movies.
4. **Regression:** Experimented with regression trees to predict numerical movie ratings.
5. **Popularity Analysis:** Explored whether the number of ratings received by a movie could provide additional information for predicting its rating.
6. **Random Forest:** Attempted to extend the analysis using random forest modeling.

## Challenges and Limitations

Several challenges arose during the project:

- **Data limitations:** The initial movie dataset did not cover all genres of interest, including science fiction and fantasy.
- **Visualization:** Formatting graphs to communicate the results clearly required additional work.
- **Decision-tree modeling:** The relationships between movie genres and ratings did not provide sufficiently strong signals to produce meaningful decision-tree branches.
- **Random forest modeling:** Attempts to run random forest models caused repeated R session terminations, preventing completion of this analysis.

These challenges highlighted the importance of data quality, feature selection, and the strength of relationships within a dataset when applying machine-learning methods.

## Key Takeaways

This project provided hands-on experience with data preparation, exploratory analysis, visualization, and introductory machine-learning techniques using R.

It also demonstrated that applying more complex models does not necessarily produce meaningful results. Understanding dataset limitations and evaluating whether the available features contain useful predictive information are important parts of data science.

## References

Harper, F. Maxwell, and Joseph A. Konstan. (2015). "The MovieLens Datasets: History and Context." *ACM Transactions on Interactive Intelligent Systems*, 5(4), Article 19.

https://doi.org/10.1145/2827872

MovieLens dataset: https://grouplens.org/datasets/movielens/
