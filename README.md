# scRNAseq-system-immunology-demo-2026104767

[![Repository checks](https://github.com/sta-Create/scRNAseq-system-immunology-demo-2026104767/actions/workflows/repo-checks.yml/badge.svg?branch=main)](https://github.com/sta-Create/scRNAseq-system-immunology-demo-2026104767/actions/workflows/repo-checks.yml)

> 暨南大学《人工智能》课程 · GitHub 上机作业（作业_04）  
> 作者：段明辛　学号：2026104767

## Project overview

This repository contains R scripts for a basic single-cell RNA-seq (scRNA-seq) analysis workflow using Seurat. It is the teaching project built for the GitHub assignment: the original analysis is kept as two readable R scripts, while Git history, documentation, checks and releases show how the project can be maintained reproducibly.

The workflow covers loading a 10X Genomics matrix, creating a Seurat object, quality control, normalization, dimensional reduction, clustering, UMAP visualization, marker discovery and basic immune-cell marker visualization.

> [!NOTE]
> This is a course demonstration repository. It does **not** include sequencing data, real biological results or large Seurat objects. The scripts describe a reproducible workflow template and were not used to make biological claims. See [Validation status](#validation-status).

## Research field

Medical omics and systems immunology, with an emphasis on immune-cell heterogeneity analysis and reproducible analysis code.

## Analysis workflow

This demo contains two R scripts that are run in numerical order:

1. [`scripts/01_create_seurat_object.R`](scripts/01_create_seurat_object.R)  
   Read 10X Genomics scRNA-seq data and create a raw Seurat object.

2. [`scripts/02_qc_cluster_marker.R`](scripts/02_qc_cluster_marker.R)  
   Perform quality control, normalization, dimensional reduction, clustering, UMAP visualization, marker gene analysis and immune marker visualization.

```mermaid
flowchart LR
    A["10X filtered matrix"] --> B["01 · Create Seurat object"]
    B --> C["Raw Seurat object (.rds)"]
    C --> D["02 · QC, clustering and markers"]
    D --> E["Processed object, marker table and figures"]
```

### Key analysis parameters

| Stage | Parameter | Value |
| --- | --- | --- |
| Object creation | `min.cells` / `min.features` | `3` / `200` |
| Mitochondrial genes | `pattern` (human data) | `^MT-` |
| Cell filtering | `nFeature_RNA` | `> 200` and `< 6000` |
| Cell filtering | `percent.mt` | `< 15` |
| Variable features | `selection.method` / `nfeatures` | `vst` / `3000` |
| Dimensionality reduction | PCA / neighbor graph / UMAP dimensions | `1:30` |
| Clustering | `resolution` | `0.5` |
| Marker discovery | `only.pos` / `min.pct` / `logfc.threshold` | `TRUE` / `0.25` / `0.25` |

These values are teaching defaults and should be adjusted for species, tissue, sequencing depth and the biological question. The full parameter record is in [`docs/analysis_notes.md`](docs/analysis_notes.md).

## Requirements

- R and `Rscript` available on `PATH`.
- R packages: `Seurat`, `dplyr`, `ggplot2` and `patchwork`.
- A local 10X Genomics filtered feature-barcode matrix for the dataset being analysed.

## Directory structure

```text
scRNAseq-system-immunology-demo-2026104767/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── analysis-change.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       └── repo-checks.yml
├── .gitattributes
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
│
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
│
├── data/
│   ├── raw/
│   └── metadata/
│
├── results/
│   ├── objects/
│   └── tables/
│
├── figures/
│   └── figure1/
│
└── docs/
    ├── analysis_notes.md
    └── github_workflow.md
```

Empty working directories are represented by `.gitkeep` files. Real inputs and generated objects stay on the local computer or analysis server.

## Input data

The expected input data are 10X Genomics formatted files stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

This folder usually contains:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

The matrix is intentionally excluded from Git. Prepare the folder locally before running the scripts from the repository root.

## Running order

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

The scripts use paths relative to the repository root, so run both commands from the project root after placing the input matrix in `data/raw/filtered_feature_bc_matrix/`. The first script saves the raw object consumed by the second script.

## Output files

Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

These paths are outputs produced when the workflow is run with suitable local input data; the binary objects, compressed matrices and generated result files are not committed to this repository.

## Validation status

GitHub Actions runs the [`Repository checks`](.github/workflows/repo-checks.yml) workflow on pushes and pull requests targeting `main`:

- required project files must exist and be non-empty;
- tracked files must be at most 1 MiB and must not use large sequencing or single-cell file extensions;
- representative raw-data, object and temporary paths must match `.gitignore`;
- both R scripts must parse successfully with R.

The workflow checks syntax and repository hygiene only. It does not install Seurat or execute the analysis, because neither the input matrix nor the large analysis objects are stored in Git. No figures or marker tables were generated as part of this assignment.

## Git and GitHub workflow

This repository also demonstrates an advanced, reviewable Git workflow:

- **Small, meaningful commits** on `main` built the project in logical stages (initial structure, script 1, script 2, analysis notes).
- **Topic branches and pull requests** introduced the collaboration guide and automated checks, with an issue linked to the documentation work.
- **Continuous integration** validates R syntax and guards against committing large data or objects.
- **Versioning** uses the annotated tag `v1.0.0` and a GitHub Release with curated notes; see [`CHANGELOG.md`](CHANGELOG.md).
- **Collaboration conventions** are documented in [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`docs/github_workflow.md`](docs/github_workflow.md).

For manuscript revisions, a separate branch such as `revision_1` can be created from `main` so that the stable version remains untouched until the revised analysis is reviewed.

## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub. This repository stores code, documentation, small configuration files and reviewable history only.

The `.gitignore` covers raw sequencing formats, single-cell containers, compressed archives, Cell Ranger output folders, large data folders and temporary files. Before any future push, verify with `git status` and `git ls-files` that no sensitive or large file is tracked.

For human data, mitochondrial genes usually start with `MT-`; for mouse data they usually start with `mt-`. This demo uses the human pattern and has no attached patient or clinical data.
