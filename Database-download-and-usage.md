# SRA

## Simple way to retrieve fastq files directly

1. Download [fqq](https://github.com/pachterlab/ffq)
2. One the SRA website, search for you runs and retrieve accession list (`send to / File / accession list`)
3. Generate a json runs metadata file from you accessions list

```
ffq -o [JSON_PATH] [SRRS]
```

4. Download all reads using [axel](https://github.com/axel-download-accelerator/axel) and a simple python script

```python3
import json
import sys, os

CORES = 4
fname = sys.argv[1]

with open(fname) as f :
    jdata = json.load(f)

outdir = "download_srr"

for srrid, srrinfo in jdata.items():
    for finfos in srrinfo.get("files", []):
        url = finfos.get("url", None)
        basename = os.path.basename(url)

        os.makedirs(outdir, exist_ok=True)
        outfile = os.path.join(outdir, basename)
        if os.path.isfile(outfile):
            print ("File %s found, skip" %(outfile))
            continue

        cmdline = "axel -a -n %i -o %s %s" %(CORES, outfile, url)
        # print (cmdline)
        os.system(cmdline)
```

## The other way

Using [sra toolkits](https://github.com/ncbi/sra-tools) and fasterq-dump.

# NCBI

[ncbi-genome-download](https://github.com/kblin/ncbi-genome-download): Scripts to download genomes from the NCBI FTP servers.

Example:

```
ncbi-genome-download --genera "Streptomyces coelicolor" bacteria
```

# CAZY (Carbohydrate-Active enZYmes Database)

CAZY is database saved into a single file. There are 4 columns and each row correspond to a protein associated to a family.
1. The enzyme family
2. The domain
3. The organism name where it has been found
4. The Genbank ID

The idea here is to download the genbank IDs linked to the database file which can be further target with a blast approach or something like that.

**1. Download the database and entrez**

```
wget www.cazy.org/IMG/cazy_data/cazy_data.zip
unzip cazy_data.zip
ln -s $(pwd)/ssd/biblio/cazy_data/cazy_data.txt .
```

`conda install -c bioconda entrez-direct `

**2. Download the proteins (snakemake)**

You have two choices:
- You can either download a pre-complete database but which might not be up-to-date [here](https://bcb.unl.edu/dbCAN2/download/)
- You can redownload the whole database using the snakemake under. **Warning**, using this snakemake use ``--core 1`` to comply with the number of requests which can be done at the same time. This might take a long time.

```python3
# Snakemake for CAZY genbank files download
# Download database first: wget www.cazy.org/IMG/cazy_data/cazy_data.zip

fname = 'cazy_data.txt'
bucket_size = 500

with open(fname) as f:
    pids = sorted({line.strip().split('\t')[3]
           for line in f})

print (len(pids), 'proteins to download')

buckets = [pids[i:i + bucket_size]
          for i in range(0, len(pids), bucket_size)]

buckets = {idx: bucket for idx, bucket in enumerate(buckets)}

rule all:
    input:
        'cazy_proteins.fasta.gz'

rule download_bucket:
    output:
        temp('buckets/{bid}.fasta.gz')
    params:
        gids = lambda wildcards: buckets[int(wildcards.bid)],
        tmp = 'buckets/{bid}.tmp.fasta'
    script:
        'snakemake.write.bucket.py'

rule fuse_buckets:
    input:
        expand('buckets/{bid}.fasta.gz', bid=list(buckets.keys()))
    output:
        'cazy_proteins.fasta.gz'
    shell:
        'cat {input} > {output}'
```

```python3
# snakemake.write.bucket.py

import os

gids = snakemake.params.gids
tmp = snakemake.params.tmp
outfile = snakemake.output[0]
subfile = outfile[:-3]

for gid in gids:

    attempt = 0
    while True:
        attempt += 1
        if attempt == 5:
            raise Exception('Too many attempt to download genbank id %s' %(gid))

        cmdline = 'efetch -db protein -format fasta -id "%s" > %s' %(gid, tmp)
        os.system(cmdline)

        if os.stat(tmp).st_size == 0:
            continue

        cmdline = 'cat %s >> %s' %(tmp, subfile)
        os.system(cmdline)
        break

cmdline = 'gzip ' + subfile
os.system(cmdline)

if os.path.isfile(tmp):
    os.remove(tmp)
```