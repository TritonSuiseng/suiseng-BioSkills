<p align="center">
  <h1 align="center">🧬 suiseng-BioSkills</h1>
  <p align="center">
    A Claude Code plugin marketplace for bioinformatics & scientific data visualization
    <br />
    生物信息学与科学数据可视化的 Claude Code 插件市场
  </p>
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#中文">中文</a>
</p>

---

<a id="english"></a>

## 🌍 English

### About

**suiseng-BioSkills** is a curated plugin marketplace for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), focused on **bioinformatics** and **scientific data visualization**. Every plugin is designed to help researchers produce **publication-quality** figures with a single natural-language request.

### Quick Start

#### 1. Add the Marketplace

In Claude Code, run:

```bash
/plugin marketplace add TritonSuiseng/suiseng-BioSkills
```

#### 2. Browse & Install Plugins

```bash
# List all available plugins
/plugin marketplace list

# Install the biovis plugin
/plugin install biovis@suiseng-BioSkills
```

#### 3. Use It

Just describe the figure you need in natural language:

```
Make a volcano plot from my DESeq2 results in results.csv
Create a publication heatmap of the top 50 differentially expressed genes
Draw a Kaplan-Meier survival curve comparing high vs low expression groups
```

Claude will automatically activate the skill and generate a complete, runnable script with rendered figures.

### Available Plugins

| Plugin | Description | Version | Language |
|--------|-------------|---------|----------|
| [biovis](./plugins/biovis/) | Publication-quality bioinformatics figures — heatmap, volcano, UMAP, KM curve, Manhattan plot, and more | 1.0.0 | Python / R |

### biovis — Chart Types

| Chart Type | Common Use Case |
|------------|----------------|
| 🔥 Heatmap | Gene expression matrices |
| 🌋 Volcano plot | Differential expression analysis (DESeq2, edgeR) |
| 🗺️ UMAP / t-SNE | Single-cell clustering |
| 📦 Box / Violin plot | Group comparisons with statistics |
| 📊 Enrichment bar | GO / KEGG pathway results |
| 🎯 PCA scatter | Sample clustering & QC |
| 📈 Kaplan-Meier | Survival analysis |
| 🏔️ Manhattan plot | GWAS results |
| 🌳 Phylogenetic tree | Evolutionary analysis |
| 🧬 Genome browser track | ChIP-seq, ATAC-seq |

### Output

Every figure is saved in multiple formats:

- **PDF / SVG** — vector, editable in Illustrator or Inkscape
- **PNG at 300+ DPI** — ready for journal submission

All figures follow journal standards: clean typography (Arial/Helvetica), colorblind-safe palettes, proper axis labels, and statistical annotations.

### Dependencies

**Python:**
```bash
pip install matplotlib seaborn pandas numpy scipy scanpy lifelines adjustText scikit-learn
```

**R:**
```r
install.packages(c("ggplot2", "RColorBrewer", "ggrepel", "survminer", "patchwork", "ggpubr"))
BiocManager::install(c("ComplexHeatmap", "EnhancedVolcano", "clusterProfiler"))
```

### Team Setup (Optional)

To let your team auto-discover this marketplace, add the following to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "suiseng-BioSkills": {
      "source": {
        "source": "github",
        "repo": "TritonSuiseng/suiseng-BioSkills"
      }
    }
  }
}
```

---

<a id="中文"></a>

## 🇨🇳 中文

### 简介

**suiseng-BioSkills** 是一个专为 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 打造的插件市场，专注于 **生物信息学** 与 **科学数据可视化**。每个插件都能帮助科研人员通过一句自然语言描述，生成 **发表级质量** 的科学图表。

### 快速开始

#### 1. 添加市场

在 Claude Code 中运行：

```bash
/plugin marketplace add TritonSuiseng/suiseng-BioSkills
```

#### 2. 浏览并安装插件

```bash
# 列出所有可用插件
/plugin marketplace list

# 安装 biovis 插件
/plugin install biovis@suiseng-BioSkills
```

#### 3. 使用

用自然语言描述你需要的图表即可：

```
用我的 DESeq2 结果 results.csv 画一个火山图
创建前 50 个差异表达基因的发表级热图
画一个高表达 vs 低表达组的 Kaplan-Meier 生存曲线
```

Claude 会自动激活技能，生成完整的可运行脚本和渲染图表。

### 可用插件

| 插件 | 描述 | 版本 | 语言 |
|------|------|------|------|
| [biovis](./plugins/biovis/) | 发表级生物信息学图表 — 热图、火山图、UMAP、生存曲线、曼哈顿图等 | 1.0.0 | Python / R |

### biovis — 支持的图表类型

| 图表类型 | 常见用途 |
|----------|---------|
| 🔥 热图 (Heatmap) | 基因表达矩阵 |
| 🌋 火山图 (Volcano) | 差异表达分析（DESeq2、edgeR）|
| 🗺️ UMAP / t-SNE | 单细胞聚类 |
| 📦 箱线图 / 小提琴图 | 组间比较与统计检验 |
| 📊 富集柱状图 | GO / KEGG 通路分析结果 |
| 🎯 PCA 散点图 | 样本聚类与质控 |
| 📈 Kaplan-Meier 曲线 | 生存分析 |
| 🏔️ 曼哈顿图 (Manhattan) | GWAS 结果 |
| 🌳 系统发育树 | 进化分析 |
| 🧬 基因组浏览器轨迹 | ChIP-seq、ATAC-seq |

### 输出格式

每张图表都会保存为多种格式：

- **PDF / SVG** — 矢量格式，可在 Illustrator 或 Inkscape 中编辑
- **PNG (300+ DPI)** — 可直接用于期刊投稿

所有图表遵循期刊标准：清晰的排版（Arial/Helvetica 字体）、色盲友好配色、规范的坐标轴标签和统计标注。

### 依赖安装

**Python：**
```bash
pip install matplotlib seaborn pandas numpy scipy scanpy lifelines adjustText scikit-learn
```

**R：**
```r
install.packages(c("ggplot2", "RColorBrewer", "ggrepel", "survminer", "patchwork", "ggpubr"))
BiocManager::install(c("ComplexHeatmap", "EnhancedVolcano", "clusterProfiler"))
```

### 团队配置（可选）

如果你希望团队成员自动发现此市场，在项目根目录的 `.claude/settings.json` 中添加：

```json
{
  "extraKnownMarketplaces": {
    "suiseng-BioSkills": {
      "source": {
        "source": "github",
        "repo": "TritonSuiseng/suiseng-BioSkills"
      }
    }
  }
}
```

---

## 📄 License

MIT © [TritonSuiseng](https://github.com/TritonSuiseng)
