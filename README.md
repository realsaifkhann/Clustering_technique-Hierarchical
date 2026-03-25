# Hierarchical Clustering

An unsupervised algorithm that builds a tree of clusters. You don't need to set K in advance — you look at the tree and decide after.

---

## Types

**Agglomerative (bottom-up)** — Start with every point as its own cluster, keep merging the closest two until everything is one. Most commonly used.

**Divisive (top-down)** — Start with one cluster, keep splitting. Rarely used.

---

## How It Works (Agglomerative)

1. Every point starts as its own cluster
2. Find the two closest clusters and merge them
3. Repeat until everything is one cluster
4. Look at the dendrogram and cut to get your final K

---

## Dendrogram

A tree diagram showing every merge that happened.

- **Y-axis** = distance at which two clusters merged
- **Low merge** = clusters were close, natural grouping
- **High merge** = clusters were far apart
- **Biggest vertical gap** = most natural place to cut

**How to pick K:** Draw a horizontal line through the biggest vertical gap. Count how many vertical lines it crosses — that's your K.

---

## Linkage Methods

Decides how distance between two clusters is calculated. Euclidean distance is always applied between individual points — linkage just picks *which* points to compare.

| Linkage | Measures | Note |
|---|---|---|
| Single | Nearest points across clusters | Can form chain-like clusters |
| Complete | Farthest points across clusters | Compact clusters |
| Average | Mean of all point pairs | Balanced |
| Ward | Least increase in WCSS on merge | Best default |

---

## Distance
```
Euclidean = √[ (x₁−x₂)² + (y₁−y₂)² ]
```

Always between two individual points. Linkage decides which points to pick from each cluster before applying this.

---

## Advantages and Limitations

| Advantages | Limitations |
|---|---|
| No need to set K upfront | Slow on large data — O(n²) |
| Full picture via dendrogram | Can't undo a merge |
| Works with irregular shapes | Sensitive to outliers |
| Same result every run | Linkage choice matters a lot |

---

## Hyperparameters

| Parameter | Description | Default |
|---|---|---|
| `n_clusters` | Final number of clusters | From dendrogram |
| `linkage` | How cluster distance is measured | `'ward'` |
| `metric` | Distance metric | `'euclidean'` |

---

## When to Use Over K-Means

- Don't know K and want to explore first
- Dataset is small (under ~5000 rows)
- Clusters may not be round or equal-sized
- Need a deterministic result every run
