# Wine Quality Prediction — Classification

A GitHub-ready machine learning project that predicts wine quality groups from physicochemical measurements and compares three classification algorithms: Random Forest, Stochastic Gradient Descent (SGD), and Support Vector Classifier (SVC).

## Project objective

Use chemical properties such as acidity, density, sulphates, and alcohol to classify wines into quality groups. The project includes exploratory data analysis, class-imbalance discussion, feature engineering, stratified train/test splitting, model evaluation, and Random Forest feature importance.

## Dataset

- **File:** `data/WineQT.csv`
- **Rows:** 1,143
- **Columns:** 13
- **Target:** `quality` (original integer scores 3–8)
- **Missing values:** none in the supplied file
- **Identifier:** `Id` (excluded from model features)

### Original quality distribution

| Quality score | Count |
|---:|---:|
| 3 | 6 |
| 4 | 33 |
| 5 | 483 |
| 6 | 462 |
| 7 | 143 |
| 8 | 16 |

The original labels are imbalanced: scores 5 and 6 are common, while scores 3 and 8 are rare.

## Feature engineering decision

For the main classification task, the original scores are grouped into three ordered categories:

- **Low:** scores 3–4
- **Medium:** scores 5–6
- **High:** scores 7–8

This reduces the problem of learning several very small exact-score classes while retaining a meaningful low/medium/high distinction. The class distribution remains imbalanced, so the notebook uses stratified splitting and balanced class weights. The original `quality` column is preserved; only the derived target is grouped. The grouping is a modelling choice, not a universal wine-rating standard.

## Models

1. **Random Forest Classifier** — tree ensemble; class weights are balanced.
2. **SGD Classifier** — linear classifier trained with stochastic gradient descent; features are standardized.
3. **Support Vector Classifier (SVC)** — RBF kernel; features are standardized.

## Evaluation

The notebook reports:
- Accuracy
- Per-class precision, recall, and F1-score
- Classification reports
- Confusion matrices
- Side-by-side weighted metric comparison
- Random Forest feature importance

Weighted F1 and minority-class recall should be considered alongside accuracy because the classes are imbalanced. The notebook determines the leading model by weighted F1 on the held-out test set; run the notebook to generate the actual scores.

## Repository structure

```text
Wine-Quality-Prediction/
├── data/
│   ├── WineQT.csv
│   └── README.md
├── notebooks/
│   └── Wine_Quality_Prediction.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Run locally

1. Download or clone this repository.
2. Open a terminal in the repository folder.
3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/Wine_Quality_Prediction.ipynb` and run all cells from top to bottom.

The notebook supports execution from either the repository root or the `notebooks` directory.

## Notes

- Only the dataset supplied for this task is included.
- No model performance numbers are hard-coded; metrics are calculated when the notebook is run.
- Results depend on the supplied data, package versions, and model settings.
- This is an educational prediction project, not a certified wine-quality assessment system.

## Suggested GitHub repository name

`Wine-Quality-Prediction`
