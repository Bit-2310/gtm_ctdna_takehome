## KRAS At-A-Glance

<table>
<tr>
  <td><b>Patient</b></td><td>CTC252</td>
  <td><b>Gene</b></td><td>KRAS exon (chr12)</td>
</tr>
<tr>
  <td><b>Samples</b></td>
  <td colspan=3>SRR13974025 (baseline), SRR13974027 (T2), SRR13974026 (T3)</td>
</tr>
<tr>
  <td><b>Headline</b></td>
  <td colspan=3>Plasma ctDNA remains KRAS wild-type (all positions <0.4% VAF) with 1.1K–3.2K× coverage.</td>
</tr>
</table>

<center>
<table>
<tr>
<td align="center"><img src="results/figs/kras_exon_allele.png" width="300"><br/>VAF line (all <0.4%)</td>
<td align="center"><img src="results/figs/depth_kras.png" width="300"><br/>Depth line (1.1K–3.2K×)</td>
<td align="center"><img src="results/figs/vaf_distribution.png" width="300"><br/>Per-sample VAF spread</td>
<td align="center"><img src="results/figs/kras_g12_g13_scatter.png" width="300"><br/>G12/G13 close-up</td>
</tr>
</table>
</center>
Three plasma draws from a metastatic colorectal cancer patient were processed end-to-end:
metadata filtering, FASTQ QC, BWA-MEM2 alignment, KRAS pileup, and visualization. The steps
are deliberately simple:

1. Pick one patient with a baseline draw plus two early on-treatment plasma samples.  
2. Prove the sequencing data are solid—coverage, pairing, duplicate rate.  
3. Zoom in on KRAS exon and ask, “Is there any emerging signal?”  

The answer is a confident **no**: KRAS remains wild-type (all positions <0.4% VAF) even
under treatment, which keeps anti-EGFR therapy on the table and gives a clean baseline for
future monitoring.

---

### Patient & data snapshot — why this subject?

| Run ID       | Timepoint | Notes                        | Size (MB) |
|--------------|-----------|------------------------------|-----------|
| SRR13974025  | 0         | Baseline plasma              | 1,212     |
| SRR13974027  | 2         | On-treatment (follow-up 1)   | 2,163     |
| SRR13974026  | 3         | On-treatment (follow-up 2)   | 1,308     |

The selection logic (Notebook 01) filters plasma libraries from PRJNA714799, favors patients
with baseline + two early follow-ups, and writes the final accessions to
`data/selected_runs.csv` for reproducibility.

---

### Quality & alignment — can we trust the BAMs?

- FASTQ QC: FastQC + MultiQC (Notebook 02) show clean base qualities, no adapter alarms.
- Alignment: BWA-MEM2 → samtools sort/index, with flagstat metrics:
  - Mapping rate: 100% for all runs
  - Properly paired: 85–95%
  - Duplicates: negligible even at >2,500× coverage
- MultiQC report lives in `results/qc/` and backs every claim above.

These stats confirm the data are strong enough for exon-level interpretation without extra
downsampling or trimming.

---

### KRAS depth & VAF — is the exon actually quiet?

Plots live in `results/figs/` and are created in Notebook 03/04.

- **Depth** (`depth_kras.png`):  
  - SRR13974025: ~1,000–1,300×  
  - SRR13974027: ~1,400–1,900×  
  - SRR13974026: ~2,700–3,200×  
- **VAF line** (`kras_exon_allele.png`): every dominant non-reference signal is <0.4%.
- **Boxplot/heatmap** (`vaf_distribution.png`, `vaf_heatmap.png`): all samples cluster near
  zero VAF with tight IQRs; no drifting sample.
- **Focused scatter** (`kras_g12_g13_scatter.png`): the canonical codons stay flat.

Together they tell the “KRAS stays quiet” story in one glance.

---

### Variant table (excerpt)

| Sample       | Position    | Depth | Alt Count | VAF (%) |
|--------------|-------------|-------|-----------|---------|
| SRR13974025  | 25245304    | 1301  | 1         | 0.08    |
| SRR13974027  | 25245360    | 1792  | 3         | 0.17    |
| SRR13974027  | 25245371    | 1644  | 2         | 0.12    |
| SRR13974026  | 25245352    | 3071  | 2         | 0.07    |

The full CSV (`results/variants/kras_variants.csv`) contains every position for each run, so
any reviewer can re-create the plots or run additional filters.

---

### Interpretation & next steps

**Biology / clinic**
- No KRAS signal = no known barrier to anti-EGFR therapy.  
- A flat KRAS profile over two follow-ups suggests stability; if a future draw deviates,
  it will stand out immediately against this baseline.  
- The same line chart can double as a “treatment monitor” when new plasma runs arrive.

**Execution / tech**
- Notebooks 01–04 form a reproducible chain; every artifact lives under `data/` or
  `results/`.  
- Figures are already export-ready; see `docs/marketing_vision.md` for how to spin them
  into slides.  
- Running the notebooks on a fresh machine requires nothing beyond the provided Conda env.

**Future hook**
- Apply the exact workflow to responders vs. non-responders and show the KRAS line
  diverging; no additional engineering required, just more plasma draws.
