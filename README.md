# SmartCart — E-commerce Customer Segmentation System

SmartCart is an unsupervised machine learning project that segments e-commerce customers into distinct groups based on demographics, spending behavior, and engagement patterns. The goal is to turn raw customer data into actionable, cluster-specific business strategies.

## Overview

The pipeline cleans and transforms raw customer data, reduces dimensionality with PCA, and applies clustering algorithms to identify natural customer groups. Each resulting cluster is profiled and mapped to a targeted marketing strategy.

→ Dataset: customer demographic, purchase, and campaign-response records
→ Techniques: feature engineering, PCA, K-Means, Agglomerative Clustering
→ Output: 4 customer segments with tailored business recommendations

## Workflow

**1. Data Preprocessing**
- Handled missing values in Income using median imputation
- Checked dataset shape and null distribution

**2. Feature Engineering**
- Derived Age from Year_Birth
- Computed Customer_Tenure_Days from Dt_Customer relative to the most recent signup
- Aggregated total spending across product categories (wines, fruits, meat, fish, sweets, gold)
- Combined Kidhome and Teenhome into Total_Children
- Simplified Education into Undergraduate, Graduate, and Postgraduate
- Grouped Marital_Status into Living_With (Partner / Alone)
- Dropped redundant raw columns after engineering

**3. Outlier Removal**
- Visualized feature relationships with pair plots
- Removed unrealistic Age (90+) and Income (600,000+) values

**4. Encoding & Scaling**
- One-hot encoded categorical features (Education, Living_With)
- Standardized all features using StandardScaler

**5. Dimensionality Reduction**
- Applied PCA (3 components) for visualization and clustering input
- Reviewed explained variance ratio

**6. Determining Optimal Clusters**
- Elbow Method with KneeLocator to find the optimal K
- Silhouette Score analysis across a range of K values

**7. Clustering**
- K-Means clustering (K=4)
- Agglomerative Clustering (ward linkage, 4 clusters)
- 3D visualization of clusters in PCA space

**8. Cluster Characterization**
- Grouped and summarized mean feature values per cluster
- Visualized income vs. spending patterns by cluster

## Customer Segments

| Cluster | Segment | Key Traits | Priority |
|---|---|---|---|
| C0 | Family Shoppers | More children, partnered, lower purchase frequency, weaker campaign response | ⭐⭐ |
| C1 | Loyal Customers | Higher store purchases, lower web visits, mostly partnered | ⭐⭐⭐ |
| C2 | Digital Browsers | High website activity, low purchasing, average income | ⭐ |
| C3 | Best ROI Customers | High income, high spending, strong campaign response | ⭐⭐⭐⭐⭐ |

### Business Strategy by Segment

→ **Family Shoppers (C0):** discount coupons, family bundles, festival promotions, kids/household recommendations
→ **Loyal Customers (C1):** loyalty programs, reward points, membership benefits, early access offers
→ **Digital Browsers (C2):** personalized web recommendations, email marketing, digital coupons, retargeting ads
→ **Best ROI Customers (C3):** premium services, VIP membership, exclusive products, priority support

## Key Insight

Cluster C3 generates the highest return on investment and warrants premium treatment, while C1 should be retained through loyalty incentives. C0 is price-sensitive and responds well to discounts, and C2 is highly engaged online but converts poorly, making it a strong target for digital marketing.

## Tech Stack

→ Python
→ Pandas, NumPy
→ Matplotlib, Seaborn
→ Scikit-learn (OneHotEncoder, StandardScaler, PCA, KMeans, AgglomerativeClustering, silhouette_score)
→ Kneed (KneeLocator)

## Project Structure

```
smartcart-customer-segmentation/
│
├── smartcart.ipynb              # Full analysis and clustering pipeline
├── smartcart_customers.csv      # Raw customer dataset
└── README.md
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed
jupyter notebook smartcart.ipynb
```

## Contact

**Muhammad Talha**
→ LinkedIn: [linkedin.com/in/muhammad-talha12b](https://www.linkedin.com/in/muhammad-talha12b)
→ Email: your-email@example.com
