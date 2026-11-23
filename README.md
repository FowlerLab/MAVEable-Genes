# MAVEable-Genes

This repository contains the files and a Jupyter notebook required to filter ClinVar entries by gene attributes. The output is a dataframe and plots that reveal the number of missense VUS in genes that are essential to HAP1 cells, T cells and B cells, encode secreted proteins, encode cytoplasmic proteins, encode nuclear proteins, where they localize and if pathogenic varaints are associated with misslocalization, if they are toxic when exogenously expressed, and if they are known to exist in complex with other proteins.

## Running the pipeline

1. Download the ClinVar file: navigate to the FTP site (https://ftp.ncbi.nlm.nih.gov/pub/clinvar/) > tab_delimited/archive/variant_summary_***date***.txt.gz
2. Download the GenCC submissions export (https://search.thegencc.org/download) and save it as `gencc-submissions_YYYYMMDD.csv`.
3. Run `ClinVar_wrangle_uniprot_gencc_merge.ipynb` top to bottom. It uses the most recent dated ClinVar and GenCC files in the directory and writes a single output, **`MAVEable.csv`** (one row per gene, including the `location_feasible` column), plus `vus_collectors_curve_cellular_localization.png`.

All other required files are available for download here.

Downstream notebooks read `MAVEable.csv`:
- `20261123_gencc_seven_genes_CZI.ipynb` — GenCC Moderate+ gene list, the seven-gene no-filter pull, and the CZI broad-scan list (`unique_gencc-submissions_<date>.csv`, `MAVEable_seven_genes_<date>.csv`, `Broad_scan_list_<date>.csv`). Run it after the main notebook.
- `20261006_element_marker_genes.ipynb` — top-100 genes for the Element imaging marker panels
- `instance_order.ipynb` — MANE coding sequences and variant ORFs (`MAVEable_sequences.csv`)
