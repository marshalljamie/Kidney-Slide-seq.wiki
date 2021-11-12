# Welcome to the Kidney-Slide-seq wiki!


## Here is a description of each file:

1. Example_Segmentation_and_quantification_pipeline.cpproj- this is code for HCR segmentation and quantification analysis from Haiqi Chen <haiqi@broadinstitute.org>.

### Cell type classification
2. seurat_transfer_celltype_labels.R - Seurat label transfer method for cell type classification
3. NMFreg.py - NMFreg cell type classification method

### Spatial segmentation
4. spatial_outlier_identification.ipynb - removes beads outside of array area
5. medulla_cortex_separator.py - widget to hand-draw boundary between medulla and cortex and separate cells between regions

### Cell type curation
6. KNN_filtration.py - helper functions for KNN filtration method
7. cell_type_curation.ipynb - sample pipeline for KNN filtration and processing of cell types
8. CDIC_curation.ipynb - pipeline for CD-IC curation (special handling in order to maintain those nearby CD-PC tubules)
9. add_cells_to_gloms.py - adds glomerular cell types to podocyte-defined glomerular areas
10. partition_structure.py - Kmeans-based structure partitioner for CD-PC and DCT

### Cell type-level analyses
11. Trem2_nn_analysis.py - computes Trem2/Lyve1+ macrophage cell type neighbor frequencies
12. generalized_celltype_neighbor_analysis.ipynb - computes cell type neighbor frequencies with any specified cell type/section
13. celltype_neighbor_statistics - computes statistics comparing neighbor frequencies between specified groups
14. glom_gc_distances.py - computes distances between GC and glomerular structure centers
15. cell_type_pct_analysis.py - computes cell type percentages in medulla/cortex regions of arrays

### Transcriptomic preprocessing
16. seurat_preprocessing.R - creates Seurat objects for each array with raw and normalized gene expression data
17. find_batch_markers.R - finds batch DE genes
18. sctransform_for_clustering.R - sctransform of all consistently variable genes across disease and healthy arrays
19. sctransform_upr_genes.R - sctransform of UPR genes in WT and UMOD-KI arrays
20. agg_struct_cts.py - averages gene expression profiles of cell type structures

### Transcriptomic analyses
20. disease_state_clustering_de.py - clustering and DE analysis of disease vs. healthy cell types
21. upr_pathway_de_analysis.py - clustering and DE analysis of UPR genes
