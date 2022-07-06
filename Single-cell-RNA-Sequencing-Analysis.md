**Used for filtering, normalization, scaling, integration (optionally), and clustering of single or aggregated single-cell RNA-Seq datasets**

The main functional blocks of [sc-rna-analyze-wf.cwl](https://github.com/Barski-lab/sc-seq-analysis/blob/e70b7fab45e4bd2abfb7dab2b8b1f79ce904ac69/workflows/sc-rna-analyze-wf.cwl) workflow are shown below.
For a detailed workflow structure refer to [CWL Viewer](https://w3id.org/cwl/view/git/d82c558f4bf32d41fdae0251c48baf8cef7de32e/workflows/sc-rna-analyze-wf.cwl).

![scRNA-Seq scheme](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/readme/sc-rna-analyze-wf-scheme.png)

--------

In this example we will run the analysis of Single-cell RNA sequencing data described in the 
[Surumbayeva, Kotliar et al. (2021)](https://www.sciencedirect.com/science/article/pii/S266616672100695X) paper. First, make sure you have [cwltool](https://github.com/common-workflow-language/cwltool), [Docker](https://www.docker.com/), `git` and `wget` tools installed, then proceed to the steps below.

:heavy_exclamation_mark: _With the minimum required Docker configuration (4 CPU and 20GB of RAM) the approximate running time is up to 1 h._

1. Create a temporary folder and clone the current repository.
   ```bash
   mkdir sc_rna
   cd sc_rna
   git clone https://github.com/Barski-lab/sc-seq-analysis.git
   ```
2. Create a folder for input data. Download required input files from the [Figshare](https://doi.org/10.6084/m9.figshare.19603294) either using a web browser or commands below.
   ```bash
   mkdir inputs
   cd inputs
   wget -O filtered_feature_bc_matrix.tar.gz https://figshare.com/ndownloader/files/34819513
   wget -O aggregation.csv https://figshare.com/ndownloader/files/34819516
   wget -O condition.csv https://figshare.com/ndownloader/files/34819519
   wget -O mouse_cell_cycle_genes.csv https://figshare.com/ndownloader/files/34822054
   ```
4. Copy the job definition file into the `inputs` folder.
   ```bash
   cp ../sc-seq-analysis/jobs/sc-rna-analyze-wf.yaml .
   ```
5. Create a folder for workflow outputs and execute `sc-rna-analyze-wf.cwl` workflow with `sc-rna-analyze-wf.yaml` job definition file.
   ```bash
   cd ..
   mkdir outputs
   cd outputs
   cwltool ../sc-seq-analysis/workflows/sc-rna-analyze-wf.cwl ../inputs/sc-rna-analyze-wf.yaml
   ```

**Expected outputs (some of the plots and files are omitted)**

Note, as we constantly improve our tools and update Dockerfile frequently, your outputs can be slightly different from the plots below. In order to reproduce exactly the same results, switch to [4819746](https://github.com/Barski-lab/sc-seq-analysis/tree/4819746985c11bdfca0c6e7163e1f3facdad7ee0) commit.

Clustering results can be also evaluated interactively in [UCSC Cell Browser](https://cellbrowser.readthedocs.io/en/master/) using [RangeHTTPServer](https://pypi.org/project/rangehttpserver/) or any other simple HTTP server.

   ```bash
   cd html_data
   python3 -m RangeHTTPServer   # open http://localhost:8000/
   ```
Example of UCSC Cell Browser window.
|                   |                   |
|:-----------------:|:-----------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/ucsc_cellbrowser_1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/ucsc_cellbrowser_2.png) |

**Step 1.** QC metrics and the results of low-quality cells removal.

 Before low-quality cells removal                 | After low-quality cells removal
:------------------------------------------------:|:------------------------------------------------:
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_cells_count.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_cells_count.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_umi_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_umi_dnst_spl_cnd.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_umi_dnst_spl_cnd.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_dnst_spl_cnd.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_dnst_spl_cnd.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_gene_umi_corr.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_gene_umi_corr.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_mito_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_mito_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_nvlt_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_nvlt_dnst.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_nvlt_dnst_spl_cnd.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_nvlt_dnst_spl_cnd.png)
![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_raw_qc_mtrcs_dnst.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_1_fltr_qc_mtrcs_dnst.png)

**Step 2.** Dimensionality reduction and evaluating confounding sources of variation.

|                                                  |                                                  |
|:------------------------------------------------:|:------------------------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_elbow.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_qc_dim_corr.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_qc_mtrcs.png) ||
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_umi.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_umi.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_gene.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_gene.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_spl_mito.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_2_umap_gr_cnd_spl_mito.png) |

**Step 3.** Cluster analysis and gene markers identification.
|                                        |                                        |                                        |
|:--------------------------------------:|:--------------------------------------:|:--------------------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_clst_spl_idnt_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_idnt_spl_clst_res_0.5.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_spl_cnd_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_clst_spl_cnd_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_cnd_spl_clst_res_0.5.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_umap_spl_ph_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_ph_spl_idnt_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_cmp_gr_ph_spl_clst_res_0.5.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_slh_res_0.5.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_avg_res_0.5.png) ||

|                             |                             |                             |                             |                         
|:---------------------------:|:---------------------------:|:---------------------------:|:---------------------------:|
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Clec3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Clec3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Il6.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Il6.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Lgals7.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Lgals7.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Pdgfra.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Pdgfra.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Vim.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Vim.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Tgfb1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Tgfb1.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Ptprc.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Ptprc.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Epcam.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Epcam.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Cldn4.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Cldn4.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Krt7.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Krt7.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Sox9.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Sox9.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Cdh1.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Cdh1.png) |
| ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Upk3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Upk3b.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_per_cell_res_0.5_Mki67.png) | ![](https://github.com/michael-kotliar/sc-seq-analysis-wiki-data/raw/main/sc_rna_analyze_wf/s_3_xpr_dnst_res_0.5_Mki67.png) |

Example of the table with identified gene markers (top 10 rows)

| resolution | cluster | feature | p\_val | avg\_log2FC | pct.1 | pct.2 | p\_val\_adj |
| ---------- | ------- | ------- | ------ | ----------- | ----- | ----- | ----------- |
| 0.5        | 0       | Dpt     | 0      | 3.06828808  | 0.941 | 0.176 | 0           |
| 0.5        | 0       | Col3a1  | 0      | 2.57320598  | 0.998 | 0.814 | 0           |
| 0.5        | 0       | Lum     | 0      | 2.48541392  | 0.951 | 0.318 | 0           |
| 0.5        | 0       | C4b     | 0      | 2.44687844  | 0.962 | 0.444 | 0           |
| 0.5        | 0       | Fbn1    | 0      | 2.42990848  | 0.978 | 0.524 | 0           |
| 0.5        | 0       | Clec3b  | 0      | 2.4144368   | 0.767 | 0.134 | 0           |
| 0.5        | 0       | Col14a1 | 0      | 2.39398771  | 0.897 | 0.167 | 0           |
| 0.5        | 0       | Sfrp1   | 0      | 2.37871487  | 0.852 | 0.304 | 0           |
| 0.5        | 0       | Gsn     | 0      | 2.37083093  | 0.946 | 0.602 | 0           |
