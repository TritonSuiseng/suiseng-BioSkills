# Python Chart Reference — Bioinformatics Figures

Complete, copy-paste-ready code patterns for common bioinformatics chart types.
All examples follow publication standards (see SKILL.md for style rules).

---

## Table of Contents
1. [Heatmap](#heatmap)
2. [Volcano Plot](#volcano-plot)
3. [UMAP / t-SNE](#umap--tsne)
4. [Box / Violin Plot](#box--violin-plot)
5. [Bar Plot (Enrichment)](#bar-plot-enrichment)
6. [PCA Scatter](#pca-scatter)
7. [Kaplan-Meier Curve](#kaplan-meier-curve)
8. [Manhattan Plot](#manhattan-plot)

---

## Heatmap

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  = 8.0
FIGURE_HEIGHT = 7.0
FONT_SIZE     = 10
CMAP          = "RdBu_r"       # diverging for fold-change
CENTER        = 0              # center colormap at 0
OUTPUT_PREFIX = "heatmap"
# ============================================================

np.random.seed(42)
# Replace with: df = pd.read_csv("your_data.csv", index_col=0)
df = pd.DataFrame(
    np.random.randn(20, 10),
    index   = [f"Gene_{i}" for i in range(20)],
    columns = [f"Sample_{j}" for j in range(10)]
)

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
sns.heatmap(
    df,
    ax          = ax,
    cmap        = CMAP,
    center      = CENTER,
    linewidths  = 0.3,
    linecolor   = "white",
    xticklabels = True,
    yticklabels = True,
    cbar_kws    = {"shrink": 0.6, "label": "log2 Fold Change"},
)
ax.set_xlabel("Samples", fontsize=FONT_SIZE)
ax.set_ylabel("Genes",   fontsize=FONT_SIZE)
ax.tick_params(labelsize=FONT_SIZE - 2)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
fig.savefig(f"{OUTPUT_PREFIX}.svg", bbox_inches="tight")
plt.close()
```

---

## Volcano Plot

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from adjustText import adjust_text

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 5.0
FIGURE_HEIGHT  = 5.0
FC_CUTOFF      = 1.0        # log2 fold-change threshold
PVAL_CUTOFF    = 0.05       # adjusted p-value threshold
TOP_N_LABELS   = 15         # number of top genes to label
COLOR_UP       = "#D62728"  # upregulated
COLOR_DOWN     = "#1F77B4"  # downregulated
COLOR_NS       = "#AAAAAA"  # not significant
OUTPUT_PREFIX  = "volcano"
# ============================================================

np.random.seed(42)
n = 2000
# Replace with your DEG results dataframe
df = pd.DataFrame({
    "log2FC"    : np.random.normal(0, 1.5, n),
    "padj"      : np.random.uniform(0, 1, n),
    "gene"      : [f"Gene_{i}" for i in range(n)],
})
df["-log10padj"] = -np.log10(df["padj"].clip(lower=1e-300))

df["color"] = COLOR_NS
df.loc[(df["log2FC"] >  FC_CUTOFF) & (df["padj"] < PVAL_CUTOFF), "color"] = COLOR_UP
df.loc[(df["log2FC"] < -FC_CUTOFF) & (df["padj"] < PVAL_CUTOFF), "color"] = COLOR_DOWN

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
ax.scatter(df["log2FC"], df["-log10padj"],
           c=df["color"], s=8, alpha=0.6, linewidths=0)

# Threshold lines
ax.axhline(-np.log10(PVAL_CUTOFF), color="black", lw=0.8, ls="--")
ax.axvline( FC_CUTOFF,             color="black", lw=0.8, ls="--")
ax.axvline(-FC_CUTOFF,             color="black", lw=0.8, ls="--")

# Label top significant genes
top = df[df["color"] != COLOR_NS].nlargest(TOP_N_LABELS, "-log10padj")
texts = [ax.text(row.log2FC, row["-log10padj"], row.gene, fontsize=7)
         for _, row in top.iterrows()]
adjust_text(texts, ax=ax, arrowprops=dict(arrowstyle="-", color="grey", lw=0.5))

ax.set_xlabel("log₂ Fold Change", fontsize=11)
ax.set_ylabel("-log₁₀ Adjusted p-value", fontsize=11)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## UMAP / t-SNE

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 6.0
FIGURE_HEIGHT  = 5.5
POINT_SIZE     = 8
ALPHA          = 0.7
PALETTE        = "tab10"    # or "Set2", "colorblind"
OUTPUT_PREFIX  = "umap"
# ============================================================

# Replace with actual UMAP coordinates and cluster labels
# e.g. from scanpy: adata.obsm["X_umap"], adata.obs["leiden"]
np.random.seed(42)
n_clusters = 7
coords = np.random.randn(2000, 2)
labels = np.random.randint(0, n_clusters, 2000)

palette = plt.get_cmap(PALETTE)
fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))

for i in range(n_clusters):
    mask = labels == i
    ax.scatter(coords[mask, 0], coords[mask, 1],
               c=[palette(i / n_clusters)], s=POINT_SIZE,
               alpha=ALPHA, label=f"Cluster {i}", linewidths=0)

ax.set_xlabel("UMAP 1", fontsize=11)
ax.set_ylabel("UMAP 2", fontsize=11)
ax.legend(markerscale=2, frameon=False, fontsize=8,
          bbox_to_anchor=(1.01, 1), loc="upper left")
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## Box / Violin Plot

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np
from scipy import stats

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 5.0
FIGURE_HEIGHT  = 4.5
PALETTE        = "colorblind"
SHOW_POINTS    = True         # overlay individual data points
ADD_STATS      = True         # add p-value annotations
OUTPUT_PREFIX  = "boxplot"
# ============================================================

np.random.seed(42)
# Replace with your data
df = pd.DataFrame({
    "value"    : np.concatenate([
        np.random.normal(5, 1, 40),
        np.random.normal(7, 1.2, 40),
        np.random.normal(4.5, 0.9, 40),
    ]),
    "group"    : ["Control"] * 40 + ["Treatment A"] * 40 + ["Treatment B"] * 40,
})

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
sns.boxplot(data=df, x="group", y="value", palette=PALETTE,
            width=0.5, linewidth=0.8, ax=ax, fliersize=0)
if SHOW_POINTS:
    sns.stripplot(data=df, x="group", y="value",
                  color="black", size=3, alpha=0.4, jitter=True, ax=ax)

ax.set_xlabel("")
ax.set_ylabel("Expression Level (FPKM)", fontsize=11)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## Bar Plot (Enrichment / GO)

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 7.0
FIGURE_HEIGHT  = 5.0
TOP_N          = 15           # show top N terms
COLOR_POS      = "#D62728"    # upregulated / positive enrichment
COLOR_NEG      = "#1F77B4"    # downregulated / negative enrichment
OUTPUT_PREFIX  = "enrichment"
# ============================================================

np.random.seed(42)
# Replace with clusterProfiler / gseapy / enrichr output
terms = [f"GO:term_{i:04d}" for i in range(TOP_N)]
df = pd.DataFrame({
    "term"      : terms,
    "log10p"    : -np.log10(np.random.uniform(1e-20, 0.05, TOP_N)),
    "direction" : np.random.choice(["Up", "Down"], TOP_N),
}).sort_values("log10p")

colors = [COLOR_POS if d == "Up" else COLOR_NEG for d in df["direction"]]

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
bars = ax.barh(df["term"], df["log10p"], color=colors, edgecolor="none", height=0.7)
ax.axvline(-np.log10(0.05), color="grey", lw=0.8, ls="--", label="p = 0.05")
ax.set_xlabel("-log₁₀ Adjusted p-value", fontsize=11)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## PCA Scatter

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.decomposition import PCA

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 5.0
FIGURE_HEIGHT  = 5.0
PALETTE        = "colorblind"
POINT_SIZE     = 60
OUTPUT_PREFIX  = "pca"
# ============================================================

np.random.seed(42)
# Replace with your expression matrix (samples x genes)
X      = np.random.randn(30, 500)
groups = ["Control"] * 10 + ["Treatment A"] * 10 + ["Treatment B"] * 10

pca  = PCA(n_components=2)
coords = pca.fit_transform(X)
var1 = pca.explained_variance_ratio_[0] * 100
var2 = pca.explained_variance_ratio_[1] * 100

df = pd.DataFrame({"PC1": coords[:, 0], "PC2": coords[:, 1], "Group": groups})
palette = dict(zip(df["Group"].unique(), ["#E41A1C", "#377EB8", "#4DAF4A"]))

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
for grp, sub in df.groupby("Group"):
    ax.scatter(sub["PC1"], sub["PC2"],
               c=palette[grp], s=POINT_SIZE, label=grp, edgecolors="white", linewidths=0.4)

ax.set_xlabel(f"PC1 ({var1:.1f}% variance)", fontsize=11)
ax.set_ylabel(f"PC2 ({var2:.1f}% variance)", fontsize=11)
ax.legend(frameon=False, fontsize=9)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## Kaplan-Meier Curve

```python
import matplotlib.pyplot as plt
import numpy as np
from lifelines import KaplanMeierFitter
from lifelines.statistics import logrank_test

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 5.5
FIGURE_HEIGHT  = 4.5
COLOR_GROUP1   = "#D62728"
COLOR_GROUP2   = "#1F77B4"
CI_ALPHA       = 0.15        # confidence interval shading opacity
OUTPUT_PREFIX  = "km_curve"
# ============================================================

np.random.seed(42)
# Replace with your survival data
T1 = np.random.exponential(12, 50);  E1 = np.random.binomial(1, 0.7, 50)
T2 = np.random.exponential(20, 50);  E2 = np.random.binomial(1, 0.5, 50)

lr = logrank_test(T1, T2, E1, E2)
p_val = lr.p_value

kmf1 = KaplanMeierFitter(); kmf1.fit(T1, E1, label="High expression (n=50)")
kmf2 = KaplanMeierFitter(); kmf2.fit(T2, E2, label="Low expression (n=50)")

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
kmf1.plot_survival_function(ax=ax, ci_show=True, color=COLOR_GROUP1, ci_alpha=CI_ALPHA)
kmf2.plot_survival_function(ax=ax, ci_show=True, color=COLOR_GROUP2, ci_alpha=CI_ALPHA)

p_str = f"p = {p_val:.3f}" if p_val >= 0.001 else "p < 0.001"
ax.text(0.97, 0.97, p_str, transform=ax.transAxes,
        ha="right", va="top", fontsize=10,
        bbox=dict(boxstyle="round,pad=0.3", facecolor="white", edgecolor="grey", lw=0.5))

ax.set_xlabel("Time (months)", fontsize=11)
ax.set_ylabel("Survival Probability", fontsize=11)
ax.set_ylim(0, 1.05)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```

---

## Manhattan Plot

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH   = 10.0
FIGURE_HEIGHT  = 4.5
GWAS_THRESHOLD = 5e-8        # genome-wide significance
SUGGEST_LINE   = 1e-5        # suggestive threshold
COLORS         = ["#3A77B6", "#E87D2A"]   # alternating chr colors
OUTPUT_PREFIX  = "manhattan"
# ============================================================

np.random.seed(42)
# Replace with GWAS summary stats (chr, pos, p-value columns)
n_snps = 5000
df = pd.DataFrame({
    "chr": np.random.randint(1, 23, n_snps),
    "pos": np.random.randint(1, 250_000_000, n_snps),
    "p"  : np.random.uniform(0, 1, n_snps) ** 4,
})
df["-logp"] = -np.log10(df["p"].clip(lower=1e-300))
df = df.sort_values(["chr", "pos"]).reset_index(drop=True)
df["ind"] = df.index

fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT))
for i, (chrom, grp) in enumerate(df.groupby("chr")):
    ax.scatter(grp["ind"], grp["-logp"],
               c=COLORS[i % 2], s=4, alpha=0.7, linewidths=0)

ax.axhline(-np.log10(GWAS_THRESHOLD), color="red",  lw=0.8, ls="--")
ax.axhline(-np.log10(SUGGEST_LINE),   color="blue", lw=0.8, ls="--")

chrom_centers = df.groupby("chr")["ind"].mean()
ax.set_xticks(chrom_centers)
ax.set_xticklabels(chrom_centers.index, fontsize=7)
ax.set_xlabel("Chromosome", fontsize=11)
ax.set_ylabel("-log₁₀(p-value)", fontsize=11)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

plt.tight_layout()
fig.savefig(f"{OUTPUT_PREFIX}.pdf", bbox_inches="tight")
fig.savefig(f"{OUTPUT_PREFIX}.png", bbox_inches="tight", dpi=300)
plt.close()
```
