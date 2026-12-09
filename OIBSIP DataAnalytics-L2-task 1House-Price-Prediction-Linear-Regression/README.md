# House Price Prediction Using Linear Regression

A beginner-friendly machine learning project that predicts house prices from property characteristics using Python and scikit-learn.

## Project objective

Build and evaluate regression models that estimate a house's `Price` from the features available in the supplied dataset. The main model is Linear Regression; Ridge Regression is included as a regularized comparison.

## Dataset

This project uses only the dataset supplied for this assignment:

- **File:** `data/House Price Prediction Dataset.csv`
- **Records:** 2,000
- **Columns:** 10
- **Target:** `Price`
- **Missing values:** None were found during the initial inspection.

| Column | Description |
|---|---|
| `Id` | Row/property identifier; excluded from model features |
| `Area` | Property area |
| `Bedrooms` | Number of bedrooms |
| `Bathrooms` | Number of bathrooms |
| `Floors` | Number of floors |
| `YearBuilt` | Year the property was built |
| `Location` | Location category |
| `Condition` | Property condition category |
| `Garage` | Garage category |
| `Price` | House price to predict |

The categorical columns are encoded with OneHotEncoder. Numeric and categorical preprocessing is performed separately in a scikit-learn pipeline. `Id` is excluded because it is an identifier rather than a meaningful property characteristic.

> Dataset note: the CSV was provided by the project owner. No external dataset has been substituted. Check the dataset provider's terms before redistributing the data publicly.

## Project workflow

1. Load and inspect the supplied CSV.
2. Review data types, duplicate rows, missing values, descriptive statistics, and target distribution.
3. Select relevant property features and exclude the identifier column.
4. Explore numeric correlations with a heatmap.
5. Split the data into training and test sets (80/20).
6. Impute missing values if encountered, scale numeric features, and one-hot encode categorical features using a `ColumnTransformer` pipeline.
7. Train a Linear Regression model.
8. Evaluate using Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R²).
9. Visualize actual vs. predicted prices and inspect residuals.
10. Interpret model coefficients and compare with Ridge Regression.

## Repository structure

```text
House-Price-Prediction-Linear-Regression/
├── data/
│   ├── House Price Prediction Dataset.csv
│   └── README.md
├── notebooks/
│   └── House_Price_Prediction_Linear_Regression.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Run the project

### 1. Clone or download this repository

```bash
git clone <your-repository-url>
cd House-Price-Prediction-Linear-Regression
```

### 2. (Recommended) Create a virtual environment

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `notebooks/House_Price_Prediction_Linear_Regression.ipynb` and run the cells from top to bottom.

The notebook searches for the CSV in the repository's `data/` folder, so keep the repository structure unchanged when running it.

## Evaluation

The notebook prints MSE, RMSE, and R² for the held-out test set. It also produces diagnostic plots and a Ridge Regression comparison. **No performance scores are hard-coded in this README**; run the notebook to calculate results in your environment.

## Tools and libraries

- Python
- Jupyter Notebook
- pandas and NumPy
- scikit-learn
- Matplotlib and Seaborn

## Important interpretation note

Linear Regression assumes a linear relationship between the encoded input features and the target. Model scores and coefficient values should be interpreted in the context of this dataset; they do not guarantee accurate prices for every real-world property. The dataset may not contain all factors that influence house prices.

## Author

Created as a machine learning practice project using the dataset supplied with the assignment.
