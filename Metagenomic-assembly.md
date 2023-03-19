## Other potential use of raw assemblies

* Direct genes identification and abundance, like [here](https://www.nature.com/articles/s42003-021-02827-2)

## Journal reviews

* [A review of computational tools for generating metagenome-assembled genomes from metagenomic sequencing data](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8640167/) (2021).
* [Benchmarking genome assembly methods on metagenomic sequencing data](https://academic.oup.com/bib/advance-article-abstract/doi/10.1093/bib/bbad087/7077274?redirectedFrom=fulltext&login=false) (2023).

## Pre-assembly process

Look at [this](https://dazzlerblog.wordpress.com/2015/11/06/intrinsic-quality-values/) and [this](https://dazzlerblog.wordpress.com/2017/04/22/1344/).

* [yacrd](https://github.com/natir/yacrd): Yet Another Chimeric Read Detector for long reads

## Pipelines

Order is irrelevant

* [home made](https://github.com/jsgounot/BioScripts/tree/main/MetaAssembly): My own pipelines 
* [MAGNETO](https://doi.org/10.1128/msystems.00432-22): An Automated Workflow for Genome-Resolved Metagenomics
* [lathe](https://github.com/bhattlab/lathe): A tool for generating bacterial genomes from metagenomes with Nanopore long read sequencing
* [metaLAS](https://github.com/SeanChenHCY/metaLAS): Workflow for Metagenomics assembly with Long reads And Short reads to recover prokaryotic metagenomics-assembled genomes
* [metaWRAP](https://github.com/bxlab/metaWRAP): a flexible pipeline for genome-resolved metagenomic data analysis ([paper](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0541-1))
* [Atlas](https://github.com/metagenome-atlas/atlas): Three commands to start analyzing your metagenome data 
* [SqueezeMeta](https://github.com/jtamames/SqueezeMeta): A complete pipeline for metagenomic analysis 
* [Sunbeam](https://github.com/sunbeam-labs/sunbeam): A robust, extensible metagenomics pipeline
* [nf-core/mag](https://github.com/nf-core/mag):  Assembly and binning of metagenomes (with nextflow)

## Assemblers

Look at the [CAMI challenge](https://www.nature.com/articles/s41592-022-01431-4) for assemblers comparison and metric. 

* [OPERA-MS](https://github.com/CSB5/OPERA-MS): Hybrid metagenomic assembler ([paper](https://www.nature.com/articles/s41587-019-0191-2)) [**HY**]
* [HipMer](https://portal.nersc.gov/project/hipmer/): an extreme-scale de novo genome assembler [**SR?**]
* [MetaPlatanus](https://github.com/rkajitani/MetaPlatanus): De novo metagenome assembler [**HY**] ([check this issue first](https://github.com/rkajitani/MetaPlatanus/issues/4))
* [Raven](https://github.com/lbcb-sci/raven) : De novo genome assembler for long uncorrected reads [**LR**]
* [MetaVelvet](http://metavelvet.dna.bio.keio.ac.jp/): An extension of Velvet assembler to de novo metagenomic assembly 
* [MegaHit](https://github.com/voutcn/megahit): Ultra-fast and memory-efficient NGS assembler ([paper](https://pubmed.ncbi.nlm.nih.gov/25609793/)) [**SR**]
* [MetaSpades](https://github.com/ablab/spades): Versatile metagenomic assembler ([paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5411777/)) [**SR**, **HY**]
* [MetaFlye](https://github.com/fenderglass/Flye): Scalable long-read metagenome assembly ([paper](https://www.nature.com/articles/s41592-020-00971-x)) [**LR**]
* [MetaCompass](https://github.com/marbl/MetaCompass/wiki): Reference-based Assembly Using MetaCompass [**SR**, **REF**]
* [MetaIDBA](https://github.com/loneknightpy/idba): IDBA is the basic iterative de Bruijn graph assembler for second-generation sequencing reads [**SR**]
* [rust-mdbg](https://github.com/ekimb/rust-mdbg/):  minimizer-space de Bruijn graphs (mdBG) for whole genome assembly [**LR**]
* [MetaTrass](https://onlinelibrary.wiley.com/doi/10.1002/imt2.46): A high-quality metagenome assembler of the human gut microbiome by cobarcoding sequencing reads

## Isolate assemblers as part of a metagenome assembly pipeline

Tools which can be used after identification of reads specific to one bin for example (like what does [metaLAS](https://github.com/SeanChenHCY/metaLAS))

* [Unicycler](https://github.com/rrwick/Unicycler): hybrid assembly pipeline for bacterial genomes (**but should use Trycycler instead**)
* [Trycycler](https://github.com/rrwick/Trycycler):  A tool for generating consensus long-read assemblies for bacterial genomes 

## Scaffolders

* [MetaCarvel](https://github.com/marbl/MetaCarvel): linking assembly graph motifs to biological variants ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1791-3))

## Assemblers related tools

* [rust-mdbg](https://github.com/ekimb/rust-mdbg): Minimizer-space de Bruijn graphs (mdBG) for whole-genome assembly ([paper](https://www.biorxiv.org/content/10.1101/2021.06.09.447586v1))
* [coronaSPAdes](https://pubmed.ncbi.nlm.nih.gov/34406356/): from biosynthetic gene clusters to RNA viral assemblies
* [quickmerge](https://github.com/mahulchak/quickmerge): A simple and fast metassembler and assembly gap filler designed for long molecule based assemblies.

## Assemblies statistic

* [MetaQuast](http://quast.sourceforge.net/metaquast) is the reference tool for this.

## Assemblies graph visualization

* [Bandage](https://github.com/rrwick/Bandage): a Bioinformatics Application for Navigating De novo Assembly Graphs Easily 

## Binning

Look at the [CAMI challenge](https://www.nature.com/articles/s41592-022-01431-4) for binners comparison and metric. Be aware that CAMI compares both binners and binners wrap at the same time, with pre-treatment and without post-filtering ([see VAMB response](https://github.com/RasmussenLab/vamb/blob/master/doc/CAMI2.md)).

* [LRBinner](https://almob.biomedcentral.com/articles/10.1186/s13015-022-00221-z): Binning **long reads** in metagenomics datasets using composition and coverage information.
* [Binny](https://github.com/a-h-b/binny): An automated binning algorithm to recover high-quality genomes from complex metagenomic datasets
* [SemiBin](https://github.com/BigDataBiology/SemiBin): A deep siamese neural network improves metagenome-assembled genomes in microbiome datasets across different environments ([paper](https://www.nature.com/articles/s41467-022-29843-y))
* [MetaBinner](https://github.com/ziyewang/MetaBinner): a high-performance and stand-alone ensemble binning method to recover individual genomes from complex microbial communities (perform well on CAMI datasets). [Does not work with low abundance / low diversity samples](https://github.com/ziyewang/MetaBinner/issues/9). [Paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-022-02832-6).
* [MetaBat2](https://bitbucket.org/berkeleylab/metabat/src/master/): an adaptive binning algorithm for robust and efficient genome reconstruction from metagenome assemblies ([paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6662567/)). Note: The original tool, especially `jgi_summarize_bam_contig_depths`, has been designed for short reads and should be carefully used for other read types.
* [MaxBin2](https://sourceforge.net/projects/maxbin/): An automatic tool for binning metagenomics sequences  ([paper](https://academic.oup.com/bioinformatics/article/32/4/605/1744462))
* [Concoct](https://github.com/BinPro/CONCOCT): Binning metagenomic contigs by coverage and composition ([paper](https://www.nature.com/articles/nmeth.3103))
* [VAMB](https://github.com/RasmussenLab/vamb): Variational autoencoder for metagenomic binning ([paper](https://www.nature.com/articles/s41587-020-00777-4))
* [Deepbin](https://github.com/ninashenker/deepbin): Improved Metagenomic Binning with Transformers ([biroxiv](https://www.biorxiv.org/content/10.1101/2022.02.12.479459v1))
* [CH-Bin](https://github.com/kdsuneraavinash/CH-Bin) - metagenomic binning using convex-hull distance metric 
* [GraphMB](https://github.com/MicrobialDarkMatter/GraphMB): Assembly Graph Metagenomic Binner
* [BinSPreader](https://www.cell.com/iscience/fulltext/S2589-0042(22)01042-2): Refine binning results for fuller MAG reconstruction 

**Note**: You can run multiple binners and fuse results together, see [metaWRAP](https://github.com/bxlab/metaWRAP) pipeline for example.

**Note 2**: New methods using HiC contact map are also possible.

## Old binning tools

These other binning softwares are not really used but I put them for the record

* [MetaWatt](https://sourceforge.net/p/metawatt/wiki/Home/)
* [d2SBin](https://github.com/kunWangkun/d2SBin): Improving the binning of metagenomic contigs on d2S oligonucleotide frequency dissimilarity ([paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1835-1))
* [GroopM](https://github.com/Ecogenomics/GroopM): Ecogenomics metagenomic binning suite
* [MyCC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4828714/)
* [LikelyBin](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2765972/)
* [SprayNPray](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-022-08382-2)

## Bins examination

* [CheckM](https://ecogenomics.github.io/CheckM/): By far the most but based one pplacer and therefore consume a lot of memory (40Gb) ([how it works](https://onestopdataanalysis.com/checkm-completeness-contamination/)).
* [CheckM2](https://www.biorxiv.org/content/10.1101/2022.07.11.499243v1):  a rapid, scalable and accurate tool for assessing microbial genome quality using machine learning.
* [CheckV](https://www.nature.com/articles/s41587-020-00774-7): Same than checkM but for viral sequences.
* [Busco](https://busco.ezlab.org/): One of the alternative of CheckM. Pro: Faster (based one HMM), works with eucaryote (not always usefull) and still updated. Con: Strange results ([here](https://gitlab.com/ezlab/busco/-/issues/378) and [here](https://gitlab.com/ezlab/busco/-/issues/335) for example), I tried running some samples with it and the output does not like to match with the general summary provided. I will stay with CheckM for now.
* [GunC](https://github.com/grp-bork/gunc): Python package for detection of chimerism and contamination in prokaryotic genomes ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02393-0))
* [MAGISTA](https://pubmed.ncbi.nlm.nih.gov/35248155/):  Accurate prediction of metagenome-assembled genome completeness by MAGISTA, a random forest model built on alignment-free intra-bin statistics 

## Datatest and comparison studies

* [CAMI](https://www.microbiome-cosi.org/cami): Critical Assessment of Metagenome Annotation 
* [CAMI2](https://www.nature.com/articles/s41592-022-01431-4): The second round
* [CAMISIM](https://github.com/CAMI-challenge/CAMISIM): Simulating metagenomes and microbial communities 

## Dereplication

* [Drep](https://github.com/MrOlm/drep): Rapid comparison and dereplication of genomes ([careful about the filters](https://github.com/MrOlm/drep/issues/129))

## Other tools and technologies

* [MINTIA](https://github.com/Bios4Biol/MINTIA): Metagenomic INsertT BIoinformatic Annotation 

## Assemblers related tools, studies and documentations

* [Reference-guided de novo assembly approach improves genome reconstruction for related species](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1911-6)
* [Exploring neighborhoods in large metagenome assembly graphs using spacegraphcats reveals hidden sequence diversity](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02066-4) [[github:spacegraphcats](https://github.com/spacegraphcats/spacegraphcats)]

## Binning related studies and documentations

* [Metagenomes Binning Using Proximity-Ligation Data](https://link.springer.com/protocol/10.1007%2F978-1-0716-1390-0_8)
* [Why genome completeness and contamination estimates are more complicated than you think](https://microbe.net/2017/12/13/why-genome-completeness-and-contamination-estimates-are-more-complicated-than-you-think/)