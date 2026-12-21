# Changelog

本文件记录此课程项目的重要变更。格式参考 Keep a Changelog，版本号遵循 Semantic Versioning。

## [1.0.0] - 2026-12-21

### Added

- Initial scRNA-seq teaching project with README and `.gitignore` protection for raw data, large single-cell files and generated objects.
- `scripts/01_create_seurat_object.R`: read a 10X matrix, create a Seurat object and record mitochondrial content.
- `scripts/02_qc_cluster_marker.R`: quality-control filtering, normalization, dimensionality reduction, clustering, UMAP plots, marker discovery and immune-marker visualization.
- `docs/analysis_notes.md`: analysis purpose, input expectations and a reproducible record of key parameters.
- `docs/github_workflow.md`, `CONTRIBUTING.md`, issue and pull-request templates for reviewable collaboration.
- GitHub Actions repository checks for required files, oversized or sensitive tracked inputs, ignore rules and R syntax.
- First stable release tag `v1.0.0`.

### Notes

This is a workflow template, not a completed biological study. No input data, binary Seurat objects, generated figures or marker tables are included. See the README validation status for what was checked automatically.
