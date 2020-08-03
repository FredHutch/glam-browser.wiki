The GLAM Browser has multiple components, and in this walkthrough you can view an example for each section, including:

- [Landing Page](#landing-page)
- [Page Header](#page-header)
- [Gene Analysis Summary](#gene-analysis-summary)
- [Single Sample Display](#single-sample-display)
- [Ordination Analysis](#ordination-analysis)


### Landing Page

When you launch the GLAM Browser, you are provided with the option to select from multiple datasets.

![Landing Page](https://github.com/FredHutch/glam-browser/raw/master/assets/landing_page.png)


### Page Header

After selecting a dataset, you are first able to view an overall summary including:

- The total number of reads input for the dataset
- The percentage of reads which aligned (uniquely) to any one of the genes in the gene catalog for this dataset
- The number of unique genes in the gene catalog
- The number of Co-Abundant Gene Groups (CAGs) which were identified by clustering genes from the catalog based on their relative abundances in the specimens from this dataset
- The number of specimens in this dataset
- The `--formula` provided by the user, if any

![Experiment Header](https://github.com/FredHutch/glam-browser/raw/master/assets/experiment_header.png)


### Gene Analysis Summary

The GLAM Browser displays data in a series of panels, each of which contains a display element
as well as a set of controls to customize the information being displayed.

As with all panels, the `</>` button in the top-right corner will collapse or expand the panel.
The `?` button will show help text describing the contents of that panel.

The plot shows a summary value for each specimen in this dataset. By changing the item selected
in the drop-down menu for "Display Values", you may show:

- The percentage of input reads per specimen which were aligned uniquely against any gene in the catalog
- The number of genes assembled per specimen
- The number of genes which were detected by alignment per specimen


The "Plot Type" option allows the user to choose whether to show a scatter plot in which every
specimen is represented by a single point, or a summary histogram in which the number of specimens
falling into different bins are displayed.


If the dataset was provided with additional metadata columns (in addition to `specimen`, `R1`, and `R2`),
those column labels will be shown in the "Color By" menu. By selecting one of those values, the specimens
will be colored by the user-defined groups.


As with all of the plots displayed in the browser, the image may be saved by clicking on the small camera
icon, and the user may click and drag to select regions of the plot to zoom in. Double-clicking the plot
will reset the plot area to show all of the data.

Individual specimens may be masked from this display by deselecting them in the [manifest](#manifest)
panel at the bottom on the page. This show/hide functionality applies to any plot in the browser
which displays information for individual specimens.


![Gene Analysis Summary](https://github.com/FredHutch/glam-browser/raw/master/assets/gene_analysis_summary.png)


### Single Sample Display

The single sample display shows the abundance of every CAG in a particular sample.

The Relative Abundance displayed for each CAG is the proportion of the reads from the specimen which
align to the genes found in each CAG, normalized by the length of each gene such that 10X sequencing
depth of a gene which is 1kb in length is treated identically to the 10X sequencing depth of a gene
which is 2kb in length. Each CAG consists of >=1 gene, and the relative abundance for each CAG is
computed using the sum of sequencing depth for all of the genes found in that CAG. Note that every gene
is assigned to exactly 1 CAG.

The controls for this display allow the user to select which specimen to display, as well as the option
to display the abundance of each CAG (on the vertical axis) against the number of genes in each CAG
(the default option), or against the relative abundance of the same CAG in another specimen.

![Single Sample Display](https://github.com/FredHutch/glam-browser/raw/master/assets/single_sample_display.png)


### Ordination Analysis

The ordination analysis panel summarizes the similarity of specimens on the basis of the relative
abundance of the microbes detected. At its most basic level, the comparison of specimens is based on the
vectors of relative abundance for each CAG in each specimen. The distance metric computed from those
abundance vectors may be selected (Bray-Curtis is used by default).

In order to graphically display the similarity of specimens, a dimensionality reduction (or 'ordination')
analysis is used to compress the maximum possible amount of variation into two composite axes. Ordination
methods supported by this display include PCA and t-SNE.

When performing PCA, the user may select which of the composite axes will be displayed in the plot. By
default PC1 is displayed against PC2, but any combination of axes may be selected. The axis label for PCA
includes the percentage of total variation which is captured by the component axis.

As with all of the plots displayed in the browser, the image may be saved by clicking on the small camera
icon, and the user may click and drag to select regions of the plot to zoom in. Double-clicking the plot
will reset the plot area to show all of the data.

Individual specimens may be masked from this display by deselecting them in the [manifest](#manifest)
panel at the bottom on the page. This show/hide functionality applies to any plot in the browser
which displays information for individual specimens.


![Ordination Analysis](https://github.com/FredHutch/glam-browser/raw/master/assets/ordination_analysis.png)
