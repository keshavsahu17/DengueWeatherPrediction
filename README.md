# Dengue Cases vs Weather

## Student Details
- Name: Keshav Sahu
- Roll No: 55
- Course: MCA
- Semester: I
- Subject: Mathematical Foundations with Python
- Case Study: 9

## Project Objective
Predict monthly dengue cases using temperature,
rainfall and humidity through multiple linear
regression implemented from scratch using NumPy.

## Dataset
- Location: Dhaka Division, Bangladesh
- Period: 2022-2024
- Daily records: 1096
- Monthly records: 36
- Training records: 24
- Testing records: 12

Source:
https://data.mendeley.com/datasets/z5mvwrfgsz/1

## Mathematical Concepts
- Linear Algebra
- Probability and Statistics
- Calculus and Optimization
- Gradient Descent
- Normal Equation
- Multiple Linear Regression

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-learn
- Jupyter Notebook

## Results
All three regression methods produced matching results.

- Training loss reduction: 56.96%
- Test MSE: Approximately 147956400
- Test R2: -2.5711
- Gradient Descent epochs: 3000
- Example predicted dengue cases: 13129

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Open dengue_prediction.ipynb in VS Code
and select Run All.

## Conclusion
The project demonstrates the mathematical
foundations of machine learning. However,
weather variables alone were insufficient
for reliable dengue predictions on test data.

## Dataset Attribution

Author: Nazmun Naher Nazmun Naher (2026)

Source: Mendeley Data, Version 1

DOI: https://doi.org/10.17632/z5mvwrfgsz.1

License: CC BY 4.0
https://creativecommons.org/licenses/by/4.0/

Modifications: Selected relevant columns,
cleaned records and aggregated daily data
into monthly records.