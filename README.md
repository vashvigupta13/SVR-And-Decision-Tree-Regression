# House Price Prediction using SVR & Employee Salary Prediction using Decision Tree Regression

## Project Overview

This project focuses on applying Machine Learning regression techniques to solve two real-world prediction problems:

1. **House Price Prediction:** Predicting house prices using Support Vector Regression (SVR) based on property-related factors.
2. **Employee Salary Prediction:** Predicting employee salaries using Decision Tree Regression based on employee-related attributes.

The project demonstrates data preprocessing, exploratory data analysis, feature encoding, model training, prediction, and performance evaluation using Python.

## Objectives

- Understand and analyse datasets using Python.
- Perform data cleaning and preprocessing.
- Explore relationships between input variables and target variables.
- Apply regression algorithms to predict numerical values.
- Evaluate model performance using regression metrics.
- Interpret model outputs to support data-driven decision-making.

## Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project 1: House Price Prediction using SVR

### Description
The objective is to predict house prices based on property characteristics such as area, number of bedrooms, location, and property age.

### Methodology
1. Load the house price dataset.
2. Perform initial data exploration using `info()`, `describe()`, and dataset checks.
3. Check for missing values and duplicate records.
4. Visualise house price distribution and relationships between area, location, and price.
5. Convert categorical location data into numerical values using One-Hot Encoding.
6. Split the dataset into training and testing sets (80:20).
7. Apply StandardScaler for feature scaling.
8. Train a Support Vector Regression model using a linear kernel.
9. Generate house price predictions.
10. Compare actual and predicted prices and evaluate model performance.

### Model Used
**Support Vector Regression (SVR)**
- Kernel: Linear
- C: 10000

### Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

## Project 2: Employee Salary Prediction using Decision Tree Regression

### Description
The objective is to predict employee salaries based on factors such as experience, education, age, and department.

### Methodology
1. Load the employee salary dataset.
2. Explore the dataset using statistical summaries.
3. Check for missing values and duplicate records.
4. Visualise relationships between experience, education, and salary.
5. Apply One-Hot Encoding to categorical features such as education and department.
6. Separate independent and dependent variables.
7. Split the dataset into training and testing sets (80:20).
8. Train a Decision Tree Regression model.
9. Generate employee salary predictions.
10. Evaluate model performance and analyse feature importance.

### Model Used
**Decision Tree Regressor**
- Maximum Depth: 4
- Random State: 42

### Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

### Key Analysis
- Actual vs Predicted Salary Comparison
- Decision Tree Visualisation
- Feature Importance Analysis
- Factors Influencing Employee Salary

## Project Structure

```text
House-Price-and-Employee-Salary-Prediction/
│
├── House Price SVR and Employee Decision Tree Regression.ipynb
├── House_Price_SVR_Dataset.csv
├── Employee_Salary_Dataset.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the project notebook.
5. Make sure both CSV datasets are saved in the same folder as the notebook.
6. Run all cells to perform the analysis and generate predictions.

## Conclusion

This project provided practical experience in applying regression-based machine learning algorithms to real-world business problems. Support Vector Regression was used for house price estimation, while Decision Tree Regression was applied to employee salary prediction.

The project helped strengthen my understanding of data preprocessing, feature engineering, model development, performance evaluation, and data visualisation. It also demonstrated how machine learning can support decision-making in real estate and human resource management.


**Vashvi Gupta**  
