## Reads classifier

Classification tools aim to provide an accurate estimation of the species content based on one sample reads set, often associated with kmer comparison.

### Reviews :

* [Species classifier choice is a key consideration when analysing low-complexity food microbiome data](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0437-0)

### Main tools (short reads) :

* [Kraken2](http://ccb.jhu.edu/software/kraken2/) ([paper 1](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1891-0), [paper 2](http://genomebiology.com/2014/15/3/R46)) and [Bracken](http://ccb.jhu.edu/software/bracken/) ([paper](https://peerj.com/articles/cs-104/))
* [Metaphlan](https://huttenhower.sph.harvard.edu/metaphlan/) ([paper](https://doi.org/10.1101/2020.11.19.388223))
* [Kaiju](https://github.com/bioinformatics-centre/kaiju) ([paper](https://www.nature.com/articles/ncomms11257))

Key aspects: Metaphlan is supposed to be more sensitive and allow to precisely identified reads linked to one species. Moreover it takes into account the reference size in the abundance calculation. On the other hand, Kraken and Bracken allow to quickly build reference database ([see here](https://github.com/jsgounot/BioScripts/tree/main/Kraken2/DBBuilder)).

### Concerning long reads

More tools are produced to classify long reads. Kraken can be used but does not leverage long reads at all. Recent works on long reads showed than MEGAN + DIAMOND (reads gene predictions / blast against a protein database) shows the best results for nanopore and hifi reads (based on pacbio team and available on their [github](https://github.com/PacificBiosciences/pb-metagenomics-tools). There are still some potential issues with this: What about genomes with less compact genomes? More tools are more likely to come.

### See also :
* [KrakenUniq](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-018-1568-0) : Kraken using unique k-mer count.
* [DeepMicrobes](https://academic.oup.com/nargab/article/2/1/lqaa009/5740226) : Classification using deep learning.
* [Struo2](https://github.com/leylabmpi/Struo2): Scalable creating/updating of metagenome profiling databases ([paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8450008/))

## Abundance exploitation

Note that for most of these analyses, using low abundant species can lead to false correlation. You can setup a filter, such as using only species which have median abundance higher or equal to 0.1%.

### Correlation analysis with samples metadata

#### Tools:
* **[READ THIS FIRST]** [Microbiome differential abundance methods produce different results across 38 datasets](https://doi.org/10.1038/s41467-022-28034-z)
* [MaasLin2](https://github.com/biobakery/Maaslin2): Microbiome Multivariate Association with Linear Models

#### Paper examples:
* [Using a simple Spearman’s rank correlation analysis](https://www.nature.com/articles/s41598-021-01002-1)

### Correlation between genome (or any feature from your abundance analysis)

#### Tools:
* [FastSPAR](https://github.com/scwatts/FastSpar): Rapid and scalable correlation estimation for compositional data 