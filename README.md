
# Student Performance Analysis

## About the Project

This project explores the relationship between students' academic performance and several factors, including parental education level, lunch category, completion of a test preparation course, gender, and race/ethnicity.

The main goal is to identify which factors are most strongly associated with differences in students' average scores and to examine how different combinations of these factors relate to test performance.

## Project Questions

- Which factors are associated with differences in students' average scores?
- Which factors demonstrate the largest standardized differences between groups?
- How are combinations of different factors associated with academic performance?
- How well does the linear regression model explain the variation in students' average scores?

## Dataset

**Source:** [Students Performance in Exams — Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

The dataset contains information on 1,000 students, including:

- Gender;
- Race/ethnicity;
- Parental level of education;
- Lunch category;
- Test preparation course completion;
- Mathematics test scores;
- Reading test scores;
- Writing test scores.

During the analysis, a new variable, `avg_score`, was created to represent each student's average score across the three subjects.

## Key Findings

### 1. Standardized Differences Between Groups

Cohen's d was used to compare standardized differences between groups.

- `lunch` — 0.633 (largest difference);
- `prep_course` — 0.553;
- `parent_edu_group` — 0.366;
- `gender` — 0.264 (smallest difference).

The largest standardized differences were observed for lunch category and test preparation course completion.

### 2. Multiple Linear Regression

A multiple linear regression model was built to examine the relationship between several factors and students' average scores.

Key results:

- R-squared: **22.6%**;
- Standard lunch category (`standard`): **+8.72 points** compared to `free/reduced`;
- Not completing a test preparation course: **−7.64 points** compared to completing one;
- Parents without a higher education degree: **−4.72 points** compared to parents with higher education;
- Male gender: **−3.87 points** compared to female gender.

The coefficients represent estimated differences while holding the other variables in the model constant.

### 3. Comparison of Two Combinations of Factors

Two groups of students with different combinations of three factors were compared:

- Parents with higher education + standard lunch + completed test preparation course: **77.87 points on average (n = 90)**.
- Parents without higher education + free/reduced lunch + did not complete the test preparation course: **56.76 points on average (n = 137)**.

The difference between the average scores of these groups is approximately **21.11 points**.

### 4. Parental Education and Lunch Category

The highest average score was observed among students whose parents have higher education and who receive `standard` lunches: **73.52 points**.

The lowest average score was observed among students whose parents do not have higher education and who receive `free/reduced` lunches: **59.44 points**.

Students in the standard lunch category demonstrate higher average scores in both parental education groups.

## Data Visualizations

### Standardized Differences Between Groups (Cohen's d)

![Standardized Differences Between Groups](plot_en.png)

### Average Scores by Parental Education and Lunch Category

![Heatmap of Average Scores](heatmap_en.png)

## Tools and Technologies

- **Python** — programming language;
- **Pandas** — data manipulation and analysis;
- **NumPy** — numerical computations;
- **Matplotlib** — data visualization;
- **Seaborn** — statistical visualization;
- **Statsmodels** — regression modeling;
- **Colab** — environment for conducting the analysis.

## Limitations

Several limitations should be considered when interpreting the results:

1. **Dataset characteristics.** The analysis was based on an educational dataset containing 1,000 observations. Therefore, the results cannot automatically be generalized to all students or considered a complete representation of real-world educational conditions.

2. **No evidence of causation.** The identified relationships demonstrate statistical associations between the factors examined and test results, but do not prove that these factors directly cause changes in scores.

3. **Sample sizes within individual groups.** When analyzing combinations of three factors, some groups contained considerably fewer students than the overall sample. This may affect the precision of the estimated average scores.

4. **Limited explanatory power of the model.** The regression model explains approximately 22.6% of the variation in average scores. The remaining 77.4% is not explained by this model.

5. **No interaction terms in the regression model.** The model accounts for the individual effects of the factors but does not include interactions between them. Therefore, it cannot fully assess whether the relationship between one factor and student performance changes depending on the value of another factor.

## Project Notebook

The complete analysis, including data exploration, statistical calculations, regression modeling, and data visualization, is available in the Colab:

[View Colab](https://colab.research.google.com/drive/1Lu_-9SbGFWfp4Ru2gWGsU9R0ibfXsbvj?usp=sharing)
