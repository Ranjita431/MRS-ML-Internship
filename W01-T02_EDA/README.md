# W01-T02 — Exploratory Data Analysis (EDA)

## Objective

The objective of this task was to perform Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The analysis focused on understanding the dataset, exploring patterns through visualizations, and identifying features that may be useful for predicting passenger survival.

## Dataset Overview

- **Dataset:** Titanic Dataset
- **Total Rows:** 891
- **Total Columns:** 15
- **Library:** Seaborn

The dataset contains information about passengers, including their age, sex, passenger class, ticket fare, embarkation town, and survival status.

## Work Completed

- Loaded the Titanic dataset using Seaborn and Pandas.
- Explored the dataset using `head()`, `info()`, and `describe()`.
- Checked missing values in different columns.
- Created two histograms to understand the distribution of passenger ages and ticket fares.
- Created two bar charts to compare survival rates by sex and passenger class.
- Created a box plot to compare the age distributions of survivors and non-survivors.
- Created a correlation heatmap to explore relationships between numerical features.
- Used `groupby()` to calculate survival rates by sex, passenger class, and embarkation town.
- Identified five important insights from the analysis.
- Selected three features that may be useful for predicting survival.

## Visualizations

### 1. Passenger Age Distribution

![Passenger Age Distribution](Images/age_distribution.png)

### 2. Survival Rate by Sex

![Survival Rate by Sex](Images/survival_by_sex.png)

The notebook contains all six required visualizations.

## Key Insights

1. **Overall Survival Rate:** Approximately 38.38% of passengers survived, meaning fewer than half of the passengers in the dataset survived.

2. **Survival by Sex:** Female passengers had a survival rate of 74.20%, while male passengers had a survival rate of only 18.89%. This shows a significant difference between the two groups.

3. **Survival by Passenger Class:** First-class passengers had the highest survival rate at 62.96%, followed by second-class passengers at 47.28% and third-class passengers at 24.24%.

4. **Survival by Embark Town:** Passengers who boarded at Cherbourg had the highest survival rate at 55.36%, followed by Queenstown at 38.96% and Southampton at 33.70%.

5. **Ticket Fare and Survival:** The median fare for passengers who survived was 26.00, compared to 10.50 for passengers who did not survive. This suggests an association between ticket fare and survival.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Dataset Source

[Seaborn Titanic Dataset](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv)

## Final Summary

Based on the exploratory data analysis, the following three features appear useful for predicting passenger survival:

1. **Sex:** Female passengers had a considerably higher survival rate than male passengers.
2. **Pclass:** First-class passengers had a higher survival rate than second- and third-class passengers.
3. **Fare:** Passengers who survived had a higher median ticket fare than those who did not survive.

These features show useful patterns in the dataset. However, further analysis and machine learning models would be needed to evaluate their actual predictive performance.

## Conclusion

This task helped me understand how Exploratory Data Analysis works and how Python libraries can be used to examine real-world datasets. By using different visualizations and statistical methods, I was able to identify patterns and relationships in the Titanic dataset.

This experience also helped me improve my understanding of Pandas, Matplotlib, Seaborn, and data interpretation.