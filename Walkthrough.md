The GLAM Browser has multiple components, and in this walkthrough you can view an example for each section, including:

- [Landing Page](#landing-page)
- [Page Header](#page-header)
- [Gene Analysis Summary](#gene-analysis-summary)
- [Single Sample Display](#single-sample-display)
- [Ordination Analysis](#ordination-analysis)
- [CAG Summary](#cag-summary)
- [Association Screening](#association-screening)
- [CAG Abundance Heatmap](#cag-abundance-heatmap)
- [CAG Annotation Heatmap](#cag-annotation-heatmap)
- [Plot CAG Abundance](#plot-cag-abundance)
- [Manifest](#manifest)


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

The user may decide to use a column from the manifest metadata sheet to color the points in the
ordination plot. When a metadata label is selected, the points in the scatter plot will be colored
based on the annotation of each specimen in that column. In addition, the groups of samples which share
a unique value in that column will be compared with the
[ANOSIM algorithm](http://scikit-bio.org/docs/0.2.3/generated/generated/skbio.stats.distance.anosim.html#skbio.stats.distance.anosim).
This algorithm computes the fraction of total inter-specimen distances which are found within vs.
between groups, with significance estimated by permutation (1,000 permutations).

As with all of the plots displayed in the browser, the image may be saved by clicking on the small camera
icon, and the user may click and drag to select regions of the plot to zoom in. Double-clicking the plot
will reset the plot area to show all of the data.

Individual specimens may be masked from this display by deselecting them in the [manifest](#manifest)
panel at the bottom on the page. This show/hide functionality applies to any plot in the browser
which displays information for individual specimens.


![Ordination Analysis](https://github.com/FredHutch/glam-browser/raw/master/assets/ordination_analysis.png)


### CAG Summary

The CAG Summary panel displays summary metrics for the CAGs constructed in this analysis. Metrics include:

- Size: number of genes making up each CAG
- Entropy: the evenness of CAG abundance across specimens ([link](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.entropy.html))
- Mean Abund.: mean abundance of CAG relative abundance across all specimens
- Prevalence: the proportion of specimens in which the CAG was detected > 0
- Std. Abund.: the standard deviation of the relative abundance metric across all specimens

Be default, the summary histogram shows the number of genes which are found within the CAGs in each bin.
The user may alternatively select to display the number of CAGs in each bin.

In addition to toggling the log10 scale transformation of the horizontal axis, the user may use the slider to
change the number of bins used to construct the histogram.

![CAG Summary](https://github.com/FredHutch/glam-browser/raw/master/assets/cag_summary.png)


### Association Screening

For datasets which were processed including the `--formula` flag
([link](https://github.com/Golob-Minot/geneshot/wiki/statistical-analysis)),
the GLAM Browser will display the results of using 
[corncob](https://github.com/bryandmartin/corncob/)
to estimate the association of the relative abundance of each CAG with the
experimental model defined with that flag.

The results for each CAG are provided for each parameter in the model, and the syntax used to
display those results can be slightly confusing at first look. For parameters which indicate
continuous values, the name of the variable is used for the parameter. In contrast, parameters
which indicate categorical variables will be concatenated with the value used for each comparison.
For example, if a user were to provide a manifest with columns including:

- `day`: A categorical variable including `day_0`, `day_17`, and `day_44`
- `dosage`: A continuous variable with numeric values `10`, `20`, and `40`

And then if they were to run `geneshot` with `--formula day + dosage`, then the marginal
association of the relative abundance of each CAG will estimated using _corncob_. Each
categorical variable will be compared against the lowest value for that variable, which in this
case would lead to a comparison of `day_0` vs. `day_17` and `day_0` vs. `day_44`. The
results of those comparisons in the model would be presented as `dayday_17` and `dayday_44`,
respectively. In contrast, the results for estimated coefficient of association with the
`dosage` variable would be presented with the parameter simply named `dosage`. While this syntax
is slightly inelegant, our goal is that the parameter names can be unambiguously interpreted
when read in the context of the `--formula` string listed [at the top of the page](#page-header).


![Association Screening](https://github.com/FredHutch/glam-browser/raw/master/assets/association_screening.png)


### CAG Abundance Heatmap

The CAG Abundance Heatmap panel shows the relative abundance of multiple CAGs across the
specimens in this dataset, with many options available for the user to customize the display.

The "Display Top CAGs By" menu allows the user to select which CAGs are displayed in the heatmap.
By default, the CAGs with the highest relative abundance across the dataset are displayed. 
Alternatively, the CAGs made up of the largest size (number of genes) may be shown. In addition,
if a `--formula` was provided for the analysis, then the CAGs with the most consistent association
with each parameter will be shown (those with the largest [Wald statistic](https://en.wikipedia.org/wiki/Wald_test)).
See the discussion of the [association screening panel](#association-panel) for details on
parameter string formatting. When a parameter from the `--formula` is selected, then additional
display elements will be added to the plot to show the estimated coefficient for each CAG against
that parameter.

After sorting by the indicated method (abundance, size, or formula parameter), CAGs may be filtered
for display based on CAG size using the "CAG Size Filter" slider. After sorting as indicated and
filtering by size, the number of CAGs shown in this plot can be modified with the "Number of CAGs
to Display" slider.

In the heatmap, the relative abundance of each CAG is shown across all specimens. Specimens may be
annotated by user-defined metadata by selecting those column names in the "Display Metadata" selector.

As with all of the plots displayed in the browser, the image may be saved by clicking on the small camera
icon, and the user may click and drag to select regions of the plot to zoom in. Double-clicking the plot
will reset the plot area to show all of the data.

Individual specimens may be masked from this display by deselecting them in the [manifest](#manifest)
panel at the bottom on the page. This show/hide functionality applies to any plot in the browser
which displays information for individual specimens.

CAGs may also be annotated by a marginal plot indicating the taxonomic assignments of the collection
of genes found in each. By selecting a taxonomic rank in the "Taxonomic Annotation" menu, a color
bar will be added which indicates the majority organism assigned at that rank. Mousing over each
cell in the heatmap displays additional details, including the total number of genes assigned for
that taxonomic analysis.

![CAG Abundance Heatmap](https://github.com/FredHutch/glam-browser/raw/master/assets/cag_abundance_heatmap.png)


### CAG Annotation Heatmap

One of the really interesting aspects of CAG-based analysis is that each CAG consists of one or more genes,
and every gene can be annotated on the basis of its most likely taxonomic assignment or metabolic function.
In order to visualize those results, the GLAM Browser provides a heatmap showing the proportion of genes
from each CAG which were assigned a given annotation. The CAGs being selected for display can be customized
using the same set of controls as the [CAG Abundance Heatmap](#cag-abundance-heatmap).

The type of annotations being displayed can be either "functional" (computed using the 
[eggNOG mapper](http://eggnogdb.embl.de/)), or "taxonomic" (computed with DIAMOND by alignment against RefSeq).
For taxonomic annotations, the user may opt to show annotations at every level ('taxonomic'), or focus on
the annotations at a particular rank ('family', 'genus', or 'species'). 

One item of note for the annotation display is that the estimated coefficients of association for every
CAG against a parameter of interest has additionally been aggregated over each annotation label, which
results in an estimated coefficient of association for every annotation label. Operationally, this means that
when the user decides to display annotations from CAGs which are associated with a given parameter the resulting
plot includes marginal displays for the estimated association of each CAG with that parameter (at the top
of the plot), while also showing a marginal display on the right-hand side which summarizes the aggregate
association of each annotation label.

![CAG Annotation Heatmap](https://github.com/FredHutch/glam-browser/raw/master/assets/cag_annotation_heatmap.png)


### Plot CAG Abundance

After identifying CAGs which are associated with a particular experimental model, a user may
seek to plot the relative abundance of those CAGs across the specimens from this dataset. The
"Plot CAG Abundance" panel lets the user display the CAG relative abundance in a highly customizable
plot, selecting columns from the manifest to be used for the X-axis, color, and facet. The Y-axis
will always show the relative abundance of the selected CAG, and can be shown on either a linear
or log axis, depending on the selection with the "Log Scale" radio button.

A small number of plot types are available, including line plots, point (scatter) plots, box plots, and strip plots 
(which is just a point plot with a slight jitter introduced to help distinguish overlapping points).

To help provide a biological interpretation of each CAG, the taxonomic annotation for that collection
of genes is shown as a sunburst plot below the abundance display.

If the user would like to mask specimens from the abundance display, simply deselect those specimens
from the manifest table shown immediately below the CAG abundance plot.

As an alternative to showing the abundance of a single CAG, the user may alternatively decide to
display a collection of CAGs based on the "Association & Identity". In this mode, the user must
select a parameter from the `--formula` and also select a taxonomic annotation. With those selections,
the collection of CAGs which are (a) associated with a selected parameter at a given p-value threshold,
and (b) contain at least one gene with the specified annotation.


![Plot CAG Abundance](https://github.com/FredHutch/glam-browser/raw/master/assets/plot_cag_abundance.png)


### Manifest

At the bottom of the page for each experiment is a table which displays the metadata provided
by the user as the manifest CSV when running _geneshot_. The primary reason to include this table
is that it provides a mechanism for the user to manually mask specimens from the display items
above. Every individual specimen can be masked by clicking the check box on the left side of the
table. While masking a set of specimens will remove them from the plot elements, it will not change
any of the summary metrics or _corncob_ results which have been computed to estimate the association
of CAGs with an experimental model.

![Manifest](https://github.com/FredHutch/glam-browser/raw/master/assets/manifest.png)

In order to show or hide a large group of specimens, use the "Bulk Select" button. Any formula
provided in this dialog box will be applied to the metadata table, and any specimen which is
evaluated as `True` will be retained.

![Bulk Select](https://github.com/FredHutch/glam-browser/raw/master/assets/bulk_select.png)
