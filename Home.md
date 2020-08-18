Welcome to the GLAM Browser wiki!

The GLAM Browser is an interactive visualization tool for scientists to explore the results of a microbiome experiment, helping to understand how the abundance of different microbes varies across specimens. This browser is designed to display the results of gene-level metagenomic analysis of whole-genome shotgun (WGS) sequencing data which have been analyzed with the [_geneshot_ bioinformatics pipeline](https://github.com/Golob-Minot/geneshot/wiki).

Our motivation for building a dedicated visualization tool is driven by the complexity of the information which can be captured by gene-level metagenomic analysis, including taxonomic, functional, and genome alignment information. In order to make these results the most easily interpretable, the user is able to provide _geneshot_ with a metadata table describing the set of specimens in an experiment, as well as a formula describing the experimental design (which is used to automatically calculate the estimated coefficient of association for each group of genes). 

With these combined results at hand, a scientist may want to:

- Compare the similarity of microbial communities across specimens, potentially comparing the groups of samples defined in the metadata table
- Inspect the collection of microbes detected in any individual sample
- Visualize the abundance of any single gene group across samples as a function of user-defined metadata
- Identify which gene groups are associated with experimental design (e.g. health or disease)
- Compare the taxonomic, functional, or genome alignment information across CAGs
- Interactively refine plots and figures which can be used to present these results to others

Using this wiki, you should be able to:

- [[Launch the GLAM Browser|getting-started]]
- [[Add descriptions of each experiment|format-manifest]]
- [[Walk through each type of display|walkthrough]]


### Demonstration

You may peruse an example of the GLAM Browser (showing published datasets), at [glam-demo.fredhutch.org](https://glam-demo.fredhutch.org/).