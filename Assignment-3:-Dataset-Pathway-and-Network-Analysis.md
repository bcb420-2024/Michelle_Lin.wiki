**Date:** Thursday 20 March, 2024

# Goal : 
1. Perform non-pathway threshold analysis on the ranked genes.
2. Summarise and visualise pathways using Cytoscape and Enrichment map pipeline

**Estimated Time:** 8 hours - 4 hour to do analysis, 3 hours to plot, visual a try to contribute to the paper \
**Time Taken:** 

# 2.0 Tasks Completed / Procedure
## 2.1 Non-Thresholded Gene Set Enrichment

### Questions:
1. What method was used? What gene sets were used?
- The [Bader Lab Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt](https://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt) was chosen to be used for this study. This dataset does not contain PFOCR, GO and IEA.
2. Summarise the enrichment results.
After running the above code and examining the output, it was found that:
- the most significant pathway in the upregulated genes was HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE with an enrichment score of 0.6957981 and a normalised enrichment score of 2.6389718. The nominal p-value, FDR q-value and FWER p-value was 0.0. There were 64 genes in the leading edge with gene NUB1 being the top gene.

- the most significant pathway in the deregulated genes was HALLMARK_E2F_TARGETS%MSIGDBHALLMARK%HALLMARK_E2F_TARGETS with enrichment score of -0.7298554 and normalised enrichment score of -2.9864721. The nominal p-value, FDR q-value and FWER p-value was 0.0, similar to above. There were 106 genes of 158 genes in the leading edge with CENPE being the top gene.

3. How do these results compare to the results from the thresholded analysis? Compare qualitatively. Is it a straight-forward comparison? Why or why not?
From a top level, it does seem that the most significant pathways are similar to those that were found in the G:Profiler analysis as well. From article [@Johnson_1998], it is known that E2F is involved in the regulation of progression from G1 to S stage via E2F transcriptions and thus, the mitotic process, similar to that discovered in the down-regulated set of genes in the analysis in GProfiler. 
Similarly, for upregulated genes, it was found that the top pathway was involved in immunoreaction involving the interferon. Qualitatively, we may be able to compare the results, but it may not be a straight forward comparison due to the different parameters used in both analysis.


## 2.2 Visualise the Gene Set Enrichment Analysis in Cytoscape
###Process:
1. Create an enrichment map. Include screenshot prior to manual layout.
2. Annotate the network
3. Make a publication ready figure
4. Collapse network to a theme network

### Questions:
1. How many nodes and edges were in the resulting map? What thresholds were used to create the map?
2. What parameters were used to annotate the network?
3. What are the major themes in the analysis, Did they fit with the model? Are there any novel pathways or themes?

## Interpretation and Detailed View of Results
### Questions
1. Do the enrichment results support conclusions or mechanism discussed in the original paper? How do these differ or are similar to that in Assignment 2?
The enrichment results are similar to that in Assignment 2. Using the thresholded analysis in Assignment 2, it was found that genes were enriched in similar pathways. For down regulated genes, the genes enriched were found to be involved in mitotic processes in both test. At the opposite end, the upregulated genes seemed to be involved in immunoreaction, both with the top pathway being related to interferons. 
This however, as mentioned in Assignment 2, differed compared to the paper’s was that in this analysis as I found that up-regulated genes were involved in defense mechanisms whereas the paper found that GW-treatment did not have much of an impact on the interferon pathway - involved in defense against pathogens. I'm not certain why this may be but it is potential that due to the parameters used in our analysis, that it may differ from the results that were deemed significant in the papers.


2. Is there evidence from past publications to support some of the results seen?

## Reflection:
This assignment was a bit time consuming but I think it is an issue on time management on my end for this project. However, I did learn a lot about gene enrichment analysis and the different ways that it can be conducted. It was overall pretty interesting to see that the results were similar for both the GProfiler analysis and the GSEA analysis. 
Unfortunately, I did not have much time to work a great deal on this assignment due to being unwell but I hope in the future that I will have an opportunity to conduct a similar analysis as this as well. It was overall an interesting course and project and I learnt a great deal about the bioinformatic analysis pipeline.
