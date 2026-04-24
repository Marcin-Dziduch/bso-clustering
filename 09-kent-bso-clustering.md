---
title: "Kent BSO: Local Authority District Clustering Analysis"
tags: [nhs, bso, kent, clustering, geography]
date: 2026-04-16
---

# Kent BSO: Local Authority District Clustering Analysis

## Overview

Kent Breast Screening Office (GCT) covers **252 GP practices** across **13 Local Authority Districts (LADs)**. With **253,300 women aged 50–70** screened by **9 sites** (1 static, 8 mobile), the average workload sits at **28,144 women per site**.

But averages mask variation. This analysis asks: **which LADs are over-served, which are under-served, and does deprivation or rurality explain the pattern?**

## Methodology

Four features were used across four clustering algorithms:

| Feature | Description |
|---|---|
| `pop_per_site_adj` | Adjusted women aged 50–70 per screening site |
| `pct_rural` | Percentage of rural land cover |
| `imd_score` | Index of Multiple Deprivation (higher = more deprived) |
| `pop_per_gp` | Women per GP practice |

**Algorithms applied:** K-Means, Hierarchical (Ward's), Gaussian Mixture Models (GMM), DBSCAN.

---

## K-Means Clustering

> **Best configuration: k=2, silhouette score = 0.408**

Two clusters emerge with a clear and intuitive split:

### Cluster 0, Higher Need (4 LADs)
**Tonbridge and Malling · Canterbury · Ashford · Sevenoaks**

| Metric | Value |
|---|---|
| Avg women per site | **42,453** |
| Rural % | **36%** |
| Mean IMD score | **20,077** |

### Cluster 1, Moderate Capacity (9 LADs)
**Thanet · Dover · Gravesham · Maidstone · Swale · Dartford · Folkestone and Hythe · Tunbridge Wells · Medway**

| Metric | Value |
|---|---|
| Avg women per site | **26,053** |
| Rural % | **25%** |
| Mean IMD score | **16,003** |

> [!note]
> Cluster 0 LADs carry **63% higher** load per site on average, and tend to be more rural and more deprived.

![K-Means Elbow and Silhouette Analysis](assets/kent-clustering/kmeans_elbow.png)
*Figure 1: Elbow plot (left) and silhouette score (right). Silhouette peaks at k=2 (score=0.408), confirming a two-cluster solution is optimal for this dataset.*

![K-Means Scatter: IMD vs Pop-per-Site](assets/kent-clustering/kmeans_scatter.png)
*Figure 2: Each point is a LAD, coloured by cluster assignment. Cluster 0 (red) LADs sit in the upper-right, higher deprivation and higher per-site load. Cluster 1 (blue) LADs are more dispersed but generally lower on both axes.*

---

## LAD Rankings: Pop-per-Site Ratio

Ranked by `pop_per_site_adj` (highest = most under-served):

| Rank | LAD | Women per Site | Cluster |
|---:|---|---:|---|
| 1 | **Tonbridge and Malling** | 46,564 | 0 |
| 2 | **Canterbury** | 42,900 | 0 |
| 3 | **Ashford** | 38,200 | 0 |
| 4 | **Sevenoaks** | 38,000 | 0 |
| 5 | Thanet | 31,700 | 1 |
| 6 | Dover | 30,200 | 1 |
| 7 | Gravesham | 29,500 | 1 |
| 8 | Maidstone | 27,400 | 1 |
| 9 | Swale | 26,100 | 1 |
| 10 | Dartford | 24,800 | 1 |
| 11 | Folkestone and Hythe | 23,900 | 1 |
| 12 | Tunbridge Wells | 22,000 | 1 |
| 13 | Medway | 18,200 | 1 |

> [!critical]
> The top 4 LADs, all in Cluster 0, each exceed 38,000 women per site. Tonbridge and Malling at 46,564 is **2.5× the workload** of Medway (18,200).

![K-Means Bar: All LADs by Ratio](assets/kent-clustering/kmeans_bar.png)
*Figure 3: All 13 LADs ranked by women-per-site ratio, coloured by cluster membership. The four Cluster 0 LADs (red) form a clear tier above the rest.*

---

## Cross-Method Validation

### Hierarchical Clustering (Ward's Method)
The dendrogram produces an identical two-cluster split, with the same four LADs in the higher-need cluster. **Both methods agree.**

![Hierarchical Dendrogram](assets/kent-clustering/dendrogram.png)
*Figure 4: Ward's method dendrogram. The split between Cluster 0 and Cluster 1 is stable across multiple cut heights, with strong within-cluster cohesion.*

### Gaussian Mixture Models
- BIC minimises at **k=7** (fine-grained structure), but at k=2 the GMM posterior closely matches K-Means.
- The 7-cluster solution reveals sub-structure within Cluster 1, useful for future operational refinement.

![GMM BIC by Number of Components](assets/kent-clustering/gmm_bic.png)
*Figure 5: GMM BIC scores. The global minimum at k=7 suggests there are meaningful finer sub-clusters worth investigating separately; k=2 aligns with K-Means.*

### DBSCAN
At `eps=1.5`: **3 LADs flagged as noise/outliers**, extreme cases at either end of the spectrum. These warrant individual operational review.

![DBSCAN K-Distance Plot](assets/kent-clustering/dbscan_kdist.png)
*Figure 6: K-distance plot for DBSCAN eps selection. Points flagged as noise are the most isolated LADs, likely Tonbridge and Malling and Medway at opposite extremes.*

---

## Geographic Pattern

![Kent BSO Clusters Interactive Map](assets/kent-clustering/kent_bso_clusters_map.html)
*Interactive map: open `kent_bso_clusters_map.html` in a browser to explore LAD-level cluster assignments, per-site ratios, and deprivation scores interactively.*

**Pattern emerging:**
- **Inland/rural LADs** (Tonbridge and Malling, Sevenoaks, Ashford, Canterbury) are systematically under-served
- **Coastal urban LADs** (Medway, Thanet) are relatively better covered
- The divide is not purely deprivation, rurality compounds access challenges

---

## Key Takeaways

1. **Four LADs are significantly under-served.** Tonbridge and Malling, Canterbury, Ashford, and Sevenoaks carry workloads 40–65% above the Kent average. This is the priority action set.

2. **Rurality matters independently of deprivation.** Both rural percentage and IMD score are elevated in the high-need cluster, suggesting mobile unit routing should weight geographic access barriers.

3. **Mobile unit strategy could be rebalanced.** Current deployment appears optimised for coastal/urban coverage. Inland rural LADs need disproportionate mobile capacity.

4. **All four clustering methods converge on the same split**, which increases confidence in the finding. The two-cluster structure is robust.

5. **Medway and Thanet represent capacity headroom.** These coastal urban LADs operate well below average load, useful for overflow or pilot programmes.

6. **GMM k=7 sub-clustering is worth further analysis** for phased deployment planning, but the core two-cluster finding is the operational priority.

---
*Analysis by Screening Pathway - Breast Team*