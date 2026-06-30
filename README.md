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

## 🧠 Algorithms Implemented

| # | Algorithm | Type | Dataset Used |
|---|-----------|------|--------------|
| 1 | Linear Regression (Simple & Multiple) | Supervised - Regression | Blood Pressure, Lion Nose Color |
| 2 | Logistic Regression | Supervised - Classification | Animal Sleep (diet prediction) |
| 3 | K-Nearest Neighbors | Supervised - Classification/Regression | Jean Pockets (gender prediction) |
| 4 | Decision Trees & Random Forest | Supervised - Classification | Typing Speeds (layout prediction) |
| 5 | Support Vector Machines | Supervised - Classification | Banknote Dimensions |
| 6 | Ensemble Methods (XGBoost, AdaBoost, GradientBoosting) | Supervised - Classification | Typing Speeds |
| 7 | K-Means, DBSCAN, Hierarchical Clustering | Unsupervised - Clustering | World Indicators |
| 8 | PCA & t-SNE | Unsupervised - Dimensionality Reduction | World Indicators, Frog Reflectance |
| 9 | Neural Networks (MLP, Deep Learning) | Deep Learning | Typing Speeds (WPM prediction) |
| 10 | NLP (TF-IDF, Sentiment Analysis) | NLP | Emoji Sentiment |

## 📊 Datasets

All datasets are real-world data covering diverse domains:

- **Blood Pressure (USA)** — Age vs. blood pressure measurements (100 samples)
- **Lion Nose Color** — Age vs. nose pigmentation in lions (92 samples)
- **Car Dimensions** — Vehicle measurements across brands (106 samples)
- **Animal Sleep** — Sleep patterns by diet and mass (78 samples)
- **Typing Speeds** — Typing performance data (168K+ samples)
- **Emoji Sentiment** — Sentiment scores for emojis (752 samples)
- **World Indicators** — Global population, life expectancy, income (1505 samples)
- **Jean Pockets** — Pocket measurements by gender (81 samples)
- **Banknote Dimensions** — Currency note measurements
- **Frog Toxicity/Reflectance** — Biological data for poison dart frogs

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
4. **Model Implementation** — Algorithm with explanations
5. **Model Evaluation** — Metrics, confusion matrices, learning curves
6. **Conclusions** — Key findings and takeaways

## 👤 Author

**Fatemeh**

---

⭐ If you find this helpful, please star the repository!
