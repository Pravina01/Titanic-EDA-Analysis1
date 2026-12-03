
# Titanic Dataset – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python. The main objective is to understand passenger survival patterns based on gender, passenger class, and age group.

## Dataset
- **Dataset:** Titanic Dataset
- **Total Records:** 891 passengers
- **Source:** [Titanic Dataset – GitHub](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Tools and Technologies Used
- Python
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Data Cleaning
The following data cleaning steps were performed:
- Handled missing Age values using the median.
- Handled missing Embarked values using the mode.
- Dropped the Cabin column due to a large number of missing values.
- Removed duplicate records.

## Exploratory Data Analysis
The analysis was performed based on:

1. **Gender Analysis:** Compared survival rates between male and female passengers.
2. **Passenger Class Analysis:** Analyzed survival rates across First, Second, and Third class passengers.
3. **Age Group Analysis:** Compared survival rates among different age groups.

## Key Findings

1. Female passengers had a higher survival rate (74.20%) compared to male passengers (18.89%).
2. First Class passengers had the highest survival rate (62.96%), while Third Class passengers had the lowest (24.24%).
3. Children had the highest survival rate (57.97%) among the analyzed age groups, while Senior passengers had the lowest (22.73%).

## Conclusion
The analysis shows that gender, passenger class, and age group were associated with different survival rates on the Titanic. Female passengers, First Class passengers, and children had comparatively higher survival rates.

## Project Files
- `Titanic_EDA_Analysis.ipynb` – Jupyter Notebook containing Python code and analysis.
- `Titanic_EDA_Analysis.html` – HTML report containing the analysis and visualizations.

## Author
**Pravina**

