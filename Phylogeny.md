# Tree builder

* [IQTree](http://www.iqtree.org/) and the python binding [here](https://github.com/iqtree/piqtree).
* [fastree](http://www.microbesonline.org/fasttree/)
* [raxml-ng](https://github.com/amkozlov/raxml-ng)

# Genome phylogenetic placement

Phylogenetic placement / or identification of your MAGs.

### Main tools :

* [GTDB Tk](https://github.com/Ecogenomics/GTDBTk)

### Tools that could be tested instead:

* [CAT_pack](https://github.com/MGXlab/CAT_pack)

***

## GTDBTk [`classify_wf`](https://ecogenomics.github.io/GTDBTk/commands/classify_wf.html)

[Conda installation](https://ecogenomics.github.io/GTDBTk/installing/bioconda.html)

Use the GTDB database and pplacer to realize a careful placement of your sequences. Will also produce dereplication information using FastANI. Need a [GTDB database](https://data.gtdb.ecogenomic.org/releases/) to work.

## Technical note (**current version of GTDBtk**)

Now GTDBTK takes less than 32Gb of memory.

Command line is:

```
gtdbtk classify_wf --genome_dir inputsdir/ --out_dir outdir/ --cpus 48 --extension fa --mash_db outdir/mash.db
```

The mash database will be automatically created if it does not exist. It can be reused between different runs. It weight more or less 1.7Gb right now (r214). It is normal than GTDBTK does not place all genomes now, but rely on mash + fastANI to make the run faster.

## Technical note (**older version of GTDBtk**)

This tool uses [pplacer](https://github.com/matsen/pplacer) with the GTDB database, which leads to a very good placement but also require a lot of memory to store the complete phylogenetic tree (around 160Gb). An option allows to bypass this memory requirement by using a scratch dir where the database will be saved on disk and used like RAM : This is **EXTREMELY** ineffective and should be avoid. If possible, just use a r5.8xlarge AWS instance (256Gb memory). 

For very large MAGs set, since `classify_wf` is able to skip parts with pre-existing data, you can first run the pipeline with more cpus and less memory, stop the pipeline at the beginning of the pplacer analysis and relaunch the pipeline with the r5 machine. This way, I'm able to process ~ 3,000 MAGs in 6 hours. For comparison, using the scratch dir, I stopped the pipeline after 48 hours during which only 1,200 MAGs were processed.

Command line use for the r5 instance :

```
gtdbtk classify_wf --genome_dir genomes/ --out_dir outdir/ --cpus 32 --pplacer_cpus 32 --extension fa
```

## Post treatment

I pushed some scripts which could be useful for post-processing analyses [here](https://github.com/jsgounot/BioScripts/tree/main/GTDBTk). But this is a short snippet to parse results tables:

```python3
fname = 'gtdbtk.bac120.summary.tsv'
bac = pd.read_csv(fname, sep='\t')

fname = 'gtdbtk.ar53.summary.tsv'
arc = pd.read_csv(fname, sep='\t')

df = pd.concat((arc, bac))

def getspecies(cl):
    if cl.startswith('Unclassified'): return 'Unclassified'
    cl = dict(e.split('__') for e in cl.split(';'))
    return cl.get('s', 'Unclassified')   

df['species'] = df['classification'].apply(getspecies)
print (df)
```