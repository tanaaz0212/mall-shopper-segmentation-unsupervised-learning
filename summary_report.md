# Summary Report – Mall Shopper Profiling Using Unsupervised Learning

## 1. Project Overview
The objective of this project is to identify different groups of mall customers based on their shopping behaviour using unsupervised machine learning techniques. Customer segmentation helps businesses understand their customers and create better marketing strategies.

## 2. Dataset Description
The Mall Customer Segmentation dataset contains customer information such as:
- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

The dataset was explored and prepared before applying clustering algorithms.

## 3. Data Preprocessing
The following preprocessing steps were performed:
- Checked missing values and duplicate records.
- Removed unnecessary customer ID column from clustering features.
- Converted categorical gender values into numerical form.
- Created additional customer groups using feature engineering.
- Applied StandardScaler to scale numerical features.

## 4. Exploratory Data Analysis
Exploratory Data Analysis was performed using histograms, boxplots, scatterplots, countplots, and a correlation heatmap.

These visualizations helped understand customer age, income, spending patterns, and relationships between features.

## 5. Algorithms Used
Three unsupervised learning algorithms were implemented:

1. **K-Means Clustering:** Used to divide customers into groups based on similarities.
2. **Agglomerative Hierarchical Clustering:** Used to create customer groups through a hierarchical clustering approach.
3. **DBSCAN:** Used to identify dense customer groups and detect noise or outlier observations.

## 6. Model Evaluation
The clustering models were evaluated using:
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Score

A higher Silhouette Score and Calinski-Harabasz Score indicate better clustering, while a lower Davies-Bouldin Index indicates better separation between clusters.

The final model comparison was based on the evaluation results obtained in the notebook.

## 7. Customer Segmentation
The clustering results can help identify different customer categories, such as:
- High-value customers
- Careful spenders
- Potential customers
- Low-spending customers
- Average customers

These customer groups can help businesses understand shopping behaviour and customer preferences.

## 8. Business Recommendations
- Provide loyalty rewards to high-value customers.
- Offer discounts and special promotions to potential customers.
- Use targeted marketing campaigns for different customer groups.
- Develop strategies to improve engagement with low-spending customers.
- Use customer segmentation to improve marketing decisions.

## 9. Conclusion
This project demonstrates how unsupervised learning can be used for customer segmentation. K-Means, Agglomerative Clustering, and DBSCAN were applied to identify customer groups based on their characteristics.

The project provides useful insights into customer behaviour and shows how clustering techniques can support data-driven business decisions.
