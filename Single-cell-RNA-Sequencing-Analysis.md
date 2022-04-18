Runs filtering, normalization, scaling, integration (optionally), and clustering for single or aggregated single-cell RNA-Seq datasets.

Step 1. Filters single-cell RNA-Seq datasets based on the common QC metrics.

 Raw                                              | Filtered
:------------------------------------------------:|:------------------------------------------------:
![Number of cells per dataset](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_cells_count.png) | ![Number of cells per dataset](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_cells_count.png)
![UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst.png) | ![UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_umi_dnst.png)
![Split by grouping condition UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst_spl_cnd.png) | ![Split by grouping condition UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst_spl_cnd.png)
![Genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst.png) | ![Genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst.png)
![Split by grouping condition genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst_spl_cnd.png) | ![Split by grouping condition genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst_spl_cnd.png)






Step 2. Integrates multiple single-cell RNA-Seq datasets, reduces dimensionality using PCA.

Step 3. Clusters single-cell RNA-Seq datasets, identifies gene markers.