# 04\_visualisations.ipynb

The final notebook reads the `results/variants/kras_variants.csv` table generated in the
previous step and packages everything into presentation-ready visuals.

## Figures saved to `results/figs/`

- `kras_exon_allele.png`: VAF line plot per sample across the exon (all lines hugging zero,
  highlighting the KRAS-negative story)
- `depth_kras.png`: depth line plot confirming consistent coverage
- `vaf_distribution.png`: per-sample boxplot showing the tight VAF spread
- `vaf_heatmap.png`: optional heatmap for a slide-ready overview
- `kras_g12_g13_scatter.png`: zoomed scatter on the canonical codons 12/13

These figures line up with the "vision board" ideas in the README/REPORT, so it's easy to
drop them into a marketing deck or a clinical summary without rerunning code.
