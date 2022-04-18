**Used for filtering, normalization, scaling, integration (optionally), and clustering for single or aggregated single-cell Multiome ATAC and RNA-Seq datasets**

The main functional blocks of [sc-multiome-analyze-wf.cwl](https://github.com/Barski-lab/sc-seq-analysis/blob/e70b7fab45e4bd2abfb7dab2b8b1f79ce904ac69/workflows/sc-multiome-analyze-wf.cwl) workflow are shown below.
For detailed workflow structure refer to [CWL Viewer](https://w3id.org/cwl/view/git/e70b7fab45e4bd2abfb7dab2b8b1f79ce904ac69/workflows/sc-multiome-analyze-wf.cwl).

![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/readme/sc-multiome-analyze-wf-scheme.png)

--------

To reproduce the analysis of Multiome ATAC and RNA sequencing data described in the 
[WNN analysis of 10x Multiome, RNA + ATAC](https://satijalab.org/seurat/articles/weighted_nearest_neighbor_analysis.html#wnn-analysis-of-10x-multiome-rna-atac-1) vignette make sure you have [cwltool](https://github.com/common-workflow-language/cwltool), [Docker](https://www.docker.com/), `git`, `gzip` and `wget` tools installed. Then proceed to the following steps.

:heavy_exclamation_mark: _With the minimum required Docker configuration (4 CPU and 32GB of RAM) the approximate running time is up to 3.5 h._

1. Create a temporary folder and clone the current repository.
   ```bash
   mkdir sc_multiome
   cd sc_multiome
   git clone https://github.com/Barski-lab/sc-seq-analysis.git
   ```
2. Create a folder for input data. Download required input files using commands below.
   ```bash
   mkdir inputs
   cd inputs
   wget -O pbmc_granulocyte_sorted_10k_filtered_feature_bc_matrix.tar.gz https://cf.10xgenomics.com/samples/cell-arc/1.0.0/pbmc_granulocyte_sorted_10k/pbmc_granulocyte_sorted_10k_filtered_feature_bc_matrix.tar.gz
   wget -O pbmc_granulocyte_sorted_10k_atac_fragments.tsv.gz https://cf.10xgenomics.com/samples/cell-arc/1.0.0/pbmc_granulocyte_sorted_10k/pbmc_granulocyte_sorted_10k_atac_fragments.tsv.gz
   wget -O pbmc_granulocyte_sorted_10k_atac_fragments.tsv.gz.tbi https://cf.10xgenomics.com/samples/cell-arc/1.0.0/pbmc_granulocyte_sorted_10k/pbmc_granulocyte_sorted_10k_atac_fragments.tsv.gz.tbi
   wget -O gencode.v40.annotation.gtf.gz https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_40/gencode.v40.annotation.gtf.gz
   wget -O hg38-blacklist.v2.bed.gz https://raw.githubusercontent.com/Boyle-Lab/Blacklist/master/lists/hg38-blacklist.v2.bed.gz
   gzip -d hg38-blacklist.v2.bed.gz
   gzip -d gencode.v40.annotation.gtf.gz
   ```
4. Copy the job definition file into the `inputs` folder.
   ```bash
   cp ../sc-seq-analysis/jobs/sc-multiome-analyze-wf.yaml .
   ```
5. Create a folder for workflow outputs and execute `sc-multiome-analyze-wf.cwl` workflow with `sc-multiome-analyze-wf.yaml` job definition file.
   ```bash
   cd ..
   mkdir outputs
   cd outputs
   cwltool ../sc-seq-analysis/workflows/sc-multiome-analyze-wf.cwl ../inputs/sc-multiome-analyze-wf.yaml
   ```

**Expected outputs (some of the plots and files are omitted)**

Note, clustering results can be also evaluated interactively in [UCSC Cell Browser](https://cellbrowser.readthedocs.io/en/master/) using [RangeHTTPServer](https://pypi.org/project/rangehttpserver/) or any other simple HTTP server.
   ```bash
   cd html_data
   python3 -m RangeHTTPServer   # open http://localhost:8000/
   ```
Example of UCSC Cell Browser window.
|                   |                   |
|:-----------------:|:-----------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/ucsc_cellbrowser_1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/ucsc_cellbrowser_2.png) |

**Step 1.** QC metrics and the results of low-quality cells removal.

 Before low-quality cells removal                 | After low-quality cells removal
:------------------------------------------------:|:------------------------------------------------:
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_cells_count.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_cells_count.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_rna_umi_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_rna_umi_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_gene_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_gene_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_gene_umi_corr.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_gene_umi_corr.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_mito_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_mito_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_nvlt_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_nvlt_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_atac_umi_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_atac_umi_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_blck_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_blck_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_frgm_hist.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_frgm_hist.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_tss_nrch.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_tss_nrch.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_peak_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_peak_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_rna_atac_umi_corr.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_rna_atac_umi_corr.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_raw_qc_mtrcs_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_1_fltr_qc_mtrcs_dnst.png)

**Step 2.** Dimensionality reduction and evaluating confounding sources of variation for RNA assay.

|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_elbow.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_qc_dim_corr.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_umap.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_umap_qc_mtrcs.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_umap_spl_umi.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_umap_spl_gene.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_2_umap_spl_mito.png) ||

**Step 2.** Dimensionality reduction and evaluating confounding sources of variation for ATAC assay.

|                                |                                |                                |
|:------------------------------:|:------------------------------:|:------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_3_umap.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_3_umap_qc_mtrcs.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_3_qc_dim_corr.png)

**Step 3.** Cluster analysis of multimodal data, gene markers and differentially accessible peaks identification.
|                                |                                |
|:------------------------------:|:------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_umap_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_avg_res_0.5.png) |

|                             |                             |                             |
|:---------------------------:|:---------------------------:|:---------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_CD4.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_CD4.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_CD4.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_SELL.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_SELL.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_SELL.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_ITGA1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_ITGA1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_ITGA1.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_CD8A.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_CD8A.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_CD8A.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_FOXP3.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_FOXP3.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_FOXP3.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_per_cell_res_0.5_SPI1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_cvrg_res_0.5_SPI1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_multiome_analyze_wf/s_4_xpr_dnst_res_0.5_SPI1.png) |

Example of the table with identified gene markers (top 10 rows)

Example of the table with identified differentially accessible peaks (top 10 rows)