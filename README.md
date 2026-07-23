# Salary Prediction using Polynomial Regression

## Objective

The objective of this project is to predict employee salaries based on position level using a Polynomial Regression model. The project demonstrates data preprocessing, feature transformation, model training, prediction, visualization, and evaluation.

---

## Dataset

**Position Salaries Dataset**

Kaggle: https://www.kaggle.com/datasets/akram24/position-salaries

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Methodology

1. Load the dataset using Pandas.
2. Display the first five records.
3. Identify the input feature and target variable.
4. Check for missing values.
5. Split the dataset into training and testing sets.
6. Transform the input feature using Polynomial Features (Degree = 3).
7. Train the Polynomial Regression model.
8. Predict salaries for the test dataset.
9. Evaluate the model using MAE, MSE, and R² Score.
10. Visualize the original data and Polynomial Regression curve.

---

## Results

The Polynomial Regression model successfully captured the non-linear relationship between position level and salary. The evaluation metrics indicated good predictive performance, and the regression curve closely followed the original data points.

---

## Conclusion

Polynomial Regression proved to be more suitable than Linear Regression for this dataset because it can model non-linear relationships effectively. The model produced accurate salary predictions and demonstrated the importance of feature transformation when working with curved data patterns.

---

## Author

Rama Raju
