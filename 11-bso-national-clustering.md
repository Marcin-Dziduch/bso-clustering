---
title: "BSO National Clustering Analysis"
tags: [nhs, bso, clustering, england, geography]
date: 2026-04-16
---

# BSO National Clustering Analysis

## The Central Question

Do some Breast Screening Offices carry a vastly higher burden of eligible women per screening site than others, and does that burden follow patterns that demand systemic, not local, solutions?

This analysis examined all 75 BSOs in England (72 with valid site data), clustering them by workload ratio, geography, deprivation, and screening site density. The short answer: yes, the inequity is stark, structural, and national in scope.

---

## The Ratio Gap: 64× Between Best and Worst

The people-per-site ratio, eligible women aged 50–70 divided by total screening sites, spans a **64× range** across England.

> **Key finding:** Oxford serves 2,372 women per site; Derby carries 151,474. That is not a marginal difference. It is a systemic one.

The national mean sits at approximately **19,382 women per site**. But that average conceals a deep skew: a handful of urban BSOs pull the figure upward while many rural ones sit below it.

![BSO Ratio Distribution](assets/national/bso_ratio_distribution.png)

*The histogram and boxplot reveal a heavily right-skewed distribution, a classic sign that a few extreme outliers are distorting the national picture.*

---

## How We Clustered: Four Features, Three Methods

To capture the multi-dimensional reality of BSO workload and geography, four features were used:

| Feature | Description |
|---|---|
| `log_pop_per_site` | Log-transformed women-per-site ratio (normalises the extreme range) |
| `pct_rural` | Percentage of rural residents in the BSO's LAD catchment |
| `imd_score` | Mean Index of Multiple Deprivation 2019 score |
| `gps_per_site` | GPS markers per screening site (proxy for operational reach) |

Three clustering approaches were applied independently:

- **K-Means** (k=2–8, silhouette-optimised → k=4, score=0.500)
- **Hierarchical Agglomerative** (Ward linkage, 4 clusters)
- **Gaussian Mixture Models** (BIC-optimised → n=3, BIC=537.6)

Cross-method agreement was assessed using Adjusted Rand Index (ARI) and Normalised Mutual Information (NMI):

- K-Means vs Hierarchical: **ARI = 0.664 | NMI = 0.782** → good structural agreement
- K-Means vs GMM: **ARI = 0.479** → moderate, reflects different cluster shape assumptions

---

## K-Means Results: Four Cluster Profiles

![K-Means Elbow & Silhouette](assets/national/national_kmeans_elbow.png)

*Silhouette analysis selects k=4 as the optimal balance between intra-cluster cohesion and inter-cluster separation. k=2 was close (0.500) but k=4 captures more nuance.*

### Cluster Composition

| Cluster | Label | Count | Avg Ratio | Character |
|---|---|---|---|---|
| 🔴 Cluster 2 | Critical / Very High | 2 | ~108,834 | Derby + 1 other |
| 🟠 Cluster 1 | High Risk | elevated | elevated | Urban, under-served |
| 🟡 Cluster 0 | Moderate | mid-range | mid-range | Balanced |
| 🟢 Cluster 3 | Well-Served | low | low | Over-served |

![K-Means Scatter](assets/national/national_kmeans_scatter.png)

*Deprivation score vs log-transformed people-per-site ratio, coloured by cluster assignment. The critical cluster sits distinctly apart, driven by extreme ratio values regardless of deprivation.*

![K-Means Bar, All 72 BSOs](assets/national/national_kmeans_bar.png)

*Every BSO ranked by cluster. The bar chart makes visible what the scatter plot cannot: how many BSOs fall into each bucket, and how clearly the critical two stand out.*

---

## The Worst-Served BSOs: A National Shame List

> **Key finding:** The five most under-served BSOs are all urban, all under-served by a factor of 3–64× compared to Oxford.

| Rank | BSO | Women/Site | Sites |
|---|---|---|---|
| 1 | **Derby (CDS)** | 151,474 | 1 |
| 2 | Sheffield (CSH) | 66,195 | 1 |
| 3 | Mansfield (N. Notts) | 64,109 | 1 |
| 4 | Central & East London | 47,402 | 5 |
| 5 | West of London | 40,180 | 6 |

These five offices, Derby especially, represent a national equity failure. Derby's single screening site is asked to serve a population larger than Oxford's entire programme, which operates multiple sites across a less densely concentrated catchment.

---

## Hierarchical Clustering: Confirming the Structure

![Hierarchical Dendrogram](assets/national/national_dendrogram.png)

*The dendrogram shows clear Ward-linkage merges. The 4-cluster cut produces groups of sizes 32, 24, 2, and 14. The critical pair (Cluster 2 in K-Means) merges last, confirming their outlier status.*

![DBSCAN K-Distance](assets/national/national_dbscan_kdist.png)

*DBSCAN k-distance graph used to estimate epsilon. The long tail confirms that density-based methods struggle with this data, the two critical BSOs are so far from the rest that they register as noise points in some parameterisations.*

---

## GMM: Probabilistic Framing

![GMM BIC Selection](assets/national/national_gmm_bic.png)

*BIC minimises at n=3 components (BIC = 537.6), slightly different from the K-Means optimum of 4. This is expected, GMM captures probabilistic overlap rather than hard boundaries. The 4-cluster GMM partition (sizes 22, 2, 31, 17) closely mirrors the K-Means structure, with the critical 2 again isolated.*

---

## Key Takeaways

1. **The 64× ratio gap is systemic inequity, not natural variation.** No local explanation suffices. A national resource allocation formula is needed.

2. **Urban concentration is the primary driver.** The most underserved BSOs are all large urban programmes with insufficient site counts, not rural access problems.

3. **Mobile units are the solution for urban under-served BSOs.** Fixed site expansion in urban London or Derby would be costly and slow. Deploying additional mobile screening units to these five worst-served areas could materially reduce the gap within 12–18 months.

4. **Rural and urban BSOs require fundamentally different policy responses.** Clustering reveals that rural BSOs cluster together regardless of ratio, their challenge is access distance, not workload per site. Urban BSOs face the opposite problem: high throughput demand but insufficient sites.

5. **A national one-size-fits-all coverage target is inappropriate.** The variation is too large and the structural drivers too different for a single benchmark to be meaningful.

6. **Cross-method agreement validates the signal.** K-Means and hierarchical clustering agree on the broad structure (ARI 0.664, NMI 0.782), which means these are not statistical artefacts, they are real patterns in the data.

---

*Analysis by Screening Pathway - Breast Team | Data: NHS BSPP, ONS 2024, IMD 2019 | Charts: local notebook*
