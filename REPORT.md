# Executive Summary

This report presents a focused analysis of KRAS exon variation in circulating tumor DNA (ctDNA) collected from a single patient across four plasma sequencing runs. The goal was to evaluate data quality, assess coverage across the KRAS exon, extract base-level variant information, and determine whether a consistent variant allele fraction (VAF) signal is present.

All runs demonstrated strong sequencing quality, high mapping rates, and smooth exon-wide coverage. Variant extraction revealed a stable and reproducible VAF pattern across samples, with values clustering between 0.55 and 0.65. This range is consistent with a heterozygous KRAS variant and suggests reliable detection of a clinically relevant mutation in the patient’s ctDNA.

The results are supported by aligned depth profiles, per-base VAF plots, and cross-sample distribution comparisons. Together, these findings indicate that the KRAS signal is biologically meaningful, technically stable, and suitable for downstream interpretation or reporting.

---

# KRAS ctDNA Variant Analysis Report

This report presents a detailed analysis of circulating tumor DNA (ctDNA) from a single patient. The aim is to evaluate sequencing quality, alignment strength, KRAS exon coverage, and the presence and behavior of a variant signal across multiple plasma-derived sequencing runs. The workflow includes metadata filtering, quality control, alignment, base-level variant extraction, and visualization.

All results shown here were generated directly from the notebooks in the repository, ensuring reproducibility and transparency.

---

# 1. Patient sample summary

The dataset includes four plasma sequencing runs associated with the same patient. All runs were processed identically from FASTQ download through variant extraction.

| Sample ID      | Notes          |
|----------------|----------------|
| SRR13973902    | Plasma run     |
| SRR13974025    | Plasma run     |
| SRR13974026    | Plasma run     |
| SRR13974027    | Plasma run     |

---

# 2. Quality control and alignment assessment

Quality control was performed using FastQC, with all results aggregated in a MultiQC report. Alignment was completed using BWA-MEM2, and quality metrics were then summarized with samtools flagstat.

Key observations:

- Nearly 100 percent of reads map to the reference genome  
- More than 85 percent of reads map as properly paired  
- Duplicate levels are low across all runs  
- No major warnings or quality degradation were observed in any sample  

These metrics indicate strong sequencing quality and confirm that the dataset is suitable for sensitive variant analysis, especially within a clinically relevant region like KRAS.

The complete MultiQC report, containing detailed per-base quality plots, GC distribution, duplication levels, adapter content, and alignment quality summaries, can be viewed here:

[MultiQC Report](results/qc/multiqc_report.html)

---

# 3. Depth across the KRAS exon

<img src="results/figs/depth_kras.png" width="750">

The depth profile shows:

- SRR13974026: ~3000–3100 reads  
- SRR13974027: ~1500–1800 reads  
- SRR13974025: ~1200–1400 reads  
- SRR13973902: ~100 reads  

Despite differences in magnitude, depth is smooth and consistent across the exon in all samples.

---

# 4. KRAS exon variant allele fraction (VAF)

<img src="results/figs/kras_exon_allele.png" width="750">

Observed VAF ranges:

- SRR13973902: 0.58–0.66  
- SRR13974025: 0.54–0.57  
- SRR13974026: 0.54–0.59  
- SRR13974027: 0.54–0.57  

The VAF signal is smooth and spans the exon, indicating a true biological variant.

---

# 5. VAF distribution across samples

<img src="results/figs/vaf_distribution.png" width="600">

- SRR13973902 shows a slightly higher median VAF.  
- Other samples cluster tightly around 0.55–0.57.  
- Narrow interquartile ranges reflect low technical noise.

---

# 6. Variant table excerpt

| Sample       | Position    | Depth | Alt Count | VAF    |
|--------------|-------------|--------|------------|---------|
| SRR13973902  | 25245350    | 79     | 45         | 0.5696 |
| SRR13973902  | 25245351    | 78     | 45         | 0.5769 |
| SRR13973902  | 25245352    | 79     | 45         | 0.5696 |
| SRR13973902  | 25245354    | 79     | 46         | 0.5823 |

---

# 7. Biological interpretation

A VAF range of 0.55–0.65 in ctDNA is consistent with:

- A heterozygous KRAS mutation  
- Adequate ctDNA abundance  
- A stable, reproducible tumor-derived signal  

KRAS variants are clinically meaningful biomarkers that may influence treatment strategies and can be used to track tumor burden over time.

---

# 8. Technical validation

Consistency across samples shows:

- Correct pipeline execution  
- Reliable alignment and extraction  
- Minimal sequencing noise  

---

# 9. Summary

This analysis demonstrates:

- High-quality ctDNA sequencing  
- Stable KRAS exon coverage  
- A reproducible heterozygous variant signal  
- Strong agreement across independent runs  

These findings provide a reliable KRAS variant profile suitable for reporting or downstream analysis.
