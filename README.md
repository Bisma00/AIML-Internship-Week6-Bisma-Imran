# 🤖 AI/ML Internship — Week 06
# Unsupervised Learning & Customer Segmentation using Clustering Algorithms

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Unsupervised Learning](https://img.shields.io/badge/Machine%20Learning-Unsupervised-purple)
![Clustering](https://img.shields.io/badge/Technique-Clustering-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

# 📌 Project Overview

This project was completed as part of my **AI/ML Internship — Week 06**, focusing on **Unsupervised Machine Learning and Customer Segmentation**.

The objective was to discover hidden customer groups within a retail dataset using multiple clustering algorithms and evaluate their effectiveness using clustering validation metrics.

Unlike supervised learning, no target variable was provided. Instead, the models identified natural patterns and customer segments based on purchasing behavior and income characteristics.

The project covers a complete clustering workflow including:

✅ Exploratory Data Analysis (EDA)  
✅ Data Preprocessing  
✅ Feature Scaling  
✅ K-Means Clustering  
✅ Hierarchical Clustering (Ward Method)  
✅ DBSCAN Clustering  
✅ Elbow Method Analysis  
✅ Silhouette Analysis  
✅ Dendrogram Analysis  
✅ Cluster Visualization  
✅ Algorithm Comparison  
✅ Model Saving & Reloading

---

# 📂 Dataset Information

## Mall Customer Segmentation Dataset

The dataset contains customer information collected from a shopping mall.

### Features

| Feature | Description |
|----------|-------------|
| CustomerID | Unique Customer Identifier |
| Gender | Male / Female |
| Age | Customer Age |
| Annual Income (k$) | Annual Income |
| Spending Score (1-100) | Spending Behavior Score |

---

# 📊 Dataset Shape

| Rows | Columns |
|--------|---------|
| 200 | 5 |

---

# 🎯 Project Objective

The goal of this project is to identify naturally occurring customer groups using unsupervised learning techniques.

Customer segmentation helps businesses:

- Understand customer behavior
- Design personalized marketing campaigns
- Improve customer retention
- Increase revenue through targeted promotions
- Identify high-value customers

---

# ⚙️ Technologies & Libraries Used

## 🖥️ Programming Language

- Python

## 📚 Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- SciPy
- Joblib

---

# 🧹 Data Preprocessing

The following preprocessing steps were performed before clustering.

## Feature Selection

The clustering models were trained using:

```python
[
    "Annual Income (k$)",
    "Spending Score (1-100)"
]
```

These variables provided the clearest customer separation.

---

## Feature Scaling

Since clustering algorithms rely on distance calculations, standardization was applied using:

```python
StandardScaler()
```

This ensured that both features contributed equally to cluster formation.

---

# 🔍 Clustering Algorithms Implemented

---

# 1️⃣ K-Means Clustering

## Purpose

K-Means was used as the primary partition-based clustering algorithm.

---

## Model Configuration

```python
KMeans(
    n_clusters=5,
    init='k-means++',
    n_init=10,
    random_state=42
)
```

---

## Optimal Cluster Selection

Multiple K values were evaluated:

```python
K = 2 → 12
```

using:

- Elbow Method
- Silhouette Score Analysis

---

## Best K Value

```python
K = 5
```

### Evidence

#### Elbow Method

The inertia curve shows a clear elbow at K = 5, indicating diminishing returns beyond this point.

#### Silhouette Analysis

The highest silhouette score was achieved at K = 5.

---

## K-Means Performance

| Metric | Score |
|----------|----------|
| Silhouette Score | 0.555 |
| Davies-Bouldin Index | 0.57 |

---

# 2️⃣ Hierarchical Clustering (Ward Method)

## Purpose

Hierarchical clustering was used to understand customer relationships through a tree-like clustering structure.

---

## Model Configuration

```python
AgglomerativeClustering(
    n_clusters=5,
    linkage='ward'
)
```

---

## Analysis Performed

- Ward Linkage
- Dendrogram Visualization
- Cluster Formation Analysis

---

## Key Observation

Ward linkage produced well-balanced clusters with performance comparable to K-Means.

---

## Hierarchical Performance

| Metric | Score |
|----------|----------|
| Silhouette Score | 0.555 |
| Davies-Bouldin Index | 0.58 |

---

# 3️⃣ DBSCAN Clustering

## Purpose

DBSCAN was implemented to identify density-based clusters and detect potential outliers.

---

## Model Configuration

```python
DBSCAN(
    eps=0.3,
    min_samples=7
)
```

---

## Advantages

- No need to specify K
- Detects arbitrary cluster shapes
- Identifies outliers automatically
- Handles noise effectively

---

## DBSCAN Performance

| Metric | Score |
|----------|----------|
| Silhouette Score | 0.645 |
| Davies-Bouldin Index | 0.417 |

---

# 📊 Cluster Evaluation Metrics

The following metrics were used to compare clustering quality.

---

## Silhouette Score

Measures:

```text
Cluster Cohesion + Cluster Separation
```

Interpretation:

- Higher = Better
- Range: -1 to +1

---

## Davies-Bouldin Index

Measures:

```text
Average Similarity Between Clusters
```

Interpretation:

- Lower = Better

---

# 📈 Customer Segments Discovered

The clustering algorithms identified multiple customer groups.

---

## Segment 1 — High Income, High Spending

Characteristics:

- Premium customers
- Strong purchasing power

Business Strategy:

- VIP Programs
- Loyalty Rewards
- Premium Recommendations

---

## Segment 2 — High Income, Low Spending

Characteristics:

- Wealthy but conservative spenders

Business Strategy:

- Personalized Promotions
- Upselling Opportunities

---

## Segment 3 — Average Income, Average Spending

Characteristics:

- Regular customers
- Stable purchasing behavior

Business Strategy:

- Retention Campaigns
- Seasonal Promotions

---

## Segment 4 — Low Income, High Spending

Characteristics:

- Highly engaged shoppers

Business Strategy:

- Trend-Based Marketing
- Targeted Offers

---

## Segment 5 — Low Income, Low Spending

Characteristics:

- Budget-conscious customers

Business Strategy:

- Discount Campaigns
- Bundle Offers

---

# 📊 Project Dashboard

## Comprehensive Clustering Dashboard

![Week 06 Dashboard](week6_dashboard.png)

The dashboard contains:

### Elbow Method Analysis
Determines the optimal number of clusters.

### Silhouette Score Analysis
Measures clustering quality across different K values.

### K-Means Cluster Visualization
Displays customer segmentation and cluster centroids.

### Ward Dendrogram
Shows hierarchical cluster relationships.

### DBSCAN Silhouette Analysis
Evaluates density-based clustering quality.

### Algorithm Comparison
Compares clustering performance using:

- Silhouette Score
- Davies-Bouldin Index

---

# 🏆 Algorithm Comparison

| Algorithm | Silhouette Score | Davies-Bouldin Index |
|------------|------------------|----------------------|
| K-Means | 0.555 | 0.57 |
| PCA + K-Means | 0.39 | 0.80 |
| Hierarchical (Ward) | 0.555 | 0.58 |
| DBSCAN | **0.645** | **0.417** |

---

# 🥇 Best Performing Algorithm

# ✅ DBSCAN

DBSCAN achieved the strongest clustering performance because it provided:

- Highest Silhouette Score
- Lowest Davies-Bouldin Index
- Better cluster separation
- Effective noise detection
- No requirement for predefined K

---

# 📌 Key Findings

## Finding 1

Customer spending behavior is not solely dependent on income level.

Some high-income customers exhibited low spending habits.

---

## Finding 2

A distinct customer segment showed high spending despite moderate income levels.

---

## Finding 3

The strongest segmentation emerged using:

```python
Annual Income (k$)
Spending Score (1-100)
```

rather than using all available features.

---

## Finding 4

DBSCAN identified natural cluster structures more effectively than partition-based methods.

---

# 💾 Model Saving & Reloading

The final clustering model was saved using Joblib.

## Save Model

```python
joblib.dump(best_model, "week6_best_model.pkl")
```

## Reload Model

```python
loaded_model = joblib.load("week6_best_model.pkl")
```

---

# 📁 Repository Structure

```text
📦 AI-ML-Internship-Week06
│
├── Week6_Unsupervised_Learning_Model_Tuning_Bisma_Imran.ipynb
├── week6_dashboard.png
├── week6_best_model.pkl
├── README.md
│
├── visualizations/
│   ├── elbow_method.png
│   ├── silhouette_analysis.png
│   ├── kmeans_clusters.png
│   ├── ward_dendrogram.png
│   ├── dbscan_silhouette.png
│   └── algorithm_comparison.png
│
└── dataset/
    └── Mall_Customers.csv
```

---

# 🧠 Major Learnings

This project improved my understanding of:

- Unsupervised Learning
- Customer Segmentation
- K-Means Clustering
- Hierarchical Clustering
- DBSCAN
- Cluster Validation Metrics
- Distance-Based Learning
- Density-Based Learning
- Dendrogram Interpretation
- Model Evaluation without Labels

---

# 🚀 Future Improvements

Possible future enhancements include:

- Gaussian Mixture Models (GMM)
- Spectral Clustering
- HDBSCAN
- Fuzzy C-Means
- Interactive Streamlit Dashboard
- Automated Cluster Selection
- Real-Time Customer Segmentation System

---

# 👨‍💻 Author

**Bisma Imran**  
BS Computer Science Student  
AI/ML Internship — Week 06  
Unsupervised Learning & Customer Segmentation

---

⭐ If you found this project useful, consider giving the repository a star.
