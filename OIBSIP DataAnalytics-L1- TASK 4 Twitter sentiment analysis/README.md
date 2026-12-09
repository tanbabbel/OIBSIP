# Twitter Sentiment Analysis

A machine-learning NLP project that classifies Twitter text into **Positive**, **Negative**, or **Neutral** sentiment.

The project follows an end-to-end workflow: data inspection, text preprocessing, TF-IDF feature extraction, model training, evaluation, visualisation, and error analysis.

## Project objective

Build and compare machine-learning classifiers that identify the sentiment expressed in a tweet. This can help analyse public opinion, brand perception, and customer feedback at scale.

## Dataset

This project uses the two CSV files supplied in the project:

- `data/twitter_training.csv`
- `data/twitter_validation.csv`

The files use four columns in this order: `id`, `entity`, `sentiment`, and `text`. The original dataset contains four sentiment labels:

- Positive
- Negative
- Neutral
- Irrelevant

**Scope decision:** The assignment asks for three sentiment classes. Therefore, records labelled `Irrelevant` are excluded from the three-class modelling dataset. They are not merged into the Neutral class.

Dataset source: Kaggle — Twitter Entity Sentiment Analysis. Please retain the dataset attribution and check the dataset's licence/terms before redistributing the CSV files in a public repository.

## Tech stack

- Python
- pandas and NumPy
- scikit-learn
- NLTK
- Matplotlib and Seaborn
- WordCloud
- Jupyter Notebook

## Repository structure

```text
Twitter-Sentiment-Analysis/
├── data/
│   ├── twitter_training.csv
│   └── twitter_validation.csv
├── notebooks/
│   └── Twitter_Sentiment_Analysis.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Features implemented

- [x] Load and inspect the dataset
- [x] Inspect missing values, duplicates, and sentiment counts
- [x] Filter the data to Positive, Negative, and Neutral
- [x] Text preprocessing: lowercase, URL/mention cleanup, punctuation removal, tokenisation, stopword removal, and stemming
- [x] TF-IDF feature extraction with unigrams and bigrams
- [x] Stratified 80/20 train-test split
- [x] Multinomial Naive Bayes classifier
- [x] Logistic Regression classifier
- [x] Accuracy, precision, recall, and F1-score
- [x] Confusion matrices for both models
- [x] Sentiment distribution bar chart
- [x] WordCloud for each sentiment class
- [x] Five misclassified examples and error-analysis discussion
- [x] Additional evaluation using the supplied validation CSV

## Run locally

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Twitter-Sentiment-Analysis
```

### 2. Create and activate a virtual environment (recommended)

**Windows:**
```bash
python -m venv .venv
.venv\\Scripts\\activate
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/Twitter_Sentiment_Analysis.ipynb` and run the cells from top to bottom.

The notebook reads the CSV files from the repository's `data/` directory. Keep the repository folder structure unchanged so the relative paths work.

## Model evaluation

The notebook prints a comparison table containing:

| Metric | Description |
|---|---|
| Accuracy | Overall proportion of correct predictions |
| Weighted precision | Precision averaged with class support as weights |
| Weighted recall | Recall averaged with class support as weights |
| Weighted F1-score | Weighted balance of precision and recall |

It also displays classification reports and confusion matrices for each classifier. The best model is selected using the **weighted F1-score** on the held-out test set. Actual scores are generated when the notebook is executed; no performance values are hard-coded in this README.

## Key methodology

### Text preprocessing
Tweet text is converted to lowercase, URLs and user mentions are removed, hashtags are retained as words, punctuation is removed during tokenisation, English stopwords are filtered, and Porter stemming is applied. Negation words such as `not` and `never` are retained because they can reverse sentiment.

### TF-IDF
TF-IDF converts the text into numeric features. It gives greater importance to words that are useful for distinguishing documents and less importance to words that occur very frequently throughout the corpus. The vectorizer is fitted on training text only and then applied to the test text to avoid data leakage.

### Models
1. **Multinomial Naive Bayes** — a probabilistic classifier commonly used with text features.
2. **Logistic Regression** — a linear classification model used here as a second baseline.

## Error analysis

The notebook displays up to five incorrectly classified test examples. It discusses common reasons for errors, including sarcasm, short or ambiguous tweets, slang, spelling variation, mixed opinions, and missing context.

## Limitations

- Sentiment is context-dependent; sarcasm and irony are difficult to detect from text alone.
- Tweets may contain slang, abbreviations, spelling errors, and references that need external context.
- The modelling experiment excludes the `Irrelevant` class to meet the assignment's three-class requirement.
- Results depend on the dataset and split and should not be assumed to generalise to every platform or domain.

## Possible real-world applications

- Social-media sentiment monitoring
- Brand and product feedback analysis
- Customer-experience insights
- Public-opinion tracking
- Prioritising negative feedback for further review

## References

- Kaggle: Twitter Entity Sentiment Analysis dataset
- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [NLTK documentation](https://www.nltk.org/)
- [WordCloud documentation](https://amueller.github.io/word_cloud/)

---

**Author:** Add your name here  
**Project:** Sentiment Analysis using Machine Learning
