# 🛒 SmartCart – E-commerce Customer Segmentation System

### Transforming Customer Data into Actionable Business Insights

SmartCart is an end-to-end Data Science and Unsupervised Machine Learning project that analyzes customer demographics, purchasing behaviour, spending patterns and marketing campaign interactions to identify meaningful customer segments.

Using Exploratory Data Analysis (EDA), Principal Component Analysis (PCA), K-Means and Hierarchical Agglomerative Clustering, the project discovers customer groups and translates analytical findings into actionable business and marketing strategies.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Dataset Overview](#-dataset-overview)
- [Technology Stack](#-technology-stack)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Data Preprocessing](#-data-preprocessing)
- [Dimensionality Reduction](#-dimensionality-reduction-using-pca)
- [Customer Clustering](#-customer-clustering)
- [Model Evaluation](#-model-evaluation)
- [Customer Segmentation](#-customer-segmentation-and-business-insights)
- [Visualizations](#-project-visualizations)
- [Installation and Execution](#-installation-and-execution)
- [Project Structure](#-project-structure)
- [Key Learnings](#-key-learnings)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Project Overview

In the competitive e-commerce industry, understanding customer behaviour is essential for developing effective marketing strategies and improving customer retention.

Customers differ in their income, purchasing frequency, product preferences, household composition and responses to marketing campaigns.

SmartCart uses data analysis and unsupervised machine learning to identify these behavioural patterns and group customers based on similarities.

The project aims to help businesses:

- Understand different customer purchasing patterns.
- Identify high-value and potentially loyal customers.
- Discover customer groups based on income and spending behaviour.
- Understand online and offline purchasing preferences.
- Develop targeted marketing campaigns.
- Make data-driven business decisions.

---

## 🎯 Business Problem

E-commerce businesses collect large amounts of customer data but often struggle to convert that information into actionable business insights.

Applying the same marketing strategy to every customer can result in ineffective campaigns, missed opportunities and poor customer engagement.

For example:

- Some customers are highly price-sensitive.
- Some customers have high purchasing power and spending capacity.
- Some customers frequently browse online platforms.
- Some customers respond positively to promotional campaigns.
- Some customers prefer physical stores over online shopping.

### Problem Statement

**How can customer demographic information and purchasing behaviour be analyzed to identify distinct customer segments and develop personalized marketing strategies?**

### Proposed Solution

SmartCart applies Exploratory Data Analysis, data preprocessing, dimensionality reduction and clustering algorithms to discover meaningful customer groups.

The resulting segments can help businesses develop targeted promotions, improve customer engagement and identify opportunities for customer retention and revenue growth.

---

## 🎯 Project Objectives

1. Analyze customer demographics and purchasing behaviour.
2. Perform Exploratory Data Analysis to discover meaningful patterns.
3. Clean and preprocess customer information.
4. Perform feature engineering and categorical encoding.
5. Apply feature scaling to prepare data for clustering.
6. Reduce dimensionality using Principal Component Analysis.
7. Explore suitable cluster counts using the Elbow Method and Silhouette Analysis.
8. Implement K-Means and Hierarchical Agglomerative Clustering.
9. Evaluate clustering performance using appropriate metrics.
10. Profile customer segments and develop business recommendations.

---

## 📊 Dataset Overview

The project uses an e-commerce customer marketing dataset containing demographic, purchasing and marketing campaign information.

### Dataset Statistics

| Parameter | Value |
|---|---:|
| Original Records | 2,240 |
| Original Features | 22 |
| Missing Income Values | 24 |
| Records After Outlier Filtering | 2,236 |
| Features After Encoding | 18 |

### Feature Categories

| Category | Features | Description |
|---|---|---|
| Demographics | Age, Income, Education, Marital Status | Customer background |
| Family Information | Kidhome, Teenhome | Household composition |
| Product Spending | MntWines, MntFruits, MntMeatProducts, etc. | Spending across product categories |
| Purchasing Behaviour | NumWebPurchases, NumStorePurchases, NumCatalogPurchases | Purchasing channel preferences |
| Website Activity | NumWebVisitsMonth | Online engagement |
| Marketing Campaigns | AcceptedCmp1–AcceptedCmp5, Response | Campaign interactions |
| Customer Activity | Recency | Days since last purchase |

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and preprocessing |
| SciPy | Hierarchical clustering |
| Kneed | Elbow point detection |
| Jupyter Notebook | Interactive development environment |

---

## ⚙️ Project Workflow

The project follows an end-to-end Data Science workflow.

```text
             CUSTOMER DATASET
                    |
                    v
          DATA UNDERSTANDING
                    |
                    v
       EXPLORATORY DATA ANALYSIS
                    |
                    v
             DATA CLEANING
                    |
                    v
          FEATURE ENGINEERING
                    |
                    v
          CATEGORICAL ENCODING
                    |
                    v
             FEATURE SCALING
                    |
                    v
          DIMENSIONALITY REDUCTION
                  (PCA)
                    |
                    v
          OPTIMAL CLUSTER ANALYSIS
                    |
             +------+------+
             v             v
         K-MEANS      HIERARCHICAL
        CLUSTERING     CLUSTERING
             |             |
             +------+------+
                    |
                    v
          CLUSTER EVALUATION
                    |
                    v
          CUSTOMER PROFILING
                    |
                    v
         BUSINESS RECOMMENDATIONS
```

---

## 📈 Exploratory Data Analysis

Exploratory Data Analysis is performed to understand customer characteristics and discover relationships between different features.

Major areas of analysis include:

- Customer age and income distribution.
- Household composition and family structure.
- Spending across product categories.
- Online, catalogue and physical store purchases.
- Website engagement and customer activity.
- Marketing campaign acceptance.
- Correlation between numerical features.

The objective is to understand customer behaviour before applying machine learning algorithms.

---

## 🧹 Data Preprocessing

Data preprocessing prepares the customer dataset for machine learning.

The following operations are performed:

- Missing value identification and treatment.
- Duplicate record detection.
- Outlier investigation and filtering.
- Feature engineering.
- Categorical feature encoding.
- Numerical feature scaling.

After preprocessing and outlier filtering, the dataset contains 2,236 customer records.

---

## 📉 Dimensionality Reduction Using PCA

Principal Component Analysis (PCA) is used to reduce the dimensionality of the dataset while retaining important information.

It transforms correlated features into a smaller set of uncorrelated principal components. PCA also helps visualize high-dimensional customer data in two-dimensional and three-dimensional spaces.

### PCA Results

| Principal Component | Explained Variance |
|---|---:|
| PC1 | 23.16% |
| PC2 | 11.39% |
| PC3 | 10.41% |
| **Total** | **44.95%** |

The first three principal components retain approximately 44.95% of the total variance.

---

## 🤖 Customer Clustering

SmartCart explores two unsupervised machine learning algorithms.

### 1. K-Means Clustering

K-Means partitions customers into groups based on similarities in their feature representations.

The algorithm works by:

1. Selecting the number of clusters.
2. Initializing cluster centroids.
3. Assigning customers to their nearest centroid.
4. Updating centroids based on assigned customers.
5. Repeating the process until convergence.

### 2. Hierarchical Agglomerative Clustering

Hierarchical clustering follows a bottom-up approach.

Initially, every customer is treated as an individual cluster. Similar clusters are progressively merged based on distance and linkage criteria.

This approach helps explore hierarchical relationships between customer groups.

---

## 📊 Model Evaluation

Clustering performance is evaluated using three important metrics.

| Metric | Purpose |
|---|---|
| Silhouette Score | Measures cluster cohesion and separation |
| Davies-Bouldin Index | Measures similarity between clusters |
| Calinski-Harabasz Index | Evaluates between-cluster dispersion relative to within-cluster dispersion |

### Model Comparison

| Evaluation Metric | K-Means | Agglomerative |
|---|---:|---:|
| Silhouette Score | 0.3984 | 0.3793 |
| Davies-Bouldin Index | 1.0497 | 1.0683 |
| Calinski-Harabasz Index | 1387.58 | 1301.75 |

Based on these recorded results, K-Means performs slightly better than Agglomerative Clustering across the three evaluation metrics.

**Note:** Four clusters are used for the business-oriented segmentation analysis. Further investigation of alternative cluster counts is required before claiming that four is the mathematically optimal solution.

---

## 👥 Customer Segmentation and Business Insights

The business analysis explores four major customer behavioural profiles.

| Segment | Customer Profile | Characteristics |
|---|---|---|
| C0 | Family Shoppers | Larger household responsibilities and family-oriented purchasing patterns |
| C1 | Loyalty Customers | Potential for repeat purchases and loyalty-based engagement |
| C2 | Digital Browsers | Higher website activity and digital engagement |
| C3 | High-Value Singles | Fewer household dependents and stronger campaign response |

### Understanding Customer Profiles

**C0 – Family Shoppers**  
These customers can be targeted with family-oriented product bundles, seasonal discounts and promotional coupons.

**C1 – Loyalty Customers**  
These customers can be encouraged to make repeat purchases through loyalty programmes, membership benefits and personalized rewards.

**C2 – Digital Browsers**  
These customers can be targeted through digital promotions, personalized advertisements and online product recommendations.

**C3 – High-Value Singles**  
These customers can be approached with premium services, exclusive offers and personalized product recommendations.

*These are business-oriented profiles from the project analysis. Their mapping to the actual numerical model clusters must be validated using cluster-level statistics.*

---

## 💡 Business Recommendations

Customer segmentation becomes valuable when analytical findings are translated into business strategies.

| Customer Segment | Marketing Strategy |
|---|---|
| Family Shoppers | Family bundles, coupons and discounts |
| Loyalty Customers | Loyalty points and repeat-purchase rewards |
| Digital Browsers | Personalized advertisements and online promotions |
| High-Value Singles | Premium services and exclusive offers |

### Income and Spending Analysis

| Customer Behaviour | Potential Strategy |
|---|---|
| Low Income, Low Spending | Affordable products and introductory offers |
| High Income, High Spending | Premium products and exclusive services |
| High Income, Low Spending | Personalized engagement and conversion campaigns |
| Moderate Income, High Spending | Upselling and cross-selling opportunities |

These recommendations should be validated against actual customer-level and cluster-level statistics.

---

## 🖼️ Project Visualizations

The following visualizations represent the different stages of customer segmentation, exploratory data analysis, clustering and model evaluation.

### 1. Pair Plot of Relevant Features

Explores pairwise relationships and distributions among selected customer features.

![Pair Plot of Relevant Features](images/pair_plot_of_relative_features.webp)

### 2. Correlation Heatmap

Displays correlations between important numerical customer features.

![Correlation Heatmap](images/heatMap.webp)

### 3. 3D PCA Visualization

Visualizes customer data projected onto the first three principal components.

![3D PCA Visualization](images/pca_3d_visualization.webp)

### 4. Elbow Method

Uses Within-Cluster Sum of Squares (WCSS) to identify a suitable number of clusters.

![Elbow Method](images/K_value_with_elbow_method.webp)

### 5. Silhouette Score Analysis

Evaluates cluster cohesion and separation for different values of K.

![Silhouette Score Analysis](images/K_value_with_Silhouette_Score.webp)

### 6. Combined Clustering Evaluation

Combines WCSS and Silhouette Scores to compare different cluster counts.

![Combined Clustering Evaluation](images/Combine_plot.webp)

### 7. K-Means Clustering

Visualizes customer groups identified using the K-Means clustering algorithm.

![K-Means Clustering](images/K_means_clustering.webp)

### 8. Agglomerative Clustering

Visualizes customer groups identified using Hierarchical Agglomerative Clustering.

![Agglomerative Clustering](images/Agglomerative_Clustering.webp)

### 9. Characterization of Clusters

Shows the distribution and characteristics of customers across identified clusters.

![Characterization of Clusters](images/Characterization_of_clusters.webp)

### 10. Income and Spending Pattern

Visualizes the relationship between customer income and total spending across customer segments.

![Income and Spending Pattern](images/Income_And_Spending_pattern.webp)

---

## 🚀 Installation and Execution

### Prerequisites

- Python 3.10 or above.
- Jupyter Notebook or JupyterLab.
- Git.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd SmartCart
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Execute the Notebook

Open `smartcart.ipynb` and execute the cells sequentially. Ensure that the dataset is available at the file path specified in the notebook.

---

## 📁 Project Structure

```text
SmartCart/
│
├── smartcart.ipynb
├── smartcart_customers.csv
├── images/
│   ├── pair_plot_of_relative_features.webp
│   ├── heatMap.webp
│   ├── pca_3d_visualization.webp
│   ├── K_value_with_elbow_method.webp
│   ├── K_value_with_Silhouette_Score.webp
│   ├── Combine_plot.webp
│   ├── K_means_clustering.webp
│   ├── Agglomerative_Clustering.webp
│   ├── Characterization_of_clusters.webp
│   └── Income_And_Spending_pattern.webp
│
├── reports/
│   ├── CALCULATIONS_AND_FINDINGS.md
│   └── clustering_evaluation.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📚 Key Learnings

Through this project, the following concepts were explored:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature engineering.
- Categorical encoding and feature scaling.
- Dimensionality reduction using PCA.
- Unsupervised Machine Learning.
- K-Means clustering.
- Hierarchical Agglomerative Clustering.
- Clustering evaluation metrics.
- Customer behaviour analysis.
- Translating machine learning results into business insights.

---

## 🔮 Future Improvements

Potential enhancements to SmartCart include:

- Developing an interactive Streamlit dashboard.
- Adding interactive customer segmentation visualizations.
- Exploring DBSCAN and Gaussian Mixture Models.
- Improving cluster selection using multiple evaluation techniques.
- Developing customer-level segment prediction for new observations.
- Integrating customer lifetime value analysis.
- Implementing personalized product recommendation strategies.
- Evaluating marketing strategies through controlled experiments.

---

## 👨‍💻 Author

**Uday**  
BE – Information Technology  

Interests: Data Science | Machine Learning | Python | Data Analytics

---

⭐ If you find this project interesting, consider giving the repository a star!
