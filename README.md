# ML-Algorithms-Explained

This repository contains detailed explanations and Python implementations of **five fundamental machine learning and data mining algorithms**:

1. **Linear Regression**
2. **Logistic Regression (Classification)**
3. **Decision Trees**
4. **K-Means Clustering**
5. **Association Rules (Apriori Algorithm)**

Each section includes a clear conceptual explanation and a practical Python implementation using libraries such as `scikit-learn`, `mlxtend`, `pandas`, and `matplotlib`.

---

## 📌 Algorithms Covered

### 🔹 1. Linear Regression
A supervised learning algorithm used to predict a continuous output based on one or more input features.

- **Concepts Covered:**
  - Line of best fit
  - Cost function (MSE)
  - Gradient descent
- **Implementation:** Using `scikit-learn` and from scratch

### 🔹 2. Logistic Regression (Classification)
A classification algorithm used to predict the probability of a binary outcome.

- **Concepts Covered:**
  - Sigmoid function
  - Cost function (Log loss)
  - Decision boundary
- **Implementation:** Binary classification using `scikit-learn`

### 🔹 3. Decision Trees
A supervised algorithm used for both classification and regression by creating a model that predicts the value of a target variable by learning decision rules from features.

- **Concepts Covered:**
  - Gini Index / Entropy
  - Information Gain
  - Tree pruning
- **Implementation:** Using `sklearn.tree.DecisionTreeClassifier`

### 🔹 4. K-Means Clustering
An unsupervised learning algorithm that groups data into `k` clusters based on similarity.

- **Concepts Covered:**
  - Centroid initialization
  - Inertia and convergence
  - Elbow method
- **Implementation:** Using `sklearn.cluster.KMeans`

### 🔹 5. Association Rules (Apriori Algorithm)
A data mining technique used to uncover relationships between variables in large datasets.

- **Concepts:**
  - Frequent Itemsets
  - Support, Confidence, Lift
  - Market Basket Analysis
- **Code:** With `mlxtend.frequent_patterns.apriori` and `association_rules`

---

## 📓 Notebook Guide

| Folder | Notebook | Topic | Data |
|---|---|---|---|
| `Linear_Regression` | `02_02e.ipynb` | Importing data with pandas | `brics.csv`, `brics.xlsx` |
| `Linear_Regression` | `03_02e.ipynb` | Summarizing data | `washers.csv` |
| `Linear_Regression` | `03_04e.ipynb` | Visualizing data | `vehicles.csv` |
| `Linear_Regression` | `04_02e.ipynb` | Handling missing data | `students.xlsx` |
| `Linear_Regression` | `04_04e.ipynb` | Normalizing data | `vehicles.csv` |
| `Linear_Regression` | `04_06e.ipynb` | Sampling data (train/test split) | `vehicles.csv` |
| `Linear_Regression` | `05_02e.ipynb` | Building a linear regression model | `bikes.csv` |
| `Logistic_Regression` | `04e.ipynb` | Classifying with logistic regression | `loan.csv` |
| `Decision_Trees` | `02e.ipynb` | Classification trees | `loan.csv` |
| `Decision_Trees` | `03e.ipynb` | Regression trees | `income.csv` |
| `K_Means` | `02e.ipynb` | Segmenting customers with k-means | `mallcustomers.csv` |
| `Association Rules` | `02_04e.ipynb` | Market basket analysis (apriori) | `groceries.csv` |

---

## 🛠️ Technologies Used

- Python 3.x
- Jupyter Notebooks / Python scripts
- Libraries: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `mlxtend`, `openpyxl`

---

## 💡 Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/Mark007-R/ML-Algorithms-Explained.git
   cd ML-Algorithms-Explained
   ```
2. **Create a virtual environment and install the dependencies**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Open the notebooks**
   ```bash
   jupyter notebook
   ```
   Open each notebook from its own folder so the dataset files next to it are found.
