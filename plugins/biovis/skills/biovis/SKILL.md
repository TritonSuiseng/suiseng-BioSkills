---
name: biovis
description: >
  Publication-quality bioinformatics and scientific data visualization skill. Use this skill
  whenever the user needs to create charts, figures, or plots for academic papers, scientific
  publications, or research reports — especially in bioinformatics, genomics, transcriptomics,
  proteomics, or related life sciences. Trigger this skill for requests like: "make a heatmap
  of gene expression", "plot a volcano plot", "create a UMAP", "visualize my sequencing data",
  "make publication-ready figures", "generate a survival curve", "plot DEG results", "create
  figures for my paper", "draw a phylogenetic tree", or any scientific visualization task. Also
  trigger for general academic/scientific chart requests where aesthetic quality and editability
  matter. This skill ensures figures meet journal submission standards (vector output, correct
  DPI, clean typography, editable SVG/PDF).
---

# Bioinformatics & Scientific Visualization Skill

This skill produces **publication-quality** figures for academic papers and scientific reports.
Outputs are always editable (SVG/PDF), journal-ready (300+ DPI), and follow best practices for
scientific figure design.

---

## Workflow

### Step 1: Understand the Request

Before writing any code, clarify:
- **Chart type** (see catalog below)
- **Input data format** — CSV, TSV, Excel, inline values, or example/simulated data
- **Language preference** — Python (default) or R
- **Target journal / style guide** (if any — Nature, Cell, PLOS, etc.)
- **Figure dimensions** — single column (~3.5 in), double column (~7 in), or full page
- **Color palette** — colorblind-safe by default; ask if specific palette needed

If data is provided, inspect it first. If no data is provided, generate realistic synthetic data
for demonstration and clearly label it as simulated.

---

### Step 2: Choose the Right Tool

**Default: Python (matplotlib + seaborn)**

```
matplotlib   → precise control, vector PDF/SVG output
seaborn      → statistical plots with cleaner defaults
plotly       → interactive HTML (for exploration only, not final submission)
scipy/numpy  → statistics and data transforms
pandas       → data wrangling
```

**R if requested or for specific chart types:**
```
ggplot2          → general plotting
ComplexHeatmap   → gene expression heatmaps
EnhancedVolcano  → volcano plots
ggsurvfit/survminer → Kaplan-Meier curves
clusterProfiler  → enrichment/GO bar/dot plots
Gviz / ggbio     → genome tracks
phytools / ggtree → phylogenetic trees
```

Read the detailed reference guides before writing code:
- Python charts → `references/python-charts.md`
- R charts → `references/r-charts.md`

---

### Step 3: Apply Publication Standards

Always follow these rules regardless of chart type:

#### Typography
- Font: **Arial** or **Helvetica** (sans-serif, journal standard)
- Axis labels: **10–12 pt**
- Tick labels: **8–10 pt**
- Title (if any): **12 pt bold** (many journals want no title in figure, just caption)
- Legend: **8–10 pt**

#### Color
- Default palette: **colorblind-safe** (use `seaborn.color_palette("colorblind")` or
  `RColorBrewer "Set2"/"Dark2"`)
- Heatmaps: use **diverging** (RdBu_r, coolwarm) for fold-change; **sequential** (Blues, Reds)
  for expression
- Never use default matplotlib blue/orange for primary figures
- Max 6–8 distinct colors per figure

#### Layout & Sizing
- Single-column figure: **width = 3.5 inches**
- Double-column figure: **width = 7.0 inches**
- Height: derive from data; avoid excessive whitespace
- DPI for raster: **300 minimum**, **600** for submission
- Always include `tight_layout()` or `bbox_inches='tight'`

#### Output Formats
Always produce **at least two formats**:
1. **PDF or SVG** — vector, editable in Illustrator / Inkscape
2. **PNG at 300 DPI** — for quick preview

```python
# Python standard output block
fig.savefig("figure1.pdf", bbox_inches="tight", dpi=300)
fig.savefig("figure1.png", bbox_inches="tight", dpi=300)
fig.savefig("figure1.svg", bbox_inches="tight")
```

```r
# R standard output block
ggsave("figure1.pdf", plot = p, width = 7, height = 5, units = "in", dpi = 300)
ggsave("figure1.png", plot = p, width = 7, height = 5, units = "in", dpi = 300)
```

---

### Step 4: Write Clean, Editable Code

Code must be:
- **Self-contained** — all imports at top, no hidden dependencies
- **Commented** — every major section explained
- **Parameterized** — colors, sizes, labels as named variables at the top for easy editing
- **Reproducible** — set random seeds where applicable (`np.random.seed(42)`)

Structure every script with an editable parameters block:

```python
# ============================================================
# EDITABLE PARAMETERS — adjust these to customize your figure
# ============================================================
FIGURE_WIDTH   = 7.0    # inches (3.5 = single col, 7.0 = double col)
FIGURE_HEIGHT  = 5.0    # inches
FONT_SIZE      = 11     # base font size
COLOR_PALETTE  = "colorblind"  # seaborn palette name
OUTPUT_PREFIX  = "figure1"     # output filename prefix
DPI            = 300           # resolution for PNG/TIFF output
# ============================================================
```

---

### Step 5: Deliver

Provide:
1. **The complete script** (Python `.py` or R `.R`) as a downloadable file
2. **The rendered figure** (PNG preview + PDF/SVG)
3. **A brief caption draft** the researcher can adapt
4. **Edit guide** — short bullet list of which parameter to change for common adjustments

---

## Chart Type Catalog

Consult `references/python-charts.md` or `references/r-charts.md` for detailed code patterns.

| Chart Type | Common Use | Preferred Library |
|---|---|---|
| Heatmap | Gene expression matrix | seaborn / ComplexHeatmap |
| Volcano plot | DEG analysis | matplotlib / EnhancedVolcano |
| UMAP / t-SNE | Single-cell clustering | scanpy / ggplot2 |
| Box / Violin plot | Group comparisons | seaborn / ggplot2 |
| Bar plot | GO/KEGG enrichment | matplotlib / ggplot2 |
| Scatter plot | Correlation, PCA | matplotlib / ggplot2 |
| Kaplan-Meier | Survival analysis | lifelines / survminer |
| Manhattan plot | GWAS results | matplotlib / qqman |
| Lollipop plot | Mutation landscape | matplotlib / ggplot2 |
| Dot plot | scRNA marker genes | scanpy / ggplot2 |
| Forest plot | Meta-analysis | matplotlib / forestplot |
| Circos/Chord | Genomic rearrangements | pycirclize / circlize |
| Phylogenetic tree | Evolutionary analysis | ete3 / ggtree |
| Genome browser track | ChIP-seq, ATAC-seq | pyGenomeTracks / Gviz |

---

## Quality Checklist

Before delivering any figure, mentally verify:

- [ ] Axes labeled with units
- [ ] Font size ≥ 8pt everywhere (nothing smaller)
- [ ] Colorblind-safe palette (or user-approved alternative)
- [ ] Statistical annotations included if relevant (p-values, n=, effect size)
- [ ] Legend is clear and not overlapping data
- [ ] PDF/SVG vector output included
- [ ] PNG at ≥ 300 DPI included
- [ ] No default matplotlib style (apply clean style sheet)
- [ ] Random seed set for reproducibility
- [ ] Script is self-contained and runnable fresh

---

## Style Sheet

Apply this matplotlib style at the top of every Python script:

```python
import matplotlib.pyplot as plt
import matplotlib as mpl

# Publication style
mpl.rcParams.update({
    "font.family":        "Arial",
    "font.size":          11,
    "axes.titlesize":     12,
    "axes.labelsize":     11,
    "xtick.labelsize":    9,
    "ytick.labelsize":    9,
    "legend.fontsize":    9,
    "figure.dpi":         150,      # screen preview
    "savefig.dpi":        300,      # file output
    "axes.spines.top":    False,
    "axes.spines.right":  False,
    "axes.linewidth":     0.8,
    "xtick.major.width":  0.8,
    "ytick.major.width":  0.8,
    "pdf.fonttype":       42,       # embed fonts in PDF (required by most journals)
    "ps.fonttype":        42,
})
```

---

## Dependencies

**Python:**
```bash
pip install matplotlib seaborn pandas numpy scipy scanpy lifelines adjustText
```

**R:**
```r
install.packages(c("ggplot2", "RColorBrewer", "ggrepel", "survminer", "patchwork"))
BiocManager::install(c("ComplexHeatmap", "EnhancedVolcano", "clusterProfiler", "Gviz", "ggtree"))
```
