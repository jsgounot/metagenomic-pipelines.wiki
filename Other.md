### All-in-one packages / pipelines
* [EasyMetagenome](https://onlinelibrary.wiley.com/doi/full/10.1002/imt2.70001): A user-friendly and flexible pipeline for shotgun metagenomic analysis in microbiome research
* [mettannotator](https://github.com/EBI-Metagenomics/mettannotator) is a bioinformatics pipeline that generates an exhaustive annotation of prokaryotic genomes using existing tools (ENA)

### PanGenome construction and comparison

* [Roary](https://academic.oup.com/bioinformatics/article/31/22/3691/240757): rapid large-scale prokaryote pan genome analysis 
* [Parsnp](https://github.com/marbl/parsnp) - Core-genome alignment and analysis (part of [Harvest](https://harvest.readthedocs.io/en/latest/))

### Nanopore Assemblies

* [FPA](https://github.com/natir/fpa): Filter Pairwise Alignment
* [YACRD](https://github.com/natir/yacrd):  Yet Another Chimeric Read Detector 

### Circular genome

Check whether a genome is circular or not.

#### Potential tools :

* [Circlator](https://github.com/sanger-pathogens/circlator): A full time assembler
* [Simple-Circularise](https://github.com/Kzra/Simple-Circularise): This one seems way faster
* [Flye](https://github.com/fenderglass/Flye) provides this information after assembly
* [VRCA](https://github.com/alexcritschristoph/VRCA): ViRal and Circular content from metAgenomes

#### Personal notes 

- I tried `Simple-Circularise` but output result is not really convincing, not sure how efficient is this tool
- `VRCA` runs well and is quite fast but I don't know of results quality

#### Potential methods :

Mapping reads using `minimap2` for example (long or short) and detecting multi-mapped reads in both extremity. 

### Clustering

* [Random Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html): Can be used to identify variations between two conditions, for example with abundance vaklues (but you need to identify features first ? [ALDEx2](https://bioconductor.org/packages/release/bioc/html/ALDEx2.html)) [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [Aldex2](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0067019): ANOVA-Like Differential Expression (ALDEx) Analysis for Mixed Population RNA-Seq
- [pvclust](https://github.com/shimo-lab/pvclust): An R package for hierarchical clustering with p-values

### R packages

* Use center-log ratio (transformation) to normalize data [[see here](https://www.nature.com/articles/s41586-021-03663-4) and [here](https://stats.stackexchange.com/questions/305965/can-i-use-the-clr-centered-log-ratio-transformation-to-prepare-data-for-pca)]
* [Analysis of Phylogenetics and Evolution (APE)](https://www.rdocumentation.org/packages/ape/versions/5.5): PCA and other methods [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* Use of UniFrac distance [paper](https://www.nature.com/articles/ismej2010133): Beta diversity of a sample using phylogeny information. [Can be done using python](http://scikit-bio.org/docs/0.4.2/generated/generated/skbio.diversity.beta.unweighted_unifrac.html).

### Statistics

* [A Practical Guide to Statistical Power and Sample Size Calculations in R](https://cran.r-project.org/web/packages/pwrss/vignettes/examples.html).
* [When to use t-test vs MWU](https://stats.stackexchange.com/questions/151663/normality-and-when-to-use-t-test-vs-mann-whitney-u-test)