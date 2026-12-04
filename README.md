# mall-shopper-segmentation-unsupervised-learning
## Project Overview

Mall Shopper Profiling is an Unsupervised Machine Learning project that focuses on customer segmentation.

The main objective of this project is to identify different groups of mall customers based on their demographic information, annual income and spending behaviour.

Customer segmentation helps retail businesses understand their customers, identify shopping patterns and develop effective marketing strategies.

This project applies three clustering algorithms: K-Means, Agglomerative Hierarchical Clustering and DBSCAN.

## Dataset Information

**Dataset Name:** Mall Customer Segmentation Data

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

The dataset contains 200 customer records with the following original features:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Project Objectives

- Understand customer demographics and spending behaviour.
- Perform Exploratory Data Analysis (EDA).
- Apply feature engineering and data preprocessing.
- Segment customers using different clustering algorithms.
- Compare clustering performance using evaluation metrics.
- Identify meaningful customer personas.
- Provide business recommendations based on customer segments.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib

## Project Workflow

### 1. Data Loading and Exploratory Data Analysis

- Load and inspect the dataset.
- Check missing values and duplicate records.
- Analyse customer age, gender, annual income and spending score.
- Perform univariate and bivariate analysis.
- Create visualizations to understand customer behaviour.

### 2. Feature Engineering and Preprocessing

- Encode the Gender column into numerical values.
- Create IncomeGroup, AgeGroup and SpendingCategory features.
- Prepare 2D and five-feature datasets.
- Apply StandardScaler to standardize numerical features.

### 3. K-Means Clustering

- Use the Elbow Method to identify the number of clusters.
- Calculate Silhouette Scores.
- Perform 2D and five-feature clustering experiments.
- Visualize clusters and centroids.
- Analyse customer cluster profiles.

### 4. Agglomerative Hierarchical Clustering

- Generate a hierarchical clustering dendrogram.
- Select the number of clusters using dendrogram analysis.
- Experiment with Ward, Complete and Average linkage methods.
- Compare clustering results using Silhouette Scores.
- Visualize and analyse customer groups.

### 5. DBSCAN Clustering

- Generate a k-NN distance plot.
- Select suitable epsilon and min_samples values.
- Perform hyperparameter tuning.
- Identify customer clusters and noise points.
- Visualize and analyse DBSCAN results.

### 6. Algorithm Comparison and Business Interpretation

The three clustering algorithms are compared using:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Number of clusters
- Noise percentage

Customer segments are interpreted using their average age, annual income and spending score.

### 7. Model Saving and Deployment

The fitted StandardScaler and K-Means clustering model are saved using Joblib.

A prediction function is developed to assign a new customer to an existing cluster and identify the corresponding customer persona.

## Customer Personas

The project explores the following customer personas based on cluster characteristics:

- **Big Spenders:** Customers with high annual income and high spending scores.
- **Budget Shoppers:** Customers with relatively low income and low spending scores.
- **Careful Spenders:** Customers with high income but relatively low spending scores.
- **Young Aspirers:** Younger customers with relatively high spending scores.
- **Mature Savers:** Customers who may require more personalized shopping offers.

These personas are interpreted using actual cluster profiles.

## Business Recommendations

The mall can use customer segmentation to improve its marketing strategies.

- Offer premium memberships and exclusive rewards to Big Spenders.
- Provide discounts and value-for-money deals to Budget Shoppers.
- Introduce personalized offers for Careful Spenders.
- Use social media campaigns and trendy promotions for Young Aspirers.
- Provide seasonal discounts and family-oriented offers for Mature Savers.

## Model Evaluation

The clustering algorithms are evaluated using internal clustering metrics.

The comparison results help identify the most suitable algorithm based on cluster separation, compactness, noise points and business interpretability.

The actual evaluation scores and selected algorithm are available in the Jupyter Notebook.

## Saved Model Files

- `mall_scaler.pkl` – Saved StandardScaler.
- `mall_segmentation_model.pkl` – Saved K-Means clustering model.

## Repository Structure

```text
mall-shopper-segmentation-unsupervised-learning/
│
├── MallShopperSegmentation_UnsupervisedLearning.ipynb
├── Mall_Customers.csv
├── mall_scaler.pkl
├── mall_segmentation_model.pkl
├── summary_report.md
├── requirements.txt
└── README.md
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/mall-shopper-segmentation-unsupervised-learning.git
```

### Step 2: Open the Project Folder

```bash
cd mall-shopper-segmentation-unsupervised-learning
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

`MallShopperSegmentation_UnsupervisedLearning.ipynb`

Run all cells from top to bottom to reproduce the analysis.

## Project Deliverables

- Fully executed Jupyter Notebook.
- Saved clustering model.
- Saved StandardScaler.
- Summary report.
- Requirements file.
- Project documentation.
