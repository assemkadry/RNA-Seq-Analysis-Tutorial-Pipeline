# 🧬 RNA-Seq Differential Expression Pipeline

> An educational RNA-seq workflow, evolving into a scientifically validated, reproducible, HPC-ready research pipeline

> [!NOTE]
> **Current state:** a manual, step-by-step teaching workflow (`RNA_script.sh` and three R scripts), run command by command in an interactive terminal. It is not yet automated, version-pinned or scientifically validated; those are objectives in [ROADMAP.md](ROADMAP.md).

---

This repository provides a step-by-step workflow for analyzing paired-end RNA-Seq data. It covers preprocessing, alignment, quantification, and differential expression analysis using open-source tools.  
The workflow was developed as part of the **Next Generation Sequencing (NGS)** course at the **School of Biotechnology, Nile University, Egypt**, where it was taught to 300–360 students across three NGS course cohorts.

---

## Table of Contents
- [Educational Context](#educational-context)
- [Dataset Overview](#dataset-overview)
- [Pipeline Steps](#pipeline-steps)
- [Tools Used](#tools-used)
- [Folder Structure](#folder-structure)
- [How to Run](#how-to-run)
- [Output](#output)
- [System Requirements](#system-requirements)
- [Example Output Files](#example-output-files)
- [Current Limitations](#current-limitations)
- [Roadmap](#roadmap)
- [Acknowledgements and Open Questions](#acknowledgements-and-open-questions)
- [Instructor](#instructor)
- [License](#license)

---

## Educational Context

This pipeline was designed for undergraduate students enrolled in the NGS course.  
It provides hands-on experience with standard tools and workflows in transcriptomics. Some steps are simplified for teaching; see [Current Limitations](#current-limitations).

---

## Dataset Overview

**Samples:**
- 🧪 **Cancer (3 replicates)**  
  `cancer_sample_1.read1.fastq.gz` & `read2.fastq.gz`  
  `cancer_sample_2.read1.fastq.gz` & `read2.fastq.gz`  
  `cancer_sample_3.read1.fastq.gz` & `read2.fastq.gz`  

- 🧬 **Normal (3 replicates)**  
  `normal_sample_1.read1.fastq.gz` & `read2.fastq.gz`  
  `normal_sample_2.read1.fastq.gz` & `read2.fastq.gz`  
  `normal_sample_3.read1.fastq.gz` & `read2.fastq.gz`

**Reference:** human chromosome 22 only (`reference_genome_chr22.fa`, `chr22.gtf`).  
The dataset's provenance is not yet documented; see [Acknowledgements and Open Questions](#acknowledgements-and-open-questions).

---

## Pipeline Steps

1. **Directory Setup**  
   Create folders for raw data, trimmed reads, reference genome, and alignments.

2. **Tool Installation**  
   Install Miniconda and required packages using Bioconda.

3. **Quality Control**  
   Run FastQC and summarize results with MultiQC.

4. **Trimming**  
   Trim low-quality bases and adapters using Trimmomatic.

5. **Alignment**  
   - Index the reference genome using BWA  
   - Align reads using BWA MEM (not splice-aware; see [Current Limitations](#current-limitations))  
   - Convert and sort SAM to BAM using SAMtools

6. **Quantification**  
   Use Subread’s `featureCounts` to count mapped reads per gene.

7. **Differential Expression Analysis**  
   Use DESeq2 in R to identify differentially expressed genes.

8. **Visualization**  
   Generate volcano plots and heatmaps using R scripts.

---

## Tools Used

| Step                | Tool                      | Description                                  |
|---------------------|---------------------------|----------------------------------------------|
| QC                  | `FastQC`, `MultiQC`        | Raw read quality assessment                  |
| Trimming            | `Trimmomatic`              | Adapter and base quality trimming            |
| Alignment           | `BWA`, `SAMtools`          | Read alignment and sorting                   |
| Quantification      | `Subread (featureCounts)`  | Gene-level read counting                     |
| Analysis            | `R`, `DESeq2`              | DEG analysis and statistical testing         |
| Visualization       | `ggplot2`, `gplots`        | Volcano plot; heatmap (`heatmap.2`)          |

---

## Folder Structure

```
~/workdir/
├── fqData/            # RNA_seq_data.tar.gz, raw FASTQ files, QC reports
├── trimmed/           # Trimmed reads, Trimmomatic logs, QC reports
├── sample_data/       # Reference genome (chr22) & GTF
├── bwa_align/
│   └── bwaIndex/      # BWA index files
├── diff_exp/
│   ├── sam_files/     # BWA-MEM SAM output
│   ├── bams/          # Sorted, indexed BAM files
│   └── ...            # Counts, DESeq2 results, plots
└── scripts/           # R scripts
```

---

## How to Run

Run `RNA_script.sh` step by step in an interactive terminal. It cannot yet run unattended as `bash RNA_script.sh`: the Miniconda installation requires restarting the terminal, and `conda activate` and some `conda install` commands need an interactive shell.

Place these input files before the steps that use them (download commands are the commented-out `gdown` lines in the script):

- `~/workdir/fqData/RNA_seq_data.tar.gz`
- `~/workdir/sample_data/reference_genome_chr22.fa`
- `~/workdir/sample_data/chr22.gtf`

The script downloads the R scripts from [NGS-R-Scripts](https://github.com/assemkadry/NGS-R-Scripts); this repository keeps copies of them.

---

## Output

- 📑 Quality Control Reports (FastQC/MultiQC)
- ✂️ Trimmed FASTQ files
- 🧬 Aligned BAM files
- 🧮 Counts matrix (from featureCounts)
- 📊 DEG results (DESeq2)
- 🖼 Volcano plot and heatmap

---

## System Requirements

- Linux x86-64 (the script installs the Linux x86-64 Miniconda)
- 8GB+ RAM (suggested; not benchmarked)
- Internet connection (for installing dependencies)
- Disk space: ~20 GB recommended (not benchmarked)

---

## Example Output Files

In `~/workdir/diff_exp/`:

- `counts.txt`, `simple_counts.txt` (featureCounts output and count matrix)
- `results_deseq2.tsv` (DESeq2 results, all tested genes)
- `filtered_results_deseq2.tsv` (rows with `padj < 0.05`)
- `norm-matrix-deseq2.tsv` (normalized counts of genes with `padj < 0.05`)
- `volcano_plot.pdf`
- `heatmap.pdf`

---

## Current Limitations

The current workflow is designed for teaching and has known limitations:

- **Alignment:** BWA-MEM is not splice-aware; reads spanning exon–exon junctions are clipped or split. RNA-seq analyses usually use a splice-aware aligner (e.g. STAR, HISAT2) or transcript quantification (e.g. Salmon).
- **Counting:** with Subread 2.0.2 or later, `featureCounts -p` counts reads rather than fragments unless `--countReadPairs` is added. BWA does not write the `NH` tag that featureCounts uses to detect multi-mapping reads. Library strandedness is not set.
- **Reproducibility:** software versions are not pinned, and the Trimmomatic adapter path is tied to one package build (`trimmomatic-0.39-2`) that current Bioconda installs do not provide.
- **Analysis:** no sample-level QC (e.g. PCA) or fold-change shrinkage; the volcano plot is drawn from the filtered (`padj < 0.05`) table.
- **Flexibility:** sample names, the 3 × 3 design and paths under `~/workdir` are hard-coded.

---

## Roadmap

Planned objectives (scientific validation, reproducibility, automation and HPC support, and improved teaching materials) are listed in [ROADMAP.md](ROADMAP.md). None are implemented yet. The workflow manager and the distribution route, including possible Bioconda packaging, have not been chosen.

---

## Acknowledgements and Open Questions

Parts of this workflow were adapted from the [Biostar Handbook](https://www.biostarhandbook.com/).

Open questions:

- **Dataset provenance:** the original source, genome build, annotation release, library strandedness and replicate type are not yet documented.
- **Reuse terms:** the terms under which the adapted Biostar Handbook material may be reused and redistributed here have not been confirmed.
- **License:** pending review; see [License](#license).

---

## Instructor

**Assem Kadry Elsherif**  
Assistant Lecturer, School of Biotechnology  
Nile University, Egypt

📧 akadry@nu.edu.eg  
🌍 [LinkedIn Author Profile](https://www.linkedin.com/in/assem-kadry-elsherif-ab401213a/)

---

## License

Licensing for this repository is pending review, including the reuse terms of material adapted from the Biostar Handbook. No license file is included yet.
