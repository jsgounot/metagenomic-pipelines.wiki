**Author** : Jean-Sebastien GOUNOT

### Summary :

Functional pathway analysis based on protein / genes orthologs **or** reads mapping. While some database can be used in both way, for example on can blast MAGs or map reads against the KEGG gene database, some methods such as Humann3 are reads only, and other genes annotations methods outputs pathway annotations.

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
* [mRoast](https://rdrr.io/bioc/limma/man/roast.html): Differential abundance of KOs was further summarized at the module and pathway levels using (lima - R package)
* **[FuncTree](https://bioviz.tokyo/functree/)** [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0126967): Looks really nice to use, project a tree based on KEGG results.
* [clusterProfiler 4.0](https://www.sciencedirect.com/science/article/pii/S2666675821000667): A universal enrichment tool for interpreting omics data [github](https://github.com/YuLab-SMU/clusterProfiler)

### Reads methods:

Otherways is to use different functional database to map data, such as [RAST]
