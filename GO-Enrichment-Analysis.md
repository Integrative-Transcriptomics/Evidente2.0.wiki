Evidente allows the user to select a clade of the phylogenetic tree and run an enrichment analysis that identifies enriched GO-terms that are linked to genes with SNPs. 

For this functionality, it is required that the user uploads a genome annotation file and a GO-term list (see [Input files](https://github.com/Integrative-Transcriptomics/Evidente2.0/wiki/Input-Files) for more information.) 

There are two ways of running an enrichment analysis.

1. Any clade in the phylogenetic tree can be selected to run an enrichment analysis. When started, Evidente will extract all GO-terms that might be affected by a point-mutation within this clade, i.e. all GO-terms that are associated to genes with a SNP on them. For every GO-term, a confusion matrix as the one shown next is computed and a one-sided Fisher's exact test is computed. After all GO-terms have been tested, a Bonferroni correction is used to correct for multiple testing and divides the _p_-values by the number of tested GO-terms. 

![image](https://user-images.githubusercontent.com/29492782/191477149-1e671525-d6fa-48d3-8abe-ca46a894e482.png)
