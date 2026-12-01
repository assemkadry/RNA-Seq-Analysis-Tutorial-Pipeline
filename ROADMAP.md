# Roadmap

This project is evolving from a manual teaching workflow into a scientifically validated, reproducible, HPC-ready RNA-seq research pipeline, with improved teaching materials. Everything below the "Current state" section is a future objective, not an existing feature.

## Current state

- `RNA_script.sh`: a manual, step-by-step command log (FastQC/MultiQC, Trimmomatic, BWA-MEM, SAMtools, featureCounts, DESeq2, plots) for one chromosome 22 teaching dataset with a fixed 3 × 3 design
- `DESeq2.r`, `volcano_plot.r`, `heatmap.r`: R scripts for differential expression and plotting
- Taught to 300–360 students across three NGS course cohorts at Nile University
- Not automated, version-pinned or validated; see [Current Limitations](README.md#current-limitations)

## Scope

Each automated step should correspond to a step students can run and inspect by hand. Replacing mature production pipelines such as [nf-core/rnaseq](https://nf-co.re/rnaseq) is not a goal; established pipelines serve as references to compare against.

## Phase 1 — Document and stabilise the teaching workflow

- [ ] Document dataset provenance: source, genome build, annotation release, subsetting, strandedness, replicate type, data licence
- [ ] Record the software versions used in the course
- [ ] Fix steps that fail on current installations (Trimmomatic adapter path, interactive `conda install` prompts)
- [ ] Use the R scripts in this repository instead of downloading them at run time
- [ ] Keep the original manual workflow available as the teaching baseline

## Phase 2 — Scientific corrections and validation

- [ ] Splice-aware alignment (e.g. HISAT2, STAR) and/or transcript quantification (e.g. Salmon)
- [ ] Count fragments rather than reads, count by gene ID, set strandedness from the data
- [ ] A sample sheet that defines conditions explicitly
- [ ] Sample-level QC (variance-stabilised data, PCA, sample distances), fold-change shrinkage, and the same significance thresholds in tables and plots
- [ ] Post-alignment QC, aggregated with MultiQC
- [ ] Define what "validated" means before claiming it: a small test dataset with expected outputs, a public dataset with known expected differences (e.g. spike-in controls), and agreement with an established pipeline on the same input

## Phase 3 — Reproducibility, automation and HPC

- [ ] Port to a workflow manager (see [Open decisions](#open-decisions))
- [ ] Configuration file and sample sheet; no hard-coded paths, sample names or thread counts
- [ ] Pinned software environments and containers
- [ ] Cluster scheduler support (e.g. SLURM), resumable runs, per-step logs
- [ ] Automated tests on the test dataset (continuous integration)

Phase 3 follows Phase 2 on purpose: automating the workflow before the scientific corrections would scale up its current errors.

## Phase 4 — Teaching materials

- [ ] One module per step: learning objectives, commands, expected output, common mistakes
- [ ] Exercises comparing methods (e.g. BWA vs splice-aware alignment, read vs fragment counting)
- [ ] Instructor notes; graded assessments and answer keys kept out of this public repository
- [ ] A guide from the manual workflow to the automated pipeline

Phase 4 can run alongside Phases 2 and 3.

## Open decisions

Deliberately left open:

- **Workflow manager:** Snakemake, Nextflow or another option. Criteria: readability for students, HPC scheduler support, container support, community and long-term maintenance.
- **Distribution:** Bioconda, WorkflowHub, the Snakemake Workflow Catalog or another route. Bioconda requires a licence that allows redistribution, and it fits best if the pipeline provides a command-line entry point.
- **Licensing:** confirm the reuse terms of the material adapted from the Biostar Handbook, then add a licence file. Redistribution, including Bioconda, depends on this.
- **Releases and archiving:** versioned releases and a citable DOI (e.g. Zenodo).
