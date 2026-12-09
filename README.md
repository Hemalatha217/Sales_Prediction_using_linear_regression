# Sales_Prediction_using_linear_regression

## Introduction

This project demonstrates Simple Linear Regression using Python and the Sample Superstore dataset. It analyzes the relationship between Quantity and Sales and predicts sales using a machine learning model.

## Project Purpose

- To understand how Simple Linear Regression works.
- To analyze real-world sales data.
- To identify the relationship between Quantity and Sales.
- To build a basic machine learning prediction model.
- To visualize the regression results.

## Dataset

**Dataset Name:** Sample Superstore Dataset

**Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains information about sales, profit, quantity, discounts, product categories, and regions.

### Important Columns

| Column | Description |
|---|---|
| Sales | Money earned from sales |
| Profit | Profit gained from sales |
| Quantity | Number of products sold |
| Discount | Discount offered to customers |
| Category | Product category |
| Region | Sales location |

## Algorithm Used

**Simple Linear Regression**

Simple Linear Regression is a supervised machine learning algorithm used to predict a numerical value based on one input variable.

### Formula

Y = mX + C

- X – Input variable (Quantity)
- Y – Output variable (Sales)
- m – Slope
- C – Intercept

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Simple-Linear-Regression/
│
├── simple_linear_regression.ipynb
│   └── Jupyter Notebook containing the Python implementation
│
├── Sample - Superstore.csv
│   └── Dataset used for analysis
│
└── README.md
    └── Project documentation
```

## Project Implementation

The project follows these steps:

1. Import required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore and understand the dataset.
4. Select Quantity as the input variable.
5. Select Sales as the output variable.
6. Split the dataset into training and testing data.
7. Create and train the Linear Regression model.
8. Predict sales values.
9. Evaluate model performance using MSE and R² Score.
10. Visualize actual values and the regression line.

## Model Evaluation

The model performance is evaluated using:

- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **R² Score:** Measures how much variation in Sales is explained by Quantity.

## Project Output

The project produces:

- Dataset analysis and information.
- Training and testing results.
- Actual and predicted sales values.
- Regression model slope and intercept.
- Model evaluation metrics.
- Scatter plot with the best-fit regression line.
- Prediction for new quantity values.

## Applications

Linear Regression can be used for:

- Sales prediction.
- Business performance analysis.
- House price estimation.
- Salary prediction.
- Trend analysis.

## Limitations

- Works best with linear relationships.
- Outliers can affect predictions.
- Uses only one input variable.
- Predictions may not always be accurate.

## What I Learned

Through this project, I learned:

- Data handling using Pandas.
- Data analysis using Python.
- Training a machine learning model.
- Making predictions using Linear Regression.
- Evaluating model performance.
- Creating graphs using Matplotlib.

## Conclusion

This project helped me understand the basic concepts of Simple Linear Regression using Python. By working with the Sample Superstore dataset, I gained practical experience in data analysis, model training, prediction, and visualization.

## Author

Hemalatha K

## Project Type

Beginner Machine Learning Project

