# 🎬 Movie Ratings Analysis

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of movie industry data using Python. The objective is to explore movie ratings, genres, directors, release years, budgets, and gross revenue to identify meaningful patterns and insights.

The analysis uses Python libraries to clean, manipulate, analyse, and visualize movie data.

## 🎯 Project Objectives

- Analyse movie ratings and their distribution.
- Explore average ratings across different movie genres.
- Identify top-performing directors based on average ratings.
- Examine movie rating trends over the years.
- Explore relationships between movie budgets, revenue, and ratings.
- Identify the highest-rated movies in the dataset.

## 📂 Dataset Information

- **Total Records:** 7,668
- **Total Columns:** 15
- **Records After Cleaning:** 7,665

The dataset contains information about movie names, ratings, genres, release years, scores, votes, directors, writers, stars, countries, budgets, gross revenue, production companies, and runtime.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## 🔍 Project Workflow

### 1. Data Loading and Exploration

- Imported the dataset using Pandas.
- Examined dataset dimensions and column information.
- Identified missing values and their percentages.

### 2. Data Cleaning

- Checked for duplicate records.
- No duplicate records were found.
- Removed rows with missing movie scores.
- Retained other missing values for further analysis.

### 3. Statistical Analysis

Used NumPy to calculate:

- Mean
- Median
- Standard Deviation
- Minimum and Maximum values

### 4. Genre Analysis

- Calculated average movie ratings by genre.
- Visualized genre-wise rating comparisons.

### 5. Director Analysis

- Identified directors with at least five movies.
- Calculated their average movie ratings.
- Visualized the top 10 directors.

### 6. Year Analysis

- Analysed average movie ratings by year.
- Identified years with the highest and lowest average ratings.
- Visualized rating trends over time.

### 7. Budget and Revenue Analysis

- Explored the relationship between movie budgets and ratings.
- Explored the relationship between gross revenue and ratings.
- Used scatter plots for visualization.

### 8. Top-Rated Movies

- Identified and visualized the top 10 highest-rated movies.

## 📊 Key Findings

- **Average Movie Rating:** 6.39
- **Median Movie Rating:** 6.5
- **Average Movie Budget:** $35.61 million
- **Average Gross Revenue:** $78.50 million
- History had the highest average genre rating of 8.30.
- Christopher Nolan had the highest average rating (8.16) among directors with at least five movies.
- 2016 recorded the highest average movie rating of 6.62.
- 2020 recorded the lowest average movie rating of 5.97.

### 🏆 Top 5 Highest-Rated Movies

| Movie | Rating |
|---|---:|
| The Shawshank Redemption | 9.3 |
| The Dark Knight | 9.0 |
| The Lord of the Rings: The Return of the King | 8.9 |
| Pulp Fiction | 8.9 |
| Schindler's List | 8.9 |

## 📈 Conclusion

The analysis highlights differences in movie ratings across genres, directors, and release years. It also explores how movie budgets and gross revenue relate to ratings.

This project demonstrates the application of Python, Pandas, and NumPy for data analysis and Matplotlib for visualizing insights from real-world movie data.

## 👩‍💻 Author

**Mansi Kele**

Computer Engineer | Exploring Technology & Building Solutions

- **GitHub:** [mansikele](https://github.com/mansikele)
- **LinkedIn:** [Mansi Kele](https://www.linkedin.com/in/mansikele8/)
