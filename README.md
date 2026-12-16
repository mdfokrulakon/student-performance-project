# Student Exam Performance Analysis

Which background factors are linked to higher exam scores?

![Average score by lunch type, test preparation and gender](cover.png)

## Data
[Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) (Kaggle): 1,000 rows, 8 columns. Treat it as practice data, not evidence about real students.

## Methods
Data checks, exploratory charts, Welch t-tests, ANOVA, Cohen's d, correlation and linear regression with 5-fold cross-validation.

## Findings (average of math, reading and writing)
- Standard lunch: 70.8, free/reduced: 62.2
- Test preparation completed: 72.7, none: 65.0
- Female: 69.6, male: 65.8 (males are higher in math)
- Reading and writing correlate at 0.95
- Background factors explain about 21% of the variation

These are associations, not proof of cause.

## Dashboard
Filters, subject and pass-mark selectors, pass rate, and a table ranking lunch and test-preparation groups by pass rate. The pass mark is an assumption you can change.

## Recommendation
Pilot test-preparation support for the lowest-pass-rate group, then compare results with a similar group before expanding.

## Run it
1. Download `StudentsPerformance.csv` from Kaggle into this folder.
2. `pip install -r requirements.txt`
3. `jupyter notebook student_performance_analysis.ipynb`

Open `index.html` in a browser for the interactive dashboard.

**Tools:** Python, pandas, SciPy, scikit-learn, Matplotlib, Seaborn, HTML and JavaScript. Built with help from an AI assistant.
