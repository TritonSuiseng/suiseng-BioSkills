# biovis — Bioinformatics Visualization Plugin

Publication-quality scientific figures for academic papers, generated automatically by Claude Code.

## What it does

When you describe a chart you need, Claude automatically activates this skill and generates a complete, runnable script (Python or R) that produces journal-ready figures.

## Chart types supported

| Chart | Use case |
|-------|----------|
| Heatmap | Gene expression matrices |
| Volcano plot | DEG analysis (DESeq2, edgeR) |
| UMAP / t-SNE | Single-cell clustering |
| Box / Violin plot | Group comparisons |
| Enrichment bar | GO / KEGG pathway results |
| PCA scatter | Sample clustering |
| Kaplan-Meier | Survival analysis |
| Manhattan plot | GWAS results |

## Output formats

Every figure is saved as:
- **PDF / SVG** — vector, editable in Illustrator / Inkscape
- **PNG at 300 DPI** — ready for journal submission

## Installation

```bash
/plugin marketplace add TritonSuiseng/suiseng-BioSkills
/plugin install biovis@suiseng-BioSkills
```

## Usage

Just describe what you need in natural language:

```
Make a volcano plot from my DESeq2 results in results.csv
Create a publication heatmap of the top 50 differentially expressed genes
Draw a Kaplan-Meier survival curve comparing high vs low expression groups
```

Claude will automatically use the biovis skill and produce a complete script + rendered figure.

## Dependencies

**Python:**
```bash
pip install matplotlib seaborn pandas numpy scipy lifelines adjustText scikit-learn
```

**R:**
```r
install.packages(c("ggplot2", "RColorBrewer", "ggrepel", "survminer", "patchwork", "ggpubr"))
BiocManager::install(c("ComplexHeatmap", "EnhancedVolcano"))
```
