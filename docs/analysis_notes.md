# Analysis notes

## Project

scRNAseq-system-immunology-demo-2026104767

## Course context

暨南大学《人工智能》课程 GitHub 上机作业（作业_04）。作者：段明辛，学号：2026104767。

This repository is a workflow template for learning Git and GitHub. The R code follows the course demonstration for a Seurat-based scRNA-seq analysis.

## Research field

Medical omics and systems immunology

## Data type

Single-cell RNA-seq, starting from a 10X Genomics filtered feature-barcode matrix.

## Main software

- R
- Seurat
- dplyr
- ggplot2
- patchwork

## Input data

The input data should be stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

Expected files:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

The input matrix is not part of this repository. Supply a dataset for which you have the appropriate access and permissions.

## QC parameters

```text
min.cells = 3
min.features = 200
nFeature_RNA > 200
nFeature_RNA < 6000
percent.mt < 15
```

The mitochondrial pattern is `^MT-` for the human demonstration. For mouse data, change it to `^mt-` in `scripts/01_create_seurat_object.R`.

## Dimensional reduction and clustering parameters

```text
Variable genes = 3000
PCA dimensions = 1:30
Resolution = 0.5
UMAP dimensions = 1:30
```

`RunPCA` is called with `npcs = 50`; the downstream neighbor graph and UMAP use dimensions `1:30`. `FindVariableFeatures` uses `selection.method = "vst"`.

## Marker gene analysis

```text
only.pos = TRUE
min.pct = 0.25
logfc.threshold = 0.25
```

Common immune marker genes visualized by the second script:

| Marker genes | Cell program / population label used in the demo |
| --- | --- |
| `CD3D`, `CD3E`, `TRAC` | T cells |
| `MS4A1`, `CD79A` | B cells |
| `NKG7`, `GNLY` | NK cells |
| `LYZ`, `LST1` | Myeloid cells |
| `S100A8`, `S100A9` | Neutrophils / inflammatory myeloid cells |
| `FCGR3A`, `MS4A7` | Monocytes / macrophages |
| `MKI67`, `TOP2A` | Proliferating cells |

These labels are starting hypotheses for visualization, not a completed cell-type annotation.

## Expected outputs

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

All are generated locally on a successful run and are excluded from Git by extension or directory rule.

## Notes

These parameters should be adjusted according to species, tissue source, sequencing depth and the biological question. Changing a threshold changes the biological results and should be recorded in both the script and this document, with a clear reason in the commit or pull request.

For human data, mitochondrial genes usually start with `MT-`.

For mouse data, mitochondrial genes usually start with `mt-`.

Only code, documentation, small configuration files and directory placeholders belong in this repository. Do not commit raw sequencing reads, complete expression matrices, large Seurat objects, temporary files or clinical identifiers.

## Validation status

At the time of the assignment, no suitable local matrix or R/Seurat runtime was available on the workstation, so the analysis itself was not executed and no biological results were produced. GitHub Actions validates the R scripts with `parse()` only; a successful syntax check does not mean the workflow was run on data. Actual execution needs the R packages listed above and a local input matrix.
