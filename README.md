# Customer Segmentation Analysis (OIBSIP – Data Analytics, Level 1 Task 2)

## What This Project Is About
Not every customer shops the same way, so sending the same promotion to everyone usually wastes marketing budget. In this project, I grouped customers from a retail marketing dataset (`ifood_df.csv`) into distinct segments using K-Means clustering so a business can see who its high-value buyers are, who only shops on discounts, and who might be drifting away.

## Tools Used
- Python (Pandas, NumPy)
- Scikit-Learn (`StandardScaler`, `KMeans`, `silhouette_score`)
- Matplotlib & Seaborn

## How I Approached It
1. **Data Cleanup:** Checked for nulls and removed duplicate rows along with two constant columns (`Z_CostContact`, `Z_Revenue`) that didn't add any useful signal.
2. **Feature Engineering:** Combined channel columns into `Total_Purchases` and household columns into `Total_Children` to keep the features easy to interpret.
3. **Scaling:** Used `StandardScaler` so high-range numbers like `Income` wouldn't overpower smaller numbers like `Total_Purchases` or `NumWebVisitsMonth`.
4. **Choosing Clusters:** Tested `k` from 2 to 8 using both the Elbow curve and Silhouette scores, then settled on 4 clusters for a balanced, actionable split.
5. **Profiling & Visuals:** Compared average income, spend, purchase frequency, and recency across clusters to understand each customer group.

## Key Takeaways (Update Cluster IDs After Running)
- **High-Value Loyalists:** Highest income and total spend, shop frequently across store and catalog, and respond best to campaigns. Worth rewarding with loyalty perks rather than heavy discounts.
- **Regular Mid-Tier Shoppers:** Steady spenders with moderate income and purchase counts. Good candidates for bundle offers and cross-selling.
- **High-Browse, Low-Spend Shoppers:** Visit the website often but spend less overall—likely price-sensitive or waiting for deals. Targeted discount codes work well here.
- **Low-Engagement / At-Risk:** Lower recent activity or infrequent purchases. A simple win-back email or reminder offer can test if they're still interested.

## Files Included
- `customer_segmentation.ipynb` — Full analysis and clustering workflow
- `optimal_k.png`, `income_vs_spend.png`, `cluster_comparison.png` — Key charts from the analysis