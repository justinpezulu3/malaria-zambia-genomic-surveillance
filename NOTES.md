Project started 2026-12-25
# Project notes (paused 2026-12-27)

## Findings so far
- MalariaGEN Pf8 has 33,325 samples but zero from Zambia. Neighbours present:
  DR Congo 1,549; Mozambique 1,348; Tanzania 1,144; Malawi 681.
- Zambian 2018 Malaria Indicator Survey genomes are in NCBI SRA,
  BioProject PRJNA932927. ENA lists 325 runs, each roughly 6 to 14 GB
  (paired FASTQ). Too large for a phone; would need a laptop with plenty of
  disk or cloud compute.
- Zenodo record 10.5281/zenodo.10891196 holds Pf_wgs_Zambia.zip (803 MB).
  Contents not yet inspected; it may hold processed Zambian data.

## Next steps when resuming on the laptop
1. Download and list the Zenodo zip (unzip -l) before extracting.
2. If it has per-sample variants or genotypes, analyse Zambia directly.
3. Otherwise compare published Zambian marker figures with the Pf8
   neighbours, clearly labelled as not Zambia.
4. Update the README to match.
