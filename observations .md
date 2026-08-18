# Observations — Customer Segmentation (KMeans, DBSCAN, PCA)

## 1. How did scaling change the clustering result?

Before scaling, `Monetary` and `TotalItems` range into the thousands (even tens of thousands for
some customers), while `Recency` and `Frequency` range from single digits to a few hundred. Since
KMeans and DBSCAN both use Euclidean distance, leaving features unscaled means the
largest-magnitude features (`Monetary`, `TotalItems`) would completely dominate the distance
calculation — clustering would essentially reduce to "group customers by spend," ignoring how
often or how recently they bought almost entirely.

Two transformations mattered here:
- **Log-transforming** the skewed count/monetary features (`Frequency`, `Monetary`,
  `AvgOrderValue`, `TotalItems`, `UniqueProducts`) compressed the influence of a handful of extreme
  wholesale-scale customers, so they don't single-handedly stretch the distance scale.
- **StandardScaler** then puts every feature on a mean-0, std-1 footing, so `Recency`,
  `Frequency`, `Monetary`, `AvgOrderValue`, `TotalItems`, and `UniqueProducts` all contribute
  comparably to distance. The resulting clusters reflect a genuine combination of behaviors, not
  just "who spent the most."

## 2. How was the final K selected?

By combining three signals:
- **Elbow method:** inertia drops steeply through K=2–4, then the rate of decrease flattens
  noticeably from K≈4–5 onward — the classic "elbow."
- **Silhouette score:** highest at K=2 (~0.36), but a 2-cluster split is too coarse to be
  practically useful (it mostly separates "high spenders" from "everyone else").
- **Business interpretability:** K=4 keeps the segmentation small enough to name, describe, and
  target with distinct strategies, while still sitting past the steepest part of the elbow curve.

Final choice: **K = 4**, silhouette ≈ 0.26 — a modest but reasonable score for real-world
behavioral data, where clusters are rarely as cleanly separated as synthetic benchmarks.

## 3. What characteristics distinguish each KMeans cluster?

(Exact numbers are in the notebook's Section 10 cluster profile table and
`kmeans_cluster_profile.csv` — they'll shift slightly if features/parameters are adjusted, but the
general pattern is stable.)

The four clusters separate primarily along a **spend/frequency/variety axis**, combined with a
secondary **recency axis**:
- One cluster of **low-value, infrequent, often lapsed customers** — small `Monetary`, low
  `Frequency`, and high `Recency` (haven't purchased in a long time).
- One or two **mid-tier, moderately active customers** — average spend and order frequency,
  more recent activity.
- One cluster of **high-value, high-frequency, high-variety repeat buyers** — large `Monetary`,
  high `Frequency`, high `UniqueProducts`, and low `Recency` (recently active) — the closest thing
  to a "best customers" segment.

## 4. How sensitive was DBSCAN to eps and min_samples?

Very sensitive. The grid search (Section 8) shows a clear pattern:
- Small `eps` (0.5) fragments customers into several small clusters plus a large noise fraction
  (15–27%, depending on `min_samples`).
- Large `eps` (≥1.2) merges almost everyone into a single giant cluster with very little noise —
  which defeats the purpose of segmentation.
- `min_samples` has a compounding effect: larger values require denser neighborhoods to count as a
  cluster core, which increases noise and can collapse distinct clusters into one.

Only a narrow band (roughly `eps` 0.6–0.8) produces a small number of genuinely separated,
non-trivial clusters alongside a reasonable (not overwhelming) noise fraction — in the final run,
`eps=0.6, min_samples=8` gave 3 clusters with about 15% of customers marked as noise. This
sensitivity is a well-known trade-off of density-based clustering — it rewards careful parameter
tuning (e.g. via a k-distance plot) rather than an arbitrary guess.

## 5. Which points were considered noise, and why might that be useful?

Noise points are customers who don't sit in any sufficiently dense region of the scaled feature
space — in practice, these tend to be extreme outliers: very high-volume wholesale-style buyers,
customers with one unusually large single order, or customers whose feature combination doesn't
resemble any common pattern (e.g., very high `UniqueProducts` but low `Monetary`).

This is useful in ways KMeans cannot provide, since KMeans forces every point into one of the K
clusters no matter how atypical it is:
- **Anomaly/fraud review:** noise points are natural candidates for manual inspection.
- **VIP identification:** some noise points are actually the retailer's best customers (extreme
  wholesale buyers) who deserve individualized account management rather than being folded into an
  "average" cluster.
- **Cleaner cluster profiles:** excluding outliers keeps the main clusters' descriptive statistics
  more representative of "typical" customers in that group, rather than skewed by a few extreme
  values.

## 6. How much variance did the first two PCA components explain?

In this run, **PC1 explains ~65%** and **PC2 explains ~17%** of total variance, for a combined
**~82%**. That's a strong majority of the variance captured in just 2 of the original 6 dimensions,
which is why the 2D scatter plots are a reasonably faithful (though not perfect) visual summary of
the clustering structure.

## 7. Which clustering algorithm was more useful for this dataset, and why?

They're useful for different questions, not directly interchangeable:

- **KMeans** was more useful for producing a small number of comparably-sized, easily-describable
  customer segments — the kind of output a marketing team could act on directly (e.g., "target
  cluster 3 with a loyalty offer, cluster 0 with a win-back campaign").
- **DBSCAN** was more useful for flagging atypical customers that don't fit neatly into any
  segment — information KMeans cannot surface, since it never labels anything as "doesn't belong
  anywhere."

For a straightforward customer-segmentation deliverable, **KMeans is the more directly useful
output**. DBSCAN adds real value as a complementary outlier-detection step, best used alongside
KMeans rather than as a replacement for it.

## A note on interpretation

Every cluster/segment discovered here describes a **statistical pattern in this transaction
dataset** — it is not automatically a validated, actionable "business segment." Confirming that
would require checking these groups against real business criteria (e.g., do marketing or sales
teams find the groupings useful, do they predict future behavior, are the boundaries stable across
time periods) — steps outside the scope of this clustering exercise.
