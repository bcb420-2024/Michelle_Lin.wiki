**Date:** Thursday 07 March, 2024
# 1.0 Goal
Perform a [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) Enrichment Analysis using the following parameters: 
* Data Sources: Reactome, Go Biological Process and Wiki Pathways
* Multiple Hypothesis Testing - Benjamini hochberg

**Estimated Time:** 1 hour  \
**Time Taken:** 1hour 15 mins

# 2.0 Tasks Completed / Procedure
1. g:Profiler was launched through the web.
2. The gene list was copied from the course Quercus page and pasted into the query box. 
3. Parameters were adjusted as follows: 
    * Data Sources: Reactome, Go Biological Process and Wiki Pathways in Data sources dropdown
    * Multiple Hypothesis Testing - Benjamini hochberg in Significance threshold in Advanced options dropdown
4. The query was run using g:GOSt - a functional enrichment analysis - over-representation analysis (ORA). The function maps genes to known functional information sources and detects statistically significantly enriched points.
5. Some genes had multiple Ensembl ID, the option with the most GO annotations was selected unless it was the same. Then, the first Ensembl ID was selected and the query rerun. 
6. Interpretation of the analysis was done to answer the question in Section 3 below.

# 3.0 Answer to Questions
1. What is the top term returned in each data source?\
    The top term retuned are: 
    * GO Biological Process: immune system process.
    * Reactome: immune system
    * Wiki Pathways: allograft rejection

2. How many genes are in each of the above gene sets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term).
    The number of the genes in the gene sets were as follows:
    * GO Biological Process: 2776
    * Reactome: 2052
    * Wiki Pathways: 88

3. How many genes from our query are found in the above gene sets?
    The number of the query genes in the gene sets were as follows:
    * GO Biological Process: 290
    * Reactome: 222
    * Wiki Pathways: 32

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
    Yes, the results did change. The new top result for each data sources were:
    * GO Biological Process: antigen processing and presentation
    * Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
    * Wiki Pathways: Allograft rejection

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
    This is potentially immunoreactive ovarian cancer expression. 

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
    The terms associated with the TFEC genes were:
    * GO Biological Process: response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process \
    Yes, it is annotated in all pathways as a transcription factor EC. 


# Resources Used
Khashaba, M., Fawzy, M., Abdel-Aziz, A. et al. Subtyping of high grade serous ovarian carcinoma: histopathological and immunohistochemical approach. J Egypt Natl Canc Inst 34, 6 (2022). https://doi.org/10.1186/s43046-022-00104-9

Voisin, G. B., Ruth Isserlin, Chaitra Sarathy, Veronique. (n.d.). Module 2 lab - g:Profiler | Pathway and Network Analysis of -Omics Data ( June 2023 ). In baderlab.github.io. Retrieved March 7, 2024, from https://baderlab.github.io/CBW_Pathways_2023/gprofiler-lab.html#gprofiler-lab
