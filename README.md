# ctDNA KRAS Variant Analysis Pipeline

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)]()
[![NGS](https://img.shields.io/badge/NGS-ctDNA_Pipeline-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)]()

This repository contains a complete ctDNA analysis workflow that takes raw sequencing metadata and produces clear, focused KRAS exon variant and coverage summaries. My goal was to build a pipeline that is easy to read, simple to follow, and transparent in how each step leads to the next. The code and structure are meant to make sense to both technical and non-technical readers.

A separate file, `REPORTS.md`, provides a detailed discussion of the results, including interpretation of the KRAS signal, depth patterns, and sample level observations. The README is centered on the reasoning behind the pipeline and the design decisions that shape it.

---

## Thought process and design

This project is built around a straightforward question:

**Given ctDNA sequencing for a single patient, can we clearly describe what is happening in the KRAS exon and present it in a way that others can easily understand**

To keep the workflow focused and reliable, I followed a few guiding ideas:

1. Begin with metadata rather than hard coded files  
   - This makes the process scalable to more patients or larger studies.  
   - It also makes sample selection transparent and reproducible.

2. Treat quality control and alignment as a critical foundation  
   - Poor QC or weak alignment can easily distort variant results.  
   - Using FastQC, MultiQC, and flagstat summaries ensures the data is strong before moving forward.

3. Focus analysis on a clinically meaningful region  
   - KRAS is a well known driver in several cancers.  
   - Working at the exon level keeps the workflow simple while keeping the results relevant.

4. Create visual outputs that answer the actual biological questions  
   - Instead of many complicated plots, the pipeline produces a small set of direct and interpretable figures: VAF across the exon, depth across the exon, and comparisons across samples.

---


## Project structure

```text
GTM_CTDNA_TAKEHOME/
│
├── notebooks/
│   ├── 01_metadata_and_patient_selection.ipynb
│   ├── 02_qc_and_alignment.ipynb
│   ├── 03_kras_variant_extraction.ipynb
│   └── 04_visualisations.ipynb
│
├── data/
│   ├── runinfo.csv
│   └── fastq/
│
├── results/
│   ├── qc/           # FastQC and MultiQC reports
│   ├── alignment/    # Sorted and indexed BAM files
│   ├── variants/     # KRAS variant tables or json
│   └── plots/        # Exported figures from Notebook 04
│
├── scripts/
├── REPORTS.md
└── README.md
```

Each notebook represents one logical stage of the pipeline. This makes it easy for a reviewer to read, rerun, and debug any part in isolation.

---

## Workflow overview and why each step is there

### 1. Metadata and patient selection

Notebook: `01_metadata_and_patient_selection.ipynb`

**What happens**

- Load the run metadata file (`runinfo.csv`).  
- Filter by patient identifier to find plasma samples for the target patient.  
- Record the final list of SRA accessions used downstream.

**Why it matters**

- This shows the link between the study design and the exact runs you process.  
- It makes it easy to extend to new patients by changing only the selection logic.  

Key outputs:

- A clean table of runs for the chosen patient (for example, SRR13973902, SRR13974025, SRR13974026, SRR13974027).  

---

### 2. Quality control and alignment

Notebook: `02_qc_and_alignment.ipynb`

**What happens**

- Download paired end FASTQ files for the selected runs.  
- Run FastQC on each FASTQ and aggregate with MultiQC.  
- Align reads to the GRCh38 reference genome using `bwa-mem2`.  
- Sort and index BAM files and summarise each with `samtools flagstat`.

**Why it matters**

- High mapping rate and clean pairing give confidence that downstream variant calls are trustworthy.  
- This step acts as a filter: if the sample failed QC or had poor alignment, the pipeline would stop here rather than pushing weak data into the KRAS analysis.

Noteworthy QC observations for this dataset:

- Mapping rate is effectively 100 percent with more than 85 percent of reads properly paired.  
- Duplicates are negligible in this small target region.  
- These metrics are consistent with controlled, targeted sequencing data and support reliable variant calling.

---

### 3. KRAS exon variant extraction

Notebook: `03_kras_variant_extraction.ipynb`

**What happens**

- Use `samtools mpileup` or an equivalent routine to inspect each base across the KRAS exon on chromosome 12.  
- For every position and sample, compute:
  - total depth  
  - count of non reference bases  
  - variant allele fraction (VAF)

- Store the results in a structured table and a compact json dictionary keyed by sample.

**Why it matters**

- KRAS is a clinically relevant oncogene, and changes in its exon level VAF in ctDNA can reflect tumor burden or response to therapy.  
- By computing depth and VAF at base resolution, you can distinguish real, consistent signal from random sequencing noise.

Noteworthy data patterns seen here:

- Depth across the KRAS exon is typically around 70 to 80 reads per position.  
- VAF for the main alternate allele sits in the 0.55 to 0.65 range for most samples, which is consistent with a strong heterozygous signal.  
- One sample shows a slightly higher overall VAF, which could suggest higher ctDNA fraction or a difference in sample handling. A more detailed discussion of this is in `REPORTS.md`.

---

### 4. Visualisation

Notebook: `04_visualisations.ipynb`

**What happens**

- Build a combined dataframe of KRAS exon positions, depth, and VAF across all samples.  
- Plot:
  - VAF across genomic position for each sample on the same axis.  
  - Read depth across genomic position for each sample.  
  - Optional distribution views such as per sample VAF boxplots.

**Why it matters**

- A single figure that shows VAF across the exon for all samples makes the story very clear: whether there is a stable signal, whether there are hotspots, and whether one sample stands out.  
- Depth plots confirm that any apparent difference is not simply due to loss of coverage.

These figures are designed so they can be dropped directly into a slide deck or one pager for non technical stakeholders.

---

## Pipeline diagram

<p align="center">
  <img src="assets/pipeline_diagram.png" width="800"/>
</p>

---

## How to run

Clone the repository:

```bash
git clone <repo-url>
cd GTM_CTDNA_TAKEHOME
```

Create and activate the environment:

```bash
conda env create -f environment.yml
conda activate gtm_ctdna
```

Launch Jupyter Lab:

```bash
jupyter lab
```

Run the notebooks in order:

1. `01_metadata_and_patient_selection.ipynb`  
2. `02_qc_and_alignment.ipynb`  
3. `03_kras_variant_extraction.ipynb`  
4. `04_visualisations.ipynb`  

---

## Relationship to REPORTS.md

This README explains the pipeline, design choices, and high level observations.  
`REPORTS.md` is meant to read more like a short analysis note. It:

- Summarises the key KRAS findings.  
- Places the VAF and depth patterns in a clinical and study context.  
- Mentions follow up analyses that could be done with a richer dataset.

---

## Ideas and vision board for presentations and marketing material

If these results were used in a pitch deck or on a company website, the following elements would help communicate the story clearly:

1. Patient level KRAS story slide  
   - One slide showing a simple schematic of the patient, blood draw, ctDNA sequencing, and a zoom in on the KRAS exon with the observed VAF.  
   - A short caption such as:  
     "KRAS exon mutation detected at approximately 60 percent VAF in plasma ctDNA, with consistent signal across technical runs."

2. Pipeline overview graphic  
   - A clean horizontal pipeline figure mirroring the Mermaid chart above.  
   - Each stage has one short label: Select, Sequence, Align, Interpret.  
   - This helps non technical viewers see that the process is systematic and repeatable.

3. KRAS exon heatmap or line plot  
   - For example, a line plot of VAF by genomic position with one line per sample, similar to the plots in Notebook 04.  
   - For marketing material this would be restyled with clear colors, minimal gridlines, and short explanatory text directly on the figure.

4. Before vs after concept  
   - In a real study, you might compare VAF at baseline versus on treatment.  
   - The same plotting code could show a drop in KRAS VAF over time, which tells a strong treatment response story.  
   - For this take home, that concept can still be mentioned as an extension in `REPORTS.md`.

5. Small numeric callouts  
   - Simple numbers near the plots, such as:  
     - "Coverage across KRAS exon: about 70 to 80 reads per position"  
     - "KRAS alternate allele VAF: about 0.55 to 0.65 across samples"  
   - These help anchor the figures without overwhelming the reader.

