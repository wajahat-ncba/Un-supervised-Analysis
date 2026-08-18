# Assignment 2 — Customer Segmentation with KMeans, DBSCAN, and PCA

## Overview

This project segments customers from the **UCI Online Retail II** dataset using unsupervised
learning. It builds behavioral (RFM-style) features per customer from raw transaction data, then
applies KMeans and DBSCAN clustering, and uses PCA for dimensionality reduction and visualization.

## Files

| File | Description |
|---|---|
| `Customer_Segmentation_Assignment2.ipynb` | Main notebook (built for **Google Colab**): upload dataset → data prep → feature engineering → KMeans → DBSCAN → PCA → observations |
| `online_retail_II.xlsx` | Source dataset (upload this when the notebook prompts you) |
| `kmeans_cluster_profile.csv` | Output: mean feature values per KMeans cluster |
| `customer_segments_output.csv` | Output: per-customer features + assigned KMeans/DBSCAN labels + PCA coordinates |
| `observations.md` | Written answers to the assignment's required observation questions |

## How to run (Google Colab)

1. Open `Customer_Segmentation_Assignment2.ipynb` in Google Colab.
2. Run the cells top to bottom (`Runtime → Run all`).
3. When you reach the **"Upload the dataset"** cell, a "Choose Files" button will appear —
   select `online_retail_II.xlsx` from your computer. It uploads directly to the Colab server's
   local storage for that session (no Drive mounting or hardcoded paths needed).
4. The loading cell automatically detects and combines however many sheets the file contains, so
   it works whether your file has one year of data or several.

No extra installs are needed — Colab ships with `pandas`, `numpy`, `matplotlib`, `seaborn`,
`scikit-learn`, and `openpyxl` pre-installed.

## Dataset

- **Source:** UCI Online Retail II — real transaction-level data from a UK-based online retailer.
- **Raw columns:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`,
  `Customer ID`, `Country`.
- **Cleaning applied:** dropped rows with missing `Customer ID`, removed cancelled invoices
  (`Invoice` starting with `"C"`), removed rows with non-positive `Quantity`/`Price`.
- After cleaning: ~460K valid transaction lines across **4,338 unique customers**.

## Engineered features (per customer)

| Feature | Description |
|---|---|
| `Recency` | Days since last purchase |
| `Frequency` | Number of distinct orders (invoices) |
| `Monetary` | Total amount spent |
| `AvgOrderValue` | Average spend per order |
| `TotalItems` | Total units purchased |
| `UniqueProducts` | Number of distinct products purchased |

Skewed features (`Frequency`, `Monetary`, `AvgOrderValue`, `TotalItems`, `UniqueProducts`) are
log-transformed (`log1p`) before scaling, since retail behavioral data is typically dominated by a
small number of high-volume customers. All features are standardized (`StandardScaler`) before
clustering, since KMeans/DBSCAN rely on Euclidean distance and unscaled features with larger raw
ranges would dominate the distance calculation.

## Models

- **KMeans:** tested K = 2–10 using inertia (elbow method) and silhouette score. Final choice:
  **K = 4** (silhouette ≈ 0.26), balancing the elbow point, a reasonable silhouette score, and
  business interpretability.
- **DBSCAN:** grid-searched over `eps ∈ {0.5, 0.6, 0.8, 1.0, 1.2, 1.5}` and
  `min_samples ∈ {5, 8, 10, 15}`. Final choice: **eps = 0.6, min_samples = 8**, which produces a
  small number of meaningful clusters with a manageable noise fraction (~15%).
- **PCA:** fit on the same scaled feature matrix; the first 2 components explain roughly 82% of
  total variance and are used purely for 2D visualization of both clustering results.

## Key caveat

Discovered clusters describe **behavioral patterns in this dataset**, not confirmed real-world
business segments — that distinction requires domain validation (e.g. checking whether marketing
or ops teams find the segments actionable) beyond what clustering alone can establish. See
`observations.md` for the full write-up.
