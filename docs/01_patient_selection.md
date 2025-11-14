# Patient Selection Summary

To choose a patient for downstream analysis, I reviewed the metadata for all samples in the study and focused on patients with multiple plasma timepoints, consistent file sizes, and adequate sequencing depth. My goal was to work with a patient who had a clear baseline sample and at least two early follow-up samples so I could track changes in ctDNA over time.

I filtered patients based on the following criteria:

- A baseline sample at timepoint 0.
- At least one, preferably two, early follow-up timepoints.
- Reasonable variation in file sizes across samples, since extreme differences can indicate technical issues.
- A small number of total samples per patient to keep the analysis focused and manageable.
- Adequate depth across all timepoints, since low coverage makes variant tracking less reliable.

After applying these checks, several patients remained viable. I compared them based on timepoint structure and overall depth. CTC252 stood out because the patient has three clean and well-spaced timepoints (0, 2, and 3). This layout provides a strong baseline and two early snapshots that make longitudinal interpretation more meaningful. The sample sizes and depth are also consistent across runs, which helps with stable variant detection.

Based on this balance of timepoint structure, depth, and overall data quality, I selected CTC252 for downstream analysis.
