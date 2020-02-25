## Starting requirements
* a dataframe with your list of genes in one column, and a second column identifying whether a given gene is part of the "interesting" gene subset or not
* [PANNZER](http://ekhidna2.biocenter.helsinki.fi/sanspanz/) output of GO annotations

**An important point to note here:** The gene names in your gene list must be in the same format as those in your PANNZER output. 
So check that before you go any further, and if they're different then format one in R so they're the same.

## Working with the PANNZER output file
First read in your file
```R
fname = 'pannzer_prot_go_anno.out'

go <- read.table(fname, quote='"', sep="\t", header=TRUE, colClasses = c('goid'='character', 'qpid'='character'))
```
Then filter the GO annotations, based on an ARGOT PPV > 0.5 (this value has been found to produce reliable functional annotations for well-characterised *Epichloë* genes without
introducing false positives)
```R
go_filt <- go[ (go$ARGOT_PPV > 0.5),] 
```
The GO IDs in your output file will just be a number, without the preceding `GO:`, but we can add this back in here
```R
go_filt$goid <- paste0('GO:', go_filt$goid)
```

## Getting a GO terms list from the PANNZER output
Use the following script:
```R
panzer_to_golist <- function(panzer_df){
  go_df <- aggregate( goid ~ qpid, data=panzer_df, FUN=c)
  structure(go_df$goid, .Names=go_df$qpid)
}
```
such that
```R
all_golist <- panzer_to_golist(go_filt)
```

`all_golist` is now in the `gene2GO` format required by topGO. You take a quick look at the structure of this format
```R
str(head(all_golist))
```

## Formatting the gene list
For the topGO analysis, you'll also need to generate a factor with two levels; `0` or `1`, that essentially denotes whether a given gene is interesting or not.
Starting with your `dataframe` where:
* **column 1** contains gene names (in the same format as they appear in `all_golist`); 1 gene per row
* **column 2**, here called `interestingness`, contains some kind of notation identifying whether each gene is interesting or not (here, `yes` identifies a gene as part of our interesting subset)

you can then use the following code:
```R
gene_names <- names(all_golist)

interesting_genes <- factor(as.integer(dataframe$interestingness == 'yes'))
names(interesting_genes) <- gene_names 
```

## The enrichment analysis 
In my gene set enrichment analyses to-date, I have been using [topGO](https://bioconductor.org/packages/release/bioc/html/topGO.html)
You'll first need to install the package, and then load it into your R library
```R
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("topGO")

library(topGO)
```

The first step of using topGO is making what's known as the `topGO data object`.
You can do so with this script:
```R
make_topGO_DO <- function(gene_list, ontology, gene2GO_list){
  topGO_data <- new("topGOdata", ontology = ontology, allGenes = interesting_genes,
                    annot = annFUN.gene2GO, gene2GO = gene2GO_list)
  fishers_result <- runTest(topGO_data, algorithm = "elim", statistic = "fisher")
  fishers_table <- GenTable(topGO_data, Fishers = fishers_result, useLevels = TRUE)
  fishers_table$Ontology <- ontology
  fishers_table
}
```
where:
* `interesting_genes` is our pre-formatted factor of 2 levels, denoting the interesting genes that we want to test for enrichment of GO terms
* `ontology` is one of the three root GO ontologies
* `gene2GO_list` is our pre-formatted list with the gene2GO structure

Other important notes on the above script:
* the statistical test used here is the Fisher's Exact Test, but others, such as the Kolmogorov-Smirnov test, can be used by changing `statistic = 'ks'` or otherwise
* the algorithm I have used here is `elim`. This method reduces the false-positive rate by processing the GO terms from the bottom of the GO hierarchy, upwards, but has the side-effect of a higher risk of missing significant nodes.
You can find a more detailed explanation of the different algorithms and statistics [here](https://bioconductor.org/packages/release/bioc/vignettes/topGO/inst/doc/topGO.pdf)
* specifying `useLevels = TRUE` will print the level of each GO term in the output `fishers_table`


So to run that script on your `interesting_genes` in the `biological process` ontology:
```R
topGO_BP_table <- make_topGO_DO(interesting_genes, "BP", all_golist)
```
You can do the same for the `molecular function` and `cellular component` ontologies:
```R
topGO_MF_table <- make_topGO_DO(interesting_genes, "MF", all_golist)
topGO_CC_table <- make_topGO_DO(interesting_genes, "CC", all_golist)
```
Then join the three tables together, and order by the `Fishers` statistic (or whichever statistic you used):
```R
topGO_all_table <- (rbind(topGO_BP_table, topGO_MF_table, topGO_CC_table))
topGO_all_table <- topGO_all_table[order(topGO_all_table$Fishers),]
```

And then venture into the magical land of visualisations...