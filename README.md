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
| Segment | Share of Customers | Share of Revenue | Avg Spend |
| **Champions (VIP)** | 20.25% (1,185) | 73.85% | £10,646 |
| **At Risk** | 24.81% (1,452) | 16.35% | £1,924 |
| **Promising / Trend-Driven** | 21.29% (1,246) | — | £842 |
| **Hibernating / Price-Sensitive** | 33.66% (1,970) | — | £317 |

- **80/20 Rule:** *Champions* alone generate **73.85%** of total revenue; combined with top *At Risk* buyers, roughly **25% of customers drive 80% of sales**.
- **Retention Risk:** *At Risk* customers outnumber *Champions* (24.81% vs. 20.25%), putting **~£2.79M** in historical revenue at risk of churn.

## Recommended Actions
- **Champions & Trend-Driven:** Tiered VIP loyalty program, early access to new collections, and personalized cross-selling (avoid heavy discounting).
- **Price-Sensitive & Hibernating:** Volume bundles, free-shipping thresholds, and seasonal promotions.
- **At Risk:** Automated win-back email flows triggered at 90–120 days of inactivity with time-limited vouchers.

## Tools & Libraries
Python · Pandas · NumPy · Scikit-Learn · Plotly · Dash · Google Colab · PowerPoint

---
**Author:** Luca Santomassimo (Student ID: S00003624)
