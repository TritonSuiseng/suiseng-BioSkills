# R Chart Reference — Bioinformatics Figures

Complete, copy-paste-ready R code patterns for common bioinformatics chart types.
All examples follow publication standards (see SKILL.md for style rules).

---

## Table of Contents
1. [ggplot2 Theme](#ggplot2-publication-theme)
2. [Heatmap (ComplexHeatmap)](#heatmap-complexheatmap)
3. [Volcano Plot (EnhancedVolcano)](#volcano-plot-enhancedvolcano)
4. [Box / Violin Plot](#box--violin-plot)
5. [Enrichment Bar Plot](#enrichment-bar-plot)
6. [Kaplan-Meier (survminer)](#kaplan-meier-survminer)
7. [Multi-panel Figures (patchwork)](#multi-panel-figures-patchwork)

---

## ggplot2 Publication Theme

Apply this theme to all ggplot2 figures for consistent publication aesthetics:

```r
library(ggplot2)

theme_publication <- function(base_size = 11, base_family = "Arial") {
  theme_classic(base_size = base_size, base_family = base_family) +
    theme(
      axis.title       = element_text(size = base_size),
      axis.text        = element_text(size = base_size - 2, color = "black"),
      legend.title     = element_text(size = base_size - 1),
      legend.text      = element_text(size = base_size - 2),
      legend.key.size  = unit(0.4, "cm"),
      strip.background = element_rect(fill = "grey92", color = NA),
      strip.text       = element_text(size = base_size - 1, face = "bold"),
      plot.title       = element_text(size = base_size + 1, face = "bold"),
      plot.margin      = margin(5, 10, 5, 5),
    )
}

# Usage: add + theme_publication() to any ggplot
```

---

## Heatmap (ComplexHeatmap)

```r
library(ComplexHeatmap)
library(circlize)
set.seed(42)

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  <- 8    # inches
FIGURE_HEIGHT <- 7    # inches
OUTPUT_PREFIX <- "heatmap"
CMAP_RANGE    <- c(-3, 0, 3)   # colormap break points
# ============================================================

# Replace with: mat <- as.matrix(read.csv("expr.csv", row.names = 1))
mat <- matrix(rnorm(200), nrow = 20,
              dimnames = list(paste0("Gene_", 1:20),
                              paste0("Sample_", 1:10)))

col_fun <- colorRamp2(CMAP_RANGE, c("#4393C3", "white", "#D6604D"))

ht <- Heatmap(
  mat,
  name            = "log2FC",
  col             = col_fun,
  cluster_rows    = TRUE,
  cluster_columns = TRUE,
  show_row_dend   = TRUE,
  show_column_dend= TRUE,
  row_names_gp    = gpar(fontsize = 8),
  column_names_gp = gpar(fontsize = 8),
  heatmap_legend_param = list(title_gp = gpar(fontsize = 9),
                               labels_gp = gpar(fontsize = 8))
)

pdf(paste0(OUTPUT_PREFIX, ".pdf"), width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
draw(ht)
dev.off()

png(paste0(OUTPUT_PREFIX, ".png"), width = FIGURE_WIDTH, height = FIGURE_HEIGHT,
    units = "in", res = 300)
draw(ht)
dev.off()
```

---

## Volcano Plot (EnhancedVolcano)

```r
library(EnhancedVolcano)
set.seed(42)

# ============================================================
# EDITABLE PARAMETERS
FC_CUTOFF     <- 1.0
PVAL_CUTOFF   <- 0.05
OUTPUT_PREFIX <- "volcano"
FIGURE_WIDTH  <- 6
FIGURE_HEIGHT <- 6
# ============================================================

# Replace with your DESeq2 / edgeR results
df <- data.frame(
  gene   = paste0("Gene_", 1:500),
  log2FC = rnorm(500, 0, 1.5),
  padj   = runif(500, 1e-20, 1)
)
rownames(df) <- df$gene

p <- EnhancedVolcano(
  df,
  lab         = rownames(df),
  x           = "log2FC",
  y           = "padj",
  pCutoff     = PVAL_CUTOFF,
  FCcutoff    = FC_CUTOFF,
  pointSize   = 1.5,
  labSize     = 2.5,
  colAlpha    = 0.7,
  legendPosition = "right",
  legendLabSize  = 9,
  axisLabSize    = 11,
  title       = NULL,
  subtitle    = NULL,
)

ggsave(paste0(OUTPUT_PREFIX, ".pdf"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
ggsave(paste0(OUTPUT_PREFIX, ".png"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT, dpi = 300)
```

---

## Box / Violin Plot

```r
library(ggplot2)
library(ggpubr)
set.seed(42)

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  <- 5
FIGURE_HEIGHT <- 4.5
PALETTE       <- c("#E41A1C", "#377EB8", "#4DAF4A")
OUTPUT_PREFIX <- "boxplot"
COMPARISONS   <- list(c("Control", "Treatment A"), c("Control", "Treatment B"))
# ============================================================

df <- data.frame(
  value = c(rnorm(40, 5, 1), rnorm(40, 7, 1.2), rnorm(40, 4.5, 0.9)),
  group = rep(c("Control", "Treatment A", "Treatment B"), each = 40)
)

p <- ggplot(df, aes(x = group, y = value, fill = group)) +
  geom_violin(alpha = 0.4, trim = FALSE) +
  geom_boxplot(width = 0.15, outlier.size = 0.5, alpha = 0.8) +
  scale_fill_manual(values = PALETTE) +
  stat_compare_means(comparisons = COMPARISONS, method = "wilcox.test",
                     label = "p.signif", size = 3.5) +
  labs(x = NULL, y = "Expression Level (FPKM)") +
  theme_publication() +
  theme(legend.position = "none")

ggsave(paste0(OUTPUT_PREFIX, ".pdf"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
ggsave(paste0(OUTPUT_PREFIX, ".png"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT, dpi = 300)
```

---

## Enrichment Bar Plot

```r
library(ggplot2)
library(dplyr)
set.seed(42)

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  <- 7
FIGURE_HEIGHT <- 5
TOP_N         <- 15
OUTPUT_PREFIX <- "enrichment"
COLOR_UP      <- "#D62728"
COLOR_DOWN    <- "#1F77B4"
# ============================================================

# Replace with clusterProfiler result table
df <- data.frame(
  term      = paste0("GO:term_", sprintf("%04d", 1:TOP_N)),
  log10p    = -log10(runif(TOP_N, 1e-20, 0.05)),
  direction = sample(c("Up", "Down"), TOP_N, replace = TRUE)
) %>% arrange(log10p)
df$term <- factor(df$term, levels = df$term)

p <- ggplot(df, aes(x = log10p, y = term, fill = direction)) +
  geom_col(width = 0.7) +
  geom_vline(xintercept = -log10(0.05), linetype = "dashed", color = "grey50", size = 0.5) +
  scale_fill_manual(values = c("Up" = COLOR_UP, "Down" = COLOR_DOWN)) +
  labs(x = "-log₁₀(Adjusted p-value)", y = NULL, fill = "Direction") +
  theme_publication()

ggsave(paste0(OUTPUT_PREFIX, ".pdf"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
ggsave(paste0(OUTPUT_PREFIX, ".png"), p, width = FIGURE_WIDTH, height = FIGURE_HEIGHT, dpi = 300)
```

---

## Kaplan-Meier (survminer)

```r
library(survival)
library(survminer)
set.seed(42)

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  <- 6
FIGURE_HEIGHT <- 5.5
PALETTE       <- c("#D62728", "#1F77B4")
OUTPUT_PREFIX <- "km_curve"
# ============================================================

# Replace with your survival data frame
df <- data.frame(
  time   = c(rexp(50, 1/12), rexp(50, 1/20)),
  status = c(rbinom(50, 1, 0.7), rbinom(50, 1, 0.5)),
  group  = rep(c("High expression", "Low expression"), each = 50)
)

fit <- survfit(Surv(time, status) ~ group, data = df)

p <- ggsurvplot(
  fit,
  data          = df,
  palette       = PALETTE,
  conf.int      = TRUE,
  pval          = TRUE,
  pval.size     = 4,
  risk.table    = TRUE,
  risk.table.height = 0.25,
  xlab          = "Time (months)",
  ylab          = "Survival Probability",
  legend.title  = "",
  ggtheme       = theme_publication()
)

ggsave(paste0(OUTPUT_PREFIX, ".pdf"),
       print(p), width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
ggsave(paste0(OUTPUT_PREFIX, ".png"),
       print(p), width = FIGURE_WIDTH, height = FIGURE_HEIGHT, dpi = 300)
```

---

## Multi-panel Figures (patchwork)

```r
library(ggplot2)
library(patchwork)

# ============================================================
# EDITABLE PARAMETERS
FIGURE_WIDTH  <- 10
FIGURE_HEIGHT <- 8
OUTPUT_PREFIX <- "figure1_panel"
# ============================================================

# Build individual panels (replace with real data / real plots)
set.seed(42)
p1 <- ggplot(data.frame(x=rnorm(100), y=rnorm(100), g=sample(letters[1:3],100,T)),
             aes(x, y, color=g)) +
  geom_point(alpha=0.7, size=1.5) + theme_publication() + labs(title="A")

p2 <- ggplot(data.frame(g=c("Ctrl","TrtA","TrtB"), v=c(5,7,4.5)),
             aes(g, v, fill=g)) +
  geom_col() + theme_publication() + theme(legend.position="none") + labs(title="B")

p3 <- ggplot(data.frame(x=rnorm(200)), aes(x)) +
  geom_histogram(bins=30, fill="#377EB8", color="white") +
  theme_publication() + labs(title="C")

# Compose
layout <- (p1 | p2) / p3

ggsave(paste0(OUTPUT_PREFIX, ".pdf"), layout,
       width = FIGURE_WIDTH, height = FIGURE_HEIGHT)
ggsave(paste0(OUTPUT_PREFIX, ".png"), layout,
       width = FIGURE_WIDTH, height = FIGURE_HEIGHT, dpi = 300)
```

---

## Journal-Specific Notes

| Journal | Max figure width | Font requirements | Format |
|---------|-----------------|-------------------|--------|
| Nature / Nature family | 89 mm (1 col) / 183 mm (2 col) | Arial/Helvetica ≥7pt | TIFF 300 DPI or PDF |
| Cell | 85 mm / 170 mm | Arial ≥6pt | PDF preferred |
| PLOS ONE | 2.63 in / 5.5 in | Arial ≥8pt | TIFF 300 DPI |
| Science | 5.5 cm / 12 cm | Helvetica | EPS / PDF |
| Bioinformatics (OUP) | flexible | Times New Roman | PDF/EPS |

Always check the journal's specific figure guidelines before final submission.
