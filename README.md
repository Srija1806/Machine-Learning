# Machine Learning

A collection of Jupyter notebooks where I practice data analysis and machine learning fundamentals in Python, from data cleaning and preprocessing through regression, classification, clustering, dimensionality reduction, and neural networks.

Each notebook is a self-contained walkthrough: load a dataset, prepare the data, fit a model, and evaluate it.

## Topics covered

**Regression**
- Linear regression (single variable and multivariable)
- Gradient descent

**Classification**
- Logistic regression (binary and multiclass)
- Decision trees
- Random forest
- K-nearest neighbors (KNN)
- Support vector machines (SVM)
- XGBoost

**Unsupervised learning**
- K-means clustering
- Principal component analysis (PCA)

**Deep learning**
- Neural networks

**Data preparation and evaluation**
- Data cleaning with pandas
- One-hot encoding for categorical variables
- Train/test split
- K-fold cross-validation

## Notebooks

| Notebook | Topic |
|---|---|
| `LinearRegression_SingleVariable.ipynb` | Linear regression with one feature |
| `MultiVariableRegression.ipynb` | Linear regression with multiple features |
| `GradientDescent.ipynb` | Gradient descent from first principles |
| `Logisticregression_Binary).ipynb` | Binary logistic regression |
| `Logistic Regresion Iris Dataset.ipynb` | Logistic regression on the Iris dataset |
| `Multiclass Logistic Regression.ipynb` | Multiclass logistic regression |
| `Decisiontree.ipynb` | Decision tree classifier |
| `Titanic_DecisionTree.ipynb` | Decision tree on the Titanic dataset |
| `RandomForest1.ipynb`, `Random Forest 2.ipynb` | Random forest classifiers |
| `KNN.ipynb` | K-nearest neighbors |
| `SVM1.ipynb`, `SVM2.ipynb` | Support vector machines |
| `XGBoost.ipynb` | Gradient-boosted trees with XGBoost |
| `K-mean Clustering1.ipynb`, `K-Mean Clustering 2.ipynb` | K-means clustering |
| `PCA.ipynb` | Principal component analysis |
| `OneHotEncoding.ipynb`, `OneHotEncoding2.ipynb` | One-hot encoding categorical features |
| `Train_Test.ipynb` | Train/test split |
| `K-fold.ipynb` | K-fold cross-validation |
| `Employee Churn Prediction.ipynb` | Predicting employee churn from HR data |

## Datasets

The repository includes the CSV files used in the notebooks:

- `Iris.csv`
- `titanic.csv`
- `HR_data.csv`
- `bank-additional-full.csv`
- `insurance_data.csv`
- `carprices.csv`, `carprices2.csv`
- `homeprices_2.csv`
- `income.csv`
- `salaries.csv`

## Tech stack

- Python
- Jupyter Notebook
- pandas, NumPy
- scikit-learn
- XGBoost
- Matplotlib

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/Srija1806/Machine-Learning.git
   cd Machine-Learning
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib jupyter
   ```
3. Launch Jupyter and open any notebook:
   ```bash
   jupyter notebook
   ```

Run the notebooks from the repository root so the relative paths to the CSV files resolve correctly.

## About

These notebooks are practice projects I built while learning machine learning fundamentals. For my applied analytics projects, see my other repositories on [GitHub](https://github.com/Srija1806), including the Bank Marketing and Targeted Marketing analyses.

## Author

**Srija Chillara**
M.S. in Business Analytics, UMass Amherst
[LinkedIn](https://www.linkedin.com/in/srija-chillara) | [GitHub](https://github.com/Srija1806)
