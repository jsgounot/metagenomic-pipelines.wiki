### Clustering

* [Random Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html): Can be used to identify variations between two conditions, for example with abundance vaklues (but you need to identify features first ? [ALDEx2](https://bioconductor.org/packages/release/bioc/html/ALDEx2.html)) [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [Aldex2](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0067019): ANOVA-Like Differential Expression (ALDEx) Analysis for Mixed Population RNA-Seq
- [pvclust](https://github.com/shimo-lab/pvclust): An R package for hierarchical clustering with p-values

### R packages

* Use center-log ratio (transformation) to normalize data [[see here](https://www.nature.com/articles/s41586-021-03663-4) and [here](https://stats.stackexchange.com/questions/305965/can-i-use-the-clr-centered-log-ratio-transformation-to-prepare-data-for-pca)]
* [Analysis of Phylogenetics and Evolution (APE)](https://www.rdocumentation.org/packages/ape/versions/5.5): PCA and other methods [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* Use of UniFrac distance [paper](https://www.nature.com/articles/ismej2010133): Beta diversity of a sample using phylogeny information. [Can be done using python](http://scikit-bio.org/docs/0.4.2/generated/generated/skbio.diversity.beta.unweighted_unifrac.html).

### Pathway

* [RAPSearch](https://github.com/zhaoyanswill/RAPSearch2) used to look against KEGG database [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [MicrobeCensus](https://github.com/snayfach/MicrobeCensus) used to adjust KEGG results for average genome size [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [mRoast](https://rdrr.io/bioc/limma/man/roast.html): Differential abundance of KOs was further summarized at the module and pathway levels using (lima - R package)
* **[FuncTree](https://bioviz.tokyo/functree/)** [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0126967): Looks really nice to use, project a tree based on KEGG results.

### Gut

* [Cazy database](http://www.cazy.org/): Database dedicated to the display and analysis of genomic, structural and biochemical information on Carbohydrate-Active Enzymes (CAZymes)

### Taxonomy

* [Kaiju](https://github.com/bioinformatics-centre/kaiju)
* [RDP](https://rdp.cme.msu.edu/tutorials/classifier/classifer_cover_page.html): For 16S sequencing with [dada2](http://benjjneb.github.io/dada2/assign.html)

### Binning

* [VAMB](https://github.com/RasmussenLab/vamb): Improved metagenome binning and assembly using deep variational autoencoder ([paper](https://www.nature.com/articles/s41587-020-00777-4))