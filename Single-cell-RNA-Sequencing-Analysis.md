**Used for filtering, normalization, scaling, integration (optionally), and clustering for single or aggregated single-cell RNA-Seq datasets**

A brief description of the main functional blocks of [sc-rna-analyze-wf.cwl](https://github.com/Barski-lab/sc-seq-analysis/blob/e70b7fab45e4bd2abfb7dab2b8b1f79ce904ac69/workflows/sc-rna-analyze-wf.cwl) workflow is shown on the scheme below.
For detailed workflow structure refer to [CWL Viewer](https://w3id.org/cwl/view/git/e70b7fab45e4bd2abfb7dab2b8b1f79ce904ac69/workflows/sc-rna-analyze-wf.cwl).


![scRNA-Seq scheme](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/readme/sc-rna-analyze-wf-scheme.png)









To reproduce the analysis of single RNA sequencing data described in the 
[Surumbayeva, Kotliar et al., 2021](https://doi.org/10.1016/j.xpro.2021.100989) paper follow these steps.



Runs filtering, normalization, scaling, integration (optionally), and clustering for single or aggregated single-cell RNA-Seq datasets.

Step 1. Filters single-cell RNA-Seq datasets based on the common QC metrics.

 Raw                                              | Filtered
:------------------------------------------------:|:------------------------------------------------:
![Number of cells per dataset](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_cells_count.png) | ![Number of cells per dataset](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_cells_count.png)
![UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst.png) | ![UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_umi_dnst.png)
![Split by grouping condition UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst_spl_cnd.png) | ![Split by grouping condition UMI per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst_spl_cnd.png)
![Genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst.png) | ![Genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst.png)
![Split by grouping condition genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst_spl_cnd.png) | ![Split by grouping condition genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst_spl_cnd.png)
![Genes vs UMI per cell correlation](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_umi_corr.png) | ![Genes vs UMI per cell correlation](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_umi_corr.png)
![Percentage of transcripts mapped to mitochondrial genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_mito_dnst.png) | ![Percentage of transcripts mapped to mitochondrial genes per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_mito_dnst.png)
![Novelty score per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_nvlt_dnst.png) | ![Novelty score per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_nvlt_dnst.png)
![Split by grouping condition the novelty score per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_nvlt_dnst_spl_cnd.png) | ![Split by grouping condition the novelty score per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_nvlt_dnst_spl_cnd.png)
![QC metrics per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_qc_mtrcs_dnst.png) | ![QC metrics per cell density](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_qc_mtrcs_dnst.png)

Step 2. Integrates multiple single-cell RNA-Seq datasets, reduces dimensionality using PCA.

![Elbow plot (from cells PCA)](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_elbow.png)
![Correlation plots between QC metrics and cells PCA components](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_qc_dim_corr.png)
![QC metrics on cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_qc_mtrcs.png)
![Split by the genes per cell counts cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_gene.png)
![Grouped by condition split by the genes per cell counts cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_gene.png)
![Split by the UMI per cell counts cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_umi.png)
![Grouped by condition split by the UMI per cell counts cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_umi.png)
![Split by the percentage of transcripts mapped to mitochondrial genes cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_mito.png)
![Grouped by condition split by the percentage of transcripts mapped to mitochondrial genes cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_mito.png)

Step 3. Clusters single-cell RNA-Seq datasets, identifies gene markers.
|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![Clustered cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_res_0.5.png) | ![Silhouette scores. Downsampled to max 500 cells per cluster](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_slh_res_0.5.png) |
| ![Grouped by cluster split by dataset cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_clst_spl_idnt_res_0.5.png) | ![Grouped by dataset split by cluster cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_idnt_spl_clst_res_0.5.png) |

![Split by grouping condition clustered cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_spl_cnd_res_0.5.png)

|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![Grouped by cluster split by condition cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_clst_spl_cnd_res_0.5.png) | ![Grouped by condition split by cluster cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_cnd_spl_clst_res_0.5.png) |

![Split by cell cycle phase clustered cells UMAP](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_spl_ph_res_0.5.png)

|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![Grouped by cell cycle phase split by dataset cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_ph_spl_idnt_res_0.5.png) | ![Grouped by cell cycle phase split by cluster cells composition plot. Downsampled](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_ph_spl_clst_res_0.5.png) |


![Log normalized scaled average gene expression per cluster](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_avg_res_0.5.png)

|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Clec3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Clec3b.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Il6.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Il6.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Lgals7.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Lgals7.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Pdgfra.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Pdgfra.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Vim.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Vim.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Tgfb1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Tgfb1.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Ptprc.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Ptprc.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Epcam.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Epcam.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Cldn4.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Cldn4.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Krt7.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Krt7.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Sox9.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Sox9.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Cdh1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Cdh1.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Upk3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Upk3b.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Mki67.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Mki67.png) |