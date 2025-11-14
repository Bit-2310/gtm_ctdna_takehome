# 02_qc_and_alignment_summary.md

## Quality Check Summary

I ran FastQC on all raw FASTQ files and reviewed the combined MultiQC report. The data quality is stable across samples, and the read length profiles match expectations for this dataset. Adapter content is low and the per-base quality scores remain high across all reads, so no trimming steps were needed.

The MultiQC report is included in the repository for reference:

`notebooks/results/qc/multiqc_report.html`

The QC assessment confirmed that the dataset is clean and ready for alignment.

---

## Alignment Summary

I aligned all samples to the Broad hg38 reference genome (Homo_sapiens_assembly38). After building the BWA index, each sample aligned smoothly and produced high-quality BAM files.

Here is a summary of key alignment metrics:

| Sample        | Total Reads | Mapped (%) | Properly Paired (%) | Singletons (%) |
|---------------|-------------|------------|----------------------|----------------|
| SRR13974027   | 33.38 M     | 100.00     | 85.62               | 0.00           |
| SRR13974026   | 18.29 M     | 100.00     | 94.67               | 0.00           |
| SRR13974025   | 18.45 M     | 100.00     | 91.19               | 0.00           |
| SRR13973902   | 1.68 M      | 100.00     | 98.55               | 0.00           |

All samples show:

- 100 percent mapped reads  
- High properly paired percentages  
- Near-zero singleton rates  

These metrics confirm that the alignment results are strong and suitable for downstream variant analysis.

---

## Visual Summary

I generated quick visual summaries in the notebook to show:

- Properly paired read percentages across samples  
- Mapping rates across samples  

These visuals make it easy to compare alignment performance between runs.

---

## Overall Notes

QC and alignment are now complete. The data quality is strong, mapping is consistent across all samples, and the BAM files are ready for the next steps such as duplicate marking and base recalibration.

---

