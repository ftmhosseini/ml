# 🤖 Machine Learning Portfolio

A comprehensive collection of machine learning algorithm implementations from scratch and using scikit-learn, demonstrating proficiency across the full ML spectrum.

## 📁 Project Structure

```
ml-portfolio/
├── datasets/                          # All datasets used across notebooks
├── notebooks/
│   ├── 01_linear_regression/          # Simple & Multiple Linear Regression
│   ├── 02_logistic_regression/        # Binary & Multi-class Classification
│   ├── 03_knn/                        # K-Nearest Neighbors
│   ├── 04_decision_trees_random_forest/ # Tree-based Models
│   ├── 05_svm/                        # Support Vector Machines
│   ├── 06_ensemble_methods/           # Boosting, Bagging, Stacking
│   ├── 07_clustering/                 # K-Means, DBSCAN, Hierarchical
│   ├── 08_dimensionality_reduction/   # PCA, t-SNE
│   ├── 09_neural_networks/            # Deep Learning with TensorFlow/Keras
│   └── 10_nlp/                        # Natural Language Processing
├── requirements.txt
└── README.md
```

---

## 📊 Dataset → Algorithm Guide

This table shows **which dataset is best suited for which ML algorithm** and why:

### 🔵 Supervised Learning — Regression

| Dataset | File | Best Algorithm | Why It Works |
|---------|------|---------------|--------------|
| Lion Nose Color | `lion-nose-color.csv` | **Simple Linear Regression** | 2 continuous variables (age → proportion_black), perfect linear relationship, small & clean |
| Blood Pressure USA | `blood-pressure-usa.csv` | **Multiple Linear Regression, Polynomial Regression** | Multiple numeric targets (bp1, bp2, bp3), age as predictor, shows real-world regression with noise |
| Typing Speeds | `typing-speeds.csv` | **Neural Networks (Regression), Ridge/Lasso** | 168K rows, many features, continuous target (AVG_WPM_15), ideal for deep learning & regularization |
| Car Dimensions | `car-dimensions.csv` | **Multiple Regression, Feature Engineering** | Multiple continuous features (length, width, height), good for showing multicollinearity |

### 🟢 Supervised Learning — Classification

| Dataset | File | Best Algorithm | Why It Works |
|---------|------|---------------|--------------|
| Animal Sleep | `animal-sleep.csv` | **Logistic Regression** | 3 clean classes (herbivore/omnivore/carnivore), few features, great for showing decision boundaries |
| Jean Pockets | `jean-pocket-measurements.csv` | **KNN** | Binary target (men/women), 4 distance-based measurements, small dataset perfect for instance-based learning |
| Typing Speeds | `typing-speeds.csv` | **Decision Trees, Random Forest, Ensemble Methods** | Large dataset, mix of categorical & numeric features, naturally splits into fast/medium/slow typers |
| Banknote Dimensions | `banknote-dimensions.csv` | **SVM** | Numeric measurements (length, width), multiple currency classes, clean separation in feature space |
| Emoji Sentiment | `emoji-sentiment.csv` | **Naive Bayes, SVM (text)** | Text features (Unicode names), 3 sentiment classes, ideal for NLP classification |

### 🟡 Unsupervised Learning

| Dataset | File | Best Algorithm | Why It Works |
|---------|------|---------------|--------------|
| World Indicators | `world-indicators.csv` | **K-Means, DBSCAN, Hierarchical Clustering** | Countries naturally cluster by development level, multiple continuous features, has ground truth (regions) to validate |
| World Indicators | `world-indicators.csv` | **PCA, t-SNE** | 5+ correlated features that can be reduced, regions provide color labels for visualization |
| Frog Reflectance | `frog-reflectance.csv` | **PCA** | Few features, good for showing from-scratch eigendecomposition |
| Naming Colors | `munsell-array-fixed-choice.csv` | **Clustering** | Color perception data, natural groupings in color space |

### 🔴 Deep Learning & NLP

| Dataset | File | Best Algorithm | Why It Works |
|---------|------|---------------|--------------|
| Typing Speeds | `typing-speeds.csv` | **Neural Networks (MLP)** | 168K rows provides enough data to train a deep network, regression & classification tasks possible |
| Emoji Sentiment | `emoji-sentiment.csv` | **NLP (TF-IDF + classifiers)** | Text data (Unicode names), sentiment scores, perfect for text vectorization & sentiment analysis |

---

## 🗂 Dataset Details

| File | Columns | Rows | Data Types | Domain |
|------|---------|------|-----------|--------|
| `blood-pressure-usa.csv` | age, bp1, bp2, bp3 | 100 | All numeric | Medical |
| `lion-nose-color.csv` | age, proportion_black | 92 | All numeric | Biology |
| `car-dimensions.csv` | brand_model, length, width, height, year, generation | 106 | Mixed | Automotive |
| `animal-sleep.csv` | animal, diet, sleep, mass | 78 | Mixed (categorical target) | Biology |
| `typing-speeds.csv` | PARTICIPANT_ID, AGE, HAS_TAKEN_TYPING_COURSE, COUNTRY, LAYOUT, NATIVE_LANGUAGE, FINGERS, KEYBOARD_TYPE, ERROR_RATE, AVG_WPM_15, ROR | 168,595 | Mixed | Human Performance |
| `emoji-sentiment.csv` | Char, Occurrences, Position, Neg, Neut, Pos, Unicode name, Unicode block | 752 | Mixed (text + numeric) | NLP/Sentiment |
| `world-indicators.csv` | year, region, population, life_expectancy, child_mortality, babies_per_woman, income_per_person | 1,505 | Mixed | Economics |
| `jean-pocket-measurements.csv` | brand, style, gender, height_front, width_front, height_back, width_back | 81 | Mixed (binary target) | Fashion |
| `banknote-dimensions.csv` | currency, code, value, length, width | ~200 | Mixed | Finance |
| `frog-reflectance.csv` | pop_id, back_brightness, belly_brightness | ~20 | Numeric | Biology |
| `frog-toxicity.csv` | pop_id, frog_id, toxicity | ~30 | Mixed | Biology |
| `people-on-banknotes.csv` | country, currency, name, gender, occupation, value, first_appearance, death | ~100 | Categorical-heavy | Social |
| `munsell-array-fixed-choice.csv` | grid, x, y, munsell_code, tile_hex, english_color, spanish_color, tsimane_color | 80 | Mixed | Linguistics |

---

## 🧠 Quick Reference: How to Choose an Algorithm

```
Is your target variable continuous (numbers)?
├── YES → REGRESSION
│   ├── Few features, linear relationship? → Linear Regression (lion-nose-color)
│   ├── Multiple features? → Multiple Regression (blood-pressure, car-dimensions)
│   ├── Non-linear relationship? → Polynomial Regression, Neural Networks
│   └── Large dataset? → Neural Network, XGBoost (typing-speeds)
│
└── NO → CLASSIFICATION
    ├── Binary (2 classes)?
    │   ├── Small data, interpretable? → Logistic Regression (animal-sleep)
    │   ├── Distance matters? → KNN (jean-pockets)
    │   └── Clear margin? → SVM (banknote-dimensions)
    ├── Multi-class (3+ classes)?
    │   ├── Need interpretability? → Decision Tree (typing-speeds)
    │   ├── Need best accuracy? → Random Forest, XGBoost (typing-speeds)
    │   └── Text data? → Naive Bayes, SVM (emoji-sentiment)
    └── No target variable? → UNSUPERVISED
        ├── Find groups? → K-Means, DBSCAN (world-indicators)
        ├── Reduce features? → PCA (world-indicators)
        └── Visualize high-dim? → t-SNE (world-indicators)
```

---

## 🧠 Algorithms Implemented

| # | Algorithm | Type | Dataset Used | Notebook |
|---|-----------|------|--------------|----------|
| 1 | Linear Regression (Simple & Multiple & Polynomial) | Supervised - Regression | Blood Pressure, Lion Nose Color | `01_linear_regression/` |
| 2 | Logistic Regression (Binary & Multi-class) | Supervised - Classification | Animal Sleep | `02_logistic_regression/` |
| 3 | K-Nearest Neighbors | Supervised - Classification & Regression | Jean Pockets | `03_knn/` |
| 4 | Decision Trees & Random Forest | Supervised - Classification | Typing Speeds | `04_decision_trees_random_forest/` |
| 5 | Support Vector Machines | Supervised - Classification | Banknote Dimensions | `05_svm/` |
| 6 | Ensemble Methods (AdaBoost, GradientBoosting, XGBoost, Stacking) | Supervised - Classification | Typing Speeds | `06_ensemble_methods/` |
| 7 | K-Means, DBSCAN, Hierarchical Clustering | Unsupervised - Clustering | World Indicators | `07_clustering/` |
| 8 | PCA & t-SNE | Unsupervised - Dim. Reduction | World Indicators, Frog Reflectance | `08_dimensionality_reduction/` |
| 9 | Neural Networks (from scratch + Keras) | Deep Learning | Typing Speeds | `09_neural_networks/` |
| 10 | NLP (TF-IDF, Naive Bayes, Sentiment) | NLP | Emoji Sentiment | `10_nlp/` |

---

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.9
```

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ml-portfolio.git
cd ml-portfolio

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running Notebooks

```bash
jupyter notebook
# Navigate to notebooks/ folder and open any notebook
```

---

## 🛠 Tech Stack

- **Python 3.9+**
- **scikit-learn** — ML algorithms and preprocessing
- **pandas** — Data manipulation
- **numpy** — Numerical computing
- **matplotlib & seaborn** — Data visualization
- **tensorflow/keras** — Neural networks
- **xgboost** — Gradient boosting
- **nltk** — Natural language processing

## 📈 Key Skills Demonstrated

- Data preprocessing and feature engineering
- Exploratory Data Analysis (EDA)
- Model selection and hyperparameter tuning
- Cross-validation and model evaluation
- Handling imbalanced datasets
- Feature importance analysis
- Dimensionality reduction for visualization
- Pipeline construction for reproducible workflows

## 📝 Each Notebook Includes

1. **Problem Statement** — Clear definition of the task
2. **Data Exploration** — EDA with visualizations
3. **Data Preprocessing** — Cleaning, encoding, scaling
4. **Model Implementation** — Algorithm with explanations (+ from-scratch implementations)
5. **Model Evaluation** — Metrics, confusion matrices, learning curves
6. **Hyperparameter Tuning** — GridSearchCV, cross-validation
7. **Conclusions** — Key findings and takeaways

## 👤 Author

**Fatemeh**

---

⭐ If you find this helpful, please star the repository!
