# QC & Alignment Notes

After locking the runs in `data/selected_runs.csv`, `notebooks/02_qc_and_alignment.ipynb` handles download → QC → alignment for SRR13974025/27/26 (patient CTC252). FastQC is run per FASTQ and aggregated with MultiQC (`results/qc/multiqc_report.html`) for inspection.

## Key metrics (samtools flagstat)

| Run         | Properly paired | Mapped | Notes |
|-------------|-----------------|--------|-------|
| SRR13974025 | 91.2%           | 100%   | Baseline plasma, ~1.2K Mb FASTQ |
| SRR13974027 | 85.6%           | 100%   | On-treatment timepoint 2, ~2.1K Mb |
| SRR13974026 | 94.7%           | 100%   | On-treatment timepoint 3, ~1.3K Mb |

- All runs show negligible duplicates and no adapter/quality warnings in MultiQC.
- Coverage is uniform across KRAS (>1,000× depth at every base), so no trimming or downsampling was necessary.
- Sorted/indexed BAMs live in `results/alignment/` and serve as the input for the KRAS pileup notebook.

These notes should match the observations in README and REPORT, so anyone cloning the repo can connect the QC summary to the exact shell outputs used for plotting.
