### Quick genomes annotation

Available tools:
* [Prokka](https://github.com/tseemann/prokka)
* [Prodigal](https://github.com/hyattpd/Prodigal)
* [Bakta](https://github.com/oschwengers/bakta)
* [Galba](https://github.com/Gaius-Augustus/GALBA) [eukaryotic]

[A review of multiple tools](https://academic.oup.com/bioinformatics/article/38/5/1198/6454948) [March 2022].
[Regarding pseudo-genes](https://bitsandbugs.org/2024/11/12/comparison-of-pseudogene-finding-software/).

### Pathway analysis

Functional pathway analysis based on protein / genes orthologs **or** reads mapping. Some database can be used in both ways (for example one can blast MAGs or map reads against the KEGG gene database). Some methods such as Humann3 are reads only. A more classical way is to annotate your genome / MAGs and use annotations output as proxy for pathway reconstruction.

Note that there are several database:
* [KEGG pathway](https://www.genome.jp/kegg/) [**KO** identifier] which is the most common but is not free anymore
* [MetaCyc pathway](https://metacyc.org/) [**EC** identifier]: MetaCyc is a curated database of experimentally elucidated metabolic pathways from all domains of life
* [SEED subsystem](https://www.theseed.org/wiki/SEED_Viewer_Manual/Subsystems) [**FIG** identifier]

### Quick analysis with a single genome

You can use [rast server](https://rast.nmpdr.org/) for a single genome (need to sign up first).

### KEGG analysis

Most of the publications are based on the [KEGG database](https://www.genome.jp/kegg/), however this one became [subscription only](https://www.kegg.jp/kegg/download/) (2,000 USD year) and I don't know if all teams publishing KEGG data are either using a legit KEGG database, an old database before it comes to subscription only, found another way to scrap the data.

You have a [REST API](https://www.kegg.jp/kegg/rest/keggapi.html) which can be used with [biopython](https://biopython.org/docs/1.75/api/Bio.KEGG.REST.html), but using the API to scrap all genes data does not seem appropriate. Moreover, my first attempts (might be wrong) were not convincing, example:

```
list(REST.kegg_get("ptr:471255"))
# this gene exist
r = list(REST.kegg_find("genes", "ptr"))
# we retrieve all genes of the organism code "ptr"
[e for e in r if "471255" in e]
# return an empty list
```

**Tools linked to reads mapping**:
* [RAPSearch](https://github.com/zhaoyanswill/RAPSearch2) used to look against KEGG database [[see here](https://www.nature.com/articles/s41586-021-03663-4)] - Reads mapping againt the genes database.
* [MicrobeCensus](https://github.com/snayfach/MicrobeCensus) used to adjust KEGG results for average genome size [[see here](https://www.nature.com/articles/s41586-021-03663-4)] for reads mapping approach.

**Tools linked to KO results analysis**:
* [mRoast](https://rdrr.io/bioc/limma/man/roast.html): Differential abundance of KOs was further summarized at the module and pathway levels using (lima - R package)
* **[FuncTree](https://bioviz.tokyo/functree/)** [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0126967): Looks really nice to use, project a tree based on KEGG results. I've found a way (to finish) to use humann results in the same way based on metacyc hierarchy data.
* [clusterProfiler 4.0](https://www.sciencedirect.com/science/article/pii/S2666675821000667): A universal enrichment tool for interpreting omics data ([github](https://github.com/YuLab-SMU/clusterProfiler))

### Reads based methods:

* [Humann3](https://huttenhower.sph.harvard.edu/humann/) [github](https://github.com/biobakery/humann) which [can be used later](https://forum.biobakery.org/t/maaslin2-with-metagenome-inference/2050) with [Maaslin2](https://github.com/biobakery/Maaslin2)
* MH is currently working on a H3 version which is faster with up-to-date database.

### Annotations based methods:

Potential tools or pipelines:
* [RAST](https://docs.patricbrc.org/cli_tutorial/rasttk_getting_started.html) from patric toolkit. This is the same team which run [ModelSeed](https://modelseed.org/), however MS is a web-service only tool.
* [Prokka](https://github.com/tseemann/prokka) is a simple and fast genome annotation software which gave (not all the time) pathway annotations.
* [DRAM](https://github.com/shafferm/DRAM): A tool for the annotation and curation of function for microbial and viral genomes (**should be tested**)
* [MetaEuk](https://github.com/soedinglab/metaeuk): Sensitive, high-throughput gene discovery and annotation for large-scale eukaryotic metagenomics 

Not very convincing tools:
* [enrichM](https://github.com/geronimp/enrichM) but is [bugged](https://github.com/geronimp/enrichM/issues/125)
* [gapseq](https://github.com/jotech/gapseq) : Take 4 hours to run the pipeline on one single MAG
* [carveme](https://github.com/cdanielmachado/carveme) : [Need to use](https://carveme.readthedocs.io/en/latest/usage.html) the [IBM academic initiative](https://academic.ibm.com/a2mt/email-auth) to use this ([CPLEX](https://www.ibm.com/docs/en/icos/12.7.1.0?topic=cplex-setting-up-python-api)). [See this](https://www.nature.com/articles/s41559-022-01936-3) as well.

### Post prediction tools:

* Results can be further refined using [MinPath](https://github.com/mgtools/MinPath). For all tools, be sure to verify whether complete of partial pathways are reported. For example, MinPath does report both complete **and partial** pathways.
* [mlLGPR](https://github.com/hallamlab/mlLGPR): multi-label Logistic reGression for Pathway pRediction

### Auxotrophies identification

* [AuxoFind](https://github.com/yseif/AuxoFind): A COBRApy application for the prediction of nutrient requirements using a list of absent/disrupted genes.

### Carbohydrate-Active enZYmes Database (CAZY)

A major database which can be used for gut metagenome for example.
See [here](https://github.com/jsgounot/metagenomic-pipelines/wiki/Database-download-and-usage#cazy-carbohydrate-active-enzymes-database) for how to download and use the database. 

### Other reading

* [A Parsimony Approach to Biological Pathway Reconstruction/Inference for Genomes and Metagenomes](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465)

### Other tools to test (maybe)

* [RAPSearch](https://github.com/zhaoyanswill/RAPSearch2) used to look against KEGG database [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [MicrobeCensus](https://github.com/snayfach/MicrobeCensus) used to adjust KEGG results for average genome size [[see here](https://www.nature.com/articles/s41586-021-03663-4)]
* [mRoast](https://rdrr.io/bioc/limma/man/roast.html): Differential abundance of KOs was further summarized at the module and pathway levels using (lima - R package)
* **[FuncTree](https://bioviz.tokyo/functree/)** [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0126967): Looks really nice to use, project a tree based on KEGG results.

### Statistical analyses

* [ runEnrichmentAnalysis: Feature Set Enrichment Analysis ](https://rdrr.io/bioc/MOFA/man/runEnrichmentAnalysis.html)