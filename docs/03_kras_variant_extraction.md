# 03\_kras\_variant\_extraction.ipynb

This notebook loads the aligned BAM files from `results/alignment/` for the CTC252 plasma
samples (baseline, timepoint 2, timepoint 3) and inspects every position across the KRAS
exon on chr12. A lightweight pileup routine looks at each base, counts the dominant
non-reference allele, and records depth, alt counts, and alt fraction even when no variant
is present.

## Outputs

- `results/variants/kras_variants.csv`: per-sample, per-position table with depth and VAF
- `results/kras_variants.json`: nested dict containing the same info, handy for plotting
- `results/figs/`:
  - `kras_exon_allele.png`: VAF line plot across the exon
  - `depth_kras.png`: depth line plot across the same region
  - `kras_g12_g13_scatter.png`: focused view on the G12/G13 codons
  - `vaf_heatmap.png`: quick visual to compare samples at a glance

## Key takeaway

Despite deep coverage (~1,000× to 3,000×), every position stays below ~0.4% VAF in plasma
at all timepoints, so CTC252's ctDNA remains KRAS wild-type, which supports eligibility for
anti-EGFR therapy and gives a solid negative baseline for follow-up monitoring.
