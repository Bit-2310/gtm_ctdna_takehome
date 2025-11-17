# Patient Selection Summary

The workflow starts in `notebooks/01_metadata_and_patient_selection.ipynb`, which downloads the entire PRJNA714799 `runinfo.csv` and filters only the plasma libraries. To keep the rest of the pipeline deterministic, the notebook now persists the final patient/Run list to `data/selected_runs.csv`, and every later notebook loads from that file.

## Filtering criteria

1. **Baseline plus follow-ups** – Require a timepoint 0 ctDNA draw and at least two early follow-up samples (timepoints ≤4) for longitudinal context.
2. **Depth robustness** – Enforce minimum FASTQ size ≥800 MB and strong mean size across a patient’s samples so that KRAS coverage remains high.
3. **Follow-up timing** – Favor short intervals between draws to align with the “pre- and during/post treatment” prompt.

## Final selection

Patient **CTC252** best meets the criteria. The stored table (also shown in the README) contains:

| SampleName | Run         | Timepoint | Size (MB) |
|------------|-------------|-----------|-----------|
| CTC252     | SRR13974025 | 0         | 1,212     |
| CTC252-2   | SRR13974027 | 2         | 2,163     |
| CTC252-3   | SRR13974026 | 3         | 1,308     |

Those three ctDNA accessions feed the QC, alignment, variant extraction, and visualization notebooks, keeping the analysis transparent and reproducible.
