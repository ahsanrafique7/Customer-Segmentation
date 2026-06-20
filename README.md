# Customer Segmentation Project

## Project Overview
This project performs customer segmentation using a Mall Customers dataset. The goal is to analyze customer demographics and behavior, apply clustering techniques, and visualize the resulting customer segments.

## What was done
- Loaded the dataset from `Dataset/Mall Customers.xlsx`.
- Conducted exploratory data analysis (EDA) including:
  - data inspection and quality checks
  - statistical summaries
  - distribution analysis
  - categorical value counts
  - correlation analysis
  - outlier detection
- Applied K-Means clustering to segment customers based on:
  - Age
  - Annual Income (k$)
  - Spending Score (1-100)
- Used scaling and the elbow method to select the number of clusters.
- Visualized clusters using:
  - Annual Income vs Spending Score scatter plot
  - PCA 2D projection
  - t-SNE 2D projection
- Added marketing strategy suggestions for the identified customer segments.

## Key Results
- Identified distinct customer segments with different spending and income profiles.
- Generated insights into customer behavior for targeted marketing.
- Produced visualizations to understand cluster separation and structure.

## Files
- `Customer_Segmentation.ipynb`: Main Jupyter notebook containing the analysis.
- `Dataset/Mall Customers.xlsx`: Data source used for the project.
- `README.md`: Project summary and overview.

## Notes
- The analysis uses Python libraries including pandas, numpy, seaborn, matplotlib, scikit-learn, and scipy.
- Clustering and visualization help inform segment-specific marketing strategies.
