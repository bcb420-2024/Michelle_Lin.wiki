**Date:** Thursday 15 Feb, 2024

# 1.0 Goal : 
1. Rank Genes according to differential expression
2. Perform thresholded over-representation analysis to highlight dominant themes in the top set of genes

**Estimated Time:** 6 hours - 2 hours to watch videos and 4 hours for analysis \
**Time Taken:** 

# 2.0 Tasks Completed / Procedure
1. A brief introduction summarizing the normalisation results from Assignment 1 was done.


## Differential Gene Expression
The differential expression analysis with normalised expression set from Assignment 1 was used to conduct the following differential gene expression (DGE) analysis.

1. The p-values for each gene in the expression set was calculated.
2. Multiple hypothesis testing was conducted to correct your p-values using #TODO
3. The amount of differentially expressed genes was done using a MA Plot or Volcano plot and the genes of interest were highlighted.
4. A heatmap was used to visualise the top hits. 

### Questions: 
1. How many genes were significantly differentially expressed? What thresholds did you use and why?
2. Hypothesis Testing: Which method did you use? And Why? How many genes passed correction?
3. Do you conditions cluster together? Explain why or why not.


## Threshold Over-Representation Analysis
With the significantly up-regulated and down-regulated set of genes, a threshold gene set enrichment analysis was run using g:Profiler. 

### Questions: 
1. Which method did you choose and why?
2. What annotation data did you use and why? What version of the annotation are you using?
3. How many genesets were returned with what thresholds?
4. Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?


# Reflection: 

