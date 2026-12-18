# E-Commerce Customer Segmentation Study (RFM & K-Means)

An end-to-end customer segmentation project analyzing ~1 million UK retail transactions from the [UCI Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii). The goal is to group customers by purchasing behavior and translate those clusters into actionable marketing and retention strategies.

## Project Files
- **`DA Project.ipynb`** — Complete Python pipeline in Google Colab (ETL cleaning, RFM feature engineering, K-Means clustering, and inline Plotly/Dash dashboard).
- **`E-Commerce Customer Segmentation - Data Analyst.pptx`** — Executive presentation summarizing customer segments, Pareto revenue analysis, and marketing recommendations.
- **Live Notebook:** [Open in Google Colab](https://colab.research.google.com/drive/1ru_szuSpase6zHNltfeg0mG5X30KhOX_?usp=sharing) *(recommended for viewing the interactive 3D plot and Dash dashboard, as GitHub's static viewer does not execute Dash apps)*.

## Methodology
1. **Data Cleaning (ETL):** Removed missing Customer IDs, cancelled invoices (`'C'` prefix), zero/negative quantities and prices, non-product administrative stock codes (e.g., `POST`), and duplicates. Retained **5,853 valid customers** representing **£17,082,536** in total revenue.
2. **RFM Engineering:** Aggregated transactions per customer into **Recency** (days since last purchase), **Frequency** (unique orders), and **Monetary** (total spend).
3. **Preprocessing & Clustering:** Applied `np.log1p` transformation and `StandardScaler` normalization before running **K-Means**. Optimal cluster count **$K=4$** was validated via the Elbow Method and Silhouette Score (**0.365**).

## Key Segments & Insights
- **Champions (VIP):** 20.25% of customers (1,185), averaging £10,646 each. They alone generate **73.85%** of total revenue.
- **At Risk:** 24.81% of customers (1,452), averaging £1,924 each. They account for **16.35%** of revenue (~£2.79M) and have not purchased recently.
- **Promising / Trend-Driven:** 21.29% of customers (1,246), averaging £842 each.
- **Hibernating / Price-Sensitive:** 33.66% of customers (1,970), averaging £317 each.

**Main takeaways:**
- The business closely follows the 80/20 rule: roughly a quarter of the customer base (*Champions* plus the top *At Risk* buyers) brings in 80% of sales.
- There are more *At Risk* customers than *Champions* (24.81% vs. 20.25%), which puts a big chunk of past revenue in danger of churning.

## Recommended Actions
- **Champions & Trend-Driven:** Tiered VIP loyalty program, early access to new collections, and personalized cross-selling (avoid heavy discounting).
- **Price-Sensitive & Hibernating:** Volume bundles, free-shipping thresholds, and seasonal promotions.
- **At Risk:** Automated win-back email flows triggered at 90–120 days of inactivity with time-limited vouchers.

## Tools & Libraries
Python · Pandas · NumPy · Scikit-Learn · Plotly · Dash · Google Colab · PowerPoint

---
**Author:** Luca Santomassimo (Student ID: S00003624)
