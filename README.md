# Wine Clustering Lab

## Purpose of this Lab

This lab applies two unsupervised clustering techniques, Agglomerative Hierarchical Clustering and DBSCAN, to the sklearn Wine dataset. The goal is to understand how each algorithm groups data, how parameters affect cluster formation, and how to interpret clustering quality with quantitative metrics and visualizations.

Beyond implementing the algorithms, this lab focuses on practical clustering analysis decisions: preprocessing features correctly, choosing reasonable parameter ranges, validating results with multiple metrics, and using plots to explain model behavior.

## Dataset and Preparation

- Dataset used: Wine dataset from sklearn (`load_wine`) with 178 samples and 13 numerical features.
- Preprocessing step: all features were standardized with `StandardScaler` so each feature contributes on a comparable scale.
- Why standardization matters: both Hierarchical clustering (Ward linkage) and DBSCAN rely on distance calculations; unscaled features can dominate distance and distort cluster assignments.
- For visualization: PCA was used to project the standardized data into 2 dimensions for readable scatter plots while clustering was still done on the full standardized feature set.

## Workflow Summary

1. Load and explore the dataset using `head()`, `info()`, and `describe()`.
2. Standardize the feature matrix.
3. Apply Agglomerative Hierarchical Clustering with multiple values of `n_clusters`.
4. Plot hierarchical clustering assignments and inspect a dendrogram.
5. Apply DBSCAN with multiple (`eps`, `min_samples`) combinations.
6. Visualize DBSCAN clusters and explicitly mark noise points (`-1`).
7. Compare algorithms using Silhouette, Homogeneity, and Completeness scores.
8. Summarize insights, parameter effects, and algorithm trade-offs.

## Key Insights from Results and Visualizations

- Hierarchical clustering gave stable and interpretable groupings across tested values of n_clusters (2 to 5).
- The dendrogram made it easier to see major merge distances and supported selecting meaningful cluster cuts.
- In this notebook, Hierarchical with n_clusters=3 produced strong label alignment metrics (homogeneity around 0.790 and completeness around 0.783).
- DBSCAN behavior changed significantly with parameter selection:
  - Moderate values (for example eps=2.2 and min_samples=4) produced multiple clusters and meaningful silhouette scores.
  - Larger eps values tended to merge points into one dominant cluster and reduced clustering usefulness.
- DBSCAN visualizations were helpful for explicitly identifying noise/outlier points (label -1), which Hierarchical does not do directly.

Additional interpretation from the comparison table:

- Hierarchical clustering showed stronger class-alignment metrics overall in this dataset when using a reasonable number of clusters.
- DBSCAN reached the top silhouette score in one tuned configuration, but that came with a notable number of noise points.
- This indicates DBSCAN can produce compact groups for dense regions, while potentially excluding ambiguous points as outliers.

## Metric Interpretation

- Silhouette Score: measures how well-separated clusters are based on distance. Higher is better. It is only valid when at least two clusters exist.
- Homogeneity Score: measures whether each predicted cluster mostly contains members of a single true class. Higher is better.
- Completeness Score: measures whether all members of a true class are assigned to the same predicted cluster. Higher is better.

Using all three metrics together provides a more balanced view than relying on one score alone.

## Hierarchical vs DBSCAN: Strengths and Weaknesses

Hierarchical Clustering:

- Strengths: deterministic behavior, stable partitions, and strong interpretability via dendrogram structure.
- Weaknesses: requires selecting `n_clusters` in advance and does not explicitly identify noise/outliers.

DBSCAN:

- Strengths: can detect noise points directly and does not require predefining the number of clusters.
- Weaknesses: highly sensitive to `eps` and `min_samples`; performance can degrade when point density varies across the dataset.

In this lab, Hierarchical clustering was the more stable baseline, while DBSCAN was useful for outlier-aware clustering after careful parameter tuning.

## Challenges and Decisions Made

- Initial DBSCAN parameter choices were too strict and labeled most points as noise.
- To address this, eps and min_samples were tuned iteratively to produce more informative cluster structures.
- Silhouette score is not meaningful when DBSCAN returns fewer than 2 clusters, so those cases were reported as NaN.
- A PCA 2D projection was used for visual interpretation, while clustering itself was performed on standardized full-dimensional features.

Practical decision notes:

- Parameter grids were intentionally adjusted from strict to more permissive values to observe how clusters transition from fragmented/noisy to merged.
- Cluster visualizations were reviewed alongside metrics to avoid over-trusting a single numeric result.
- Dendrogram inspection guided interpretation of plausible hierarchical cluster counts.

## Conclusion

This lab demonstrates that clustering quality depends not only on the algorithm choice but also on preprocessing and parameter selection. On the Wine dataset, Agglomerative Hierarchical Clustering provided robust and interpretable grouping behavior, while DBSCAN offered additional value for identifying noise and dense regions when parameters were tuned appropriately.

## Files in this Repository

- wine_clustering_lab.ipynb: Full lab workflow for data preparation, Hierarchical clustering, DBSCAN clustering, evaluation, and analysis.
- README.md: Summary of purpose, insights, and implementation decisions.
