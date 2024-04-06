**Date:** Saturday 06 April, 2024
# 1.0 Goal
1. To conduct GSEA pre-ranked analysis on a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores)

**Estimated Time:** 1 hour
**Time Taken:** 2.5 hours

# 2.0 Tasks Completed / Procedure
1. New docker image with GSEA was downloaded and loaded using : `docker run -e PASSWORD=changeit  -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/em_base_image` 
2. Running the BaderLab Docker image, relevant libraries - RCurl was installed, the GSEA jar path was set. Other relevant parameters including working directory and output directory were set. 
3. The relevant rank files and gmt files were downloaded. These were as follows: `[MesenvsImmuno_RNASeq_ranks.rnk](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)` and `[https://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt](Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt)` respectively. 
4. GSEA was run using the following parameters: 
    - mesenchymal and immunoreactive ovarian cancer rank file
    - BaderLab Geneset collection from March 1, 2023 containing GO biological process, no IEA and pathways.
    - maximum geneset size of 200 
    - minimum geneset size of 15 
    - gene set permutation of 1000

# 3.0 Answers to Questions:
1. Explain the reasons for using each of the above parameters. 
    - The parameters for this run of GSEA mainly involved setting the maximum and minimum geneset sizes at 200 and 15 respectively. This was set using the options `set_max` and `set_min` which set the maximum and minimum sizes of individual gene sets. These parameters were set to ensure that gene sets are not too large or not too small. Datasets are are too large may result in inaccurate normalization and small gene sets may result in inflated scorings - generating false significant results. 

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
What is its pvalue, ES, NES and FDR associated with it.
How many genes in its leading edge?
What is the top gene associated with this geneset. 

- The top gene set returned for the Mesenchymal subtype was HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION with the following properties 
    - p-value: 0.0
    - ES:  0.865
    - NES:  2.54
    - FDR:  0.0
    - number of genes in leading edge: 82 genes in the leading edge
    - top gene associated with this gene set: FBN1 with rank 4 in Gene list, rank metric score of 32.400 and a running ES of 0.0232

- The top gene set returned for the Immunoreactive subtype was HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE with the following properties: 
    - p-value: 0.0
    - ES: -0.8557666  
    - NES: -2.903968
    - FDR: 0.0
    - number of genes in leading edge: 58 genes
    - top gene associated with this gene set: GBP4 with rank 15192 in the genes list, a rank metric score of -17.967 and a running ES of 0.0001

## Notes: 

- **Enrichment score values** - the degree to which a gene set is overrepresented at the top or bottom of a ranked list of genes Positive values represent a gene set enrichment at the top of the ranked list and a negative ES value indicates gene set enrichment at the bottom of the ranked list.

- **leading edge subset** - the members of the gene set that contributes the most to the ES. 
    - in positive ES - members that appear before the peak score in the ranked list
    - in negative ES - members that appear after the peak score

- **top genes**  - the genes with the largest normalised enrichment scores

# 3.0 Reflection
I realised that I am taking too long with assignments due to not really understanding the concepts that well or my need to grasp the tiny details of a topic. I think that is one con resulting in my slow pace but one benefit is that I am now able to better understand the topics a lot more.

# 4.0 Resources Used
Isserlin, R. (n.d.). Chapter 5 Run GSEA from within R | Translate gmt file from human to another species. In risserlin.github.io. Retrieved April 6, 2024, from https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html

GSEA User Guide. (n.d.). Www.gsea-Msigdb.org. Retrieved April 6, 2024, from https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html#:~:text=Therefore%2C%20by%20default%2C%20GSEA%20ignores
