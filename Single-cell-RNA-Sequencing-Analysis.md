Runs filtering, normalization, scaling, integration (optionally), and clustering for single or aggregated single-cell RNA-Seq datasets.

Step 1. Filters single-cell RNA-Seq datasets based on the common QC metrics.

 Raw                       | Filtered
:-------------------------:|:-------------------------:
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_cells_count.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_cells_count.png)





Step 2. Integrates multiple single-cell RNA-Seq datasets, reduces dimensionality using PCA.

Step 3. Clusters single-cell RNA-Seq datasets, identifies gene markers.