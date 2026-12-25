# Week 4: Unsupervised Learning & Customer Segmentation

## Project Overview

This project was completed as part of **Week 4 – Task 4** of the IT Simplera Machine Learning Internship.

The objective is to perform customer segmentation using unsupervised machine learning techniques. The project applies clustering algorithms to group credit card customers according to their purchasing behaviour, payment patterns, balances, and cash advance usage.

Two clustering techniques are implemented and compared:
- K-Means Clustering
- Agglomerative Hierarchical Clustering

## Dataset

**Dataset Name:** Credit Card Dataset for Clustering

**File:** `CC GENERAL.csv`

**Dataset Size:** 8,950 customer records and 18 columns.

The dataset contains information about credit card customers, including:
- Customer balance
- Purchases
- One-off purchases
- Installment purchases
- Cash advances
- Purchase frequency
- Credit limit
- Payments
- Full payment percentage
- Tenure

The `CUST_ID` column was removed because it is an identifier rather than a useful clustering feature.

Missing values were handled using median imputation.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Workflow

### Part 1: K-Means Clustering

The following steps were performed:

1. Loaded and explored the dataset.
2. Removed the customer ID column.
3. Handled missing values using median imputation.
4. Standardized the numerical features using StandardScaler.
5. Applied K-Means clustering for values of K from 2 to 10.
6. Used the Elbow Method to examine the optimal number of clusters.
7. Calculated Silhouette Scores to evaluate clustering quality.
8. Selected K = 3 for the final model.
9. Assigned cluster labels to customers.
10. Analyzed cluster profiles using group means and a heatmap.

### Part 2: Hierarchical Clustering

The following steps were performed:

1. Selected a random sample of 300 customers.
2. Applied Ward's linkage using SciPy.
3. Created a dendrogram to visualize hierarchical relationships.
4. Applied Agglomerative Clustering with three clusters.
5. Compared hierarchical clustering results with K-Means using a cross-tabulation.

## Results

### K-Means Clustering

The selected number of clusters was **K = 3**.

The highest Silhouette Score among the tested values was obtained at K = 3.

**Silhouette Score: 0.2400**

### Customer Segments

Three customer segments were identified:

**Cluster 0 – High-Spending Active Customers**

- High average purchase amount.
- Frequent purchasing activity.
- Higher payment amounts.
- Active use of credit cards for purchases.

**Cluster 1 – Low-Activity Customers**

- Lower average purchase amount.
- Lower purchase frequency.
- Relatively low credit balances and payments.
- Less active purchasing behaviour.

**Cluster 2 – Cash Advance Users**

- High average balance.
- High cash advance amount.
- Frequent cash advance transactions.
- Lower purchase activity.
- Low full-payment percentage.

## Clustering Evaluation

K-Means and Hierarchical Clustering were compared using the same sample of 300 customers.

| Evaluation Metric | Result |
|---|---:|
| Adjusted Rand Index (ARI) | 0.4205 |
| Normalized Mutual Information (NMI) | 0.4642 |

These results indicate moderate agreement between the two clustering methods. Both methods identified some similar customer groupings, although their assignments were not identical.

## Conclusion

This project demonstrated how unsupervised machine learning can be used for customer segmentation.

K-Means clustering identified three meaningful customer groups based on their credit card behaviour. Hierarchical clustering provided an additional way to examine customer similarities through a dendrogram.

The results can help businesses understand different customer behaviours and develop more targeted marketing strategies, improve customer engagement, and design suitable financial services.

## Repository Structure

```text
Week4-Customer-Segmentation/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── CC GENERAL.csv
│
└── notebooks/
    └── week4_clustering.ipynb
```

## Internship Information

**Organization:** IT Simplera  
**Program:** Machine Learning Internship  
**Week:** 04  
**Task:** Unsupervised Learning & Customer Segmentation  
**Submitted by:** Mehwish Fazal  
**Program:** BS Artificial Intelligence – 5th Semester
