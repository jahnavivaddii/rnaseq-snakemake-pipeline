# Reproducible RNA-seq Analysis Pipeline

A reproducible, containerised RNA-seq analysis pipeline built using
Snakemake, FastQC, fastp, Salmon, tximport, DESeq2, and MultiQC.

## Project goals

- Build a modular RNA-seq workflow using Snakemake.
- Perform raw-read quality control and trimming.
- Quantify transcript abundance using Salmon.
- Summarise transcript-level estimates to gene-level counts using tximport.
- Perform differential gene expression analysis using DESeq2.
- Generate quality-control reports using MultiQC.
- Validate the workflow using test and published human RNA-seq datasets.
- Support reproducibility using Conda, Docker, and GitHub Actions.

## Project status

Initial project setup completed. Pipeline development is in progress.

## Workflow

FASTQ → FastQC → fastp → Salmon → tximport → DESeq2 → MultiQC

## Repository structure

- `workflow/` — Snakemake rules, environments, and workflow scripts.
- `config/` — Dataset-specific configuration.
- `scripts/` — Helper scripts.
- `docs/` — Documentation and selected figures.
- `.github/workflows/` — GitHub Actions automation.

## License

To be determined.
