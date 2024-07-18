## Reads classifier

Classification tools aim to provide an accurate estimation of the species content based on one sample reads set, often associated with kmer comparison.

### Pipelines:

* [Nextflow tax profiler](https://nf-co.re/taxprofiler).

### Reviews :

* [Species classifier choice is a key consideration when analysing low-complexity food microbiome data](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0437-0)

### Main tools (short reads) :

* [Kraken2](http://ccb.jhu.edu/software/kraken2/) ([paper 1](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1891-0), [paper 2](http://genomebiology.com/2014/15/3/R46)) and [Bracken](http://ccb.jhu.edu/software/bracken/) ([paper](https://peerj.com/articles/cs-104/))
* [Metaphlan](https://huttenhower.sph.harvard.edu/metaphlan/) ([paper](https://doi.org/10.1101/2020.11.19.388223))
* [Kaiju](https://github.com/bioinformatics-centre/kaiju) ([paper](https://www.nature.com/articles/ncomms11257))
* [Sylph](https://github.com/bluenote-1577/sylph)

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
* You can probably just do a permanova analysis sometimes.

#### Paper examples:
* [Using a simple Spearman’s rank correlation analysis](https://www.nature.com/articles/s41598-021-01002-1)

### Correlation between genome (or any feature from your abundance analysis)

#### Tools:
* [FastSPAR](https://github.com/scwatts/FastSpar): Rapid and scalable correlation estimation for compositional data 

## Kraken specific 

### Generate a database based on NCBI

[Official guide here](https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown#custom-databases).

List of the command lines:
```bash
nohup kraken2-build --download-library bacteria --db bacteria --threads 2 &
kraken2-build --download-taxonomy --db bacteria
# python downloadfsacc.py
for fname in downloadfsacc/*.fna; do kraken2-build --add-to-library $fname -db bacteria; done
kraken2-build --build --db bacteria 
tar --exclude */library -cvf bacteria.tar.gz bacteria
```

If `kraken2` crashes, there are a couple of changes you might need to do with the `kraken2` files:
1. Edit the `rsync_from_ncbi.pl` file ([link](https://github.com/DerrickWood/kraken2/issues/518#issuecomment-955592369))
2. Edit the `download_taxonomy.sh` to only keep `gb` and `wgs` in the subsection loop (maybe depend of your kraken version)

### Notes

`kraken2-build --download-library` downloads all genomes found in `assembly_summary.txt` for which assembly quality is `complete` or `genome`. This means that you can have NCBI assemblies for a specific taxid but genomes will not be added to the library. You can download all genomes for one specific taxid with this script (e.g _F. saccharivorans_ - taxid = [1150298](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=1150298)) 

with `downloadfsacc.py`:
```python
import pandas as pd
import os

fname = 'bacteria/library/bacteria/assembly_summary.txt'

with open(fname) as f:
    l = next(f)
    l = next(f)

n = l[2:].strip().split()
df = pd.read_csv(fname, sep='\t', names=n, error_bad_lines=False, comment='#')
df = df[(df['taxid'] == 1150298) & (~ df['ftp_path'].isnull())]

for url in df['ftp_path']:
    url = url + '/' + os.path.basename(url) + '_genomic.fna.gz'
    outfile = os.path.join('downloadfsacc', os.path.basename(url))
    cmdline = f'wget {url} -O {outfile}'
    os.system(cmdline)

    cmdline = f'gunzip {outfile}'
    os.system(cmdline)

    clean = outfile[:-6] + 'clean.fna'
    with open(outfile[:-3]) as f:
        with open(clean, 'w') as o:
            for line in f:
                if line.startswith('>'):
                    line = '>kraken:taxid|1150298|' + line[1:]
                o.write(line)

    os.remove(outfile[:-3])
```