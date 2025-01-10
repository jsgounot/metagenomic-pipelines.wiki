# List of tools that could be tested

- [ISeq](https://github.com/BioOmics/iSeq): GSA, SRA, ENA, DDBJ, and GEO database.

# SRA
 
## Simple way to retrieve fastq files directly from ENA

1. Download [fqq](https://github.com/pachterlab/ffq)

```
ffq -o [JSON_PATH] [IDENTIFIER(S)]
```

2. Download your fastq metadata

2.1. Search for your **study** (and not bioproject), that can be find looking at one specific and run the ffq command line:

```
ffq -o acclist.json ERP142384
```

2.2. Or you can search for you runs and retrieve accession list (`send to / File / accession list`) and generate a json runs metadata file from you accessions list:

```
ffq -o acclist.json SRR7585899 SRR7585900 SRR7585901
```

3. Download all reads using [axel](https://github.com/axel-download-accelerator/axel) and a simple python script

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

Depending of your file, this script might be more appropriate:

```python3
import json
import sys, os

CORES = 4
fname = 'path/to/your/file.json'

with open(fname) as f :
    jdata = json.load(f)

outdir = "download_srr"
os.makedirs(outdir, exist_ok=True)
idx = 1

for experiment in jdata:

    # some cleaning here if necessary
    # HERE IS JUST AN EXAMPLE - REMOVE IT IF YOU WANT TO DOWNLOAD ALL DATA
    if experiment["instrument_platform"] != "ILLUMINA" or experiment["library_strategy"] != "WGS":
        continue

    urls = experiment['fastq_ftp'].split(';')
    for url in urls:
        basename = os.path.basename(url)
        outfile = os.path.join(outdir, basename)
        
        if os.path.isfile(outfile):
            print ("File %s found, skip" %(outfile))
            continue

        cmdline = f'axel -a -n {CORES} -o {outfile} {url}'
        print (f'{idx}: {cmdline}')
        idx += 1
        
        # Unquote this once you've tested one of the command lines
        # os.system(cmdline)
```

> **Warning**
> If you use this script within a cluster job, you most likely want to replace the `-a` option to `--quiet`. Otherwise you will end up with a log file bigger than you reads data!!

## The other way

Using [sra toolkits](https://github.com/ncbi/sra-tools) and fasterq-dump.

# NCBI

## To download a list of accession

Use [NCBI dataset](https://www.ncbi.nlm.nih.gov/datasets/) like suggested [here](https://www.biostars.org/p/344959/). You have an online version but also a CLI which is fast, available [on conda](https://anaconda.org/conda-forge/ncbi-datasets-cli) and works well.

## To download species or genus specific genomes

You can do it with the dataset tool as well. I recommend using the `dehydrated` command line first as suggested in the [doc](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/how-tos/genomes/large-download/)

```
datasets download genome accession GCF_000001405.40 --dehydrated --filename human_GRCh38_dataset.zip
unzip human_GRCh38_dataset.zip -d my_human_dataset
datasets rehydrate --directory my_human_dataset/
```

That will first download the metadata without the genomes and then download the genomes file during the `rehydrate` process. Note that you can use `--gzip` with the rehydrate command, while the `download` command from dataset download genomes in plain fasta format.

Otherwise, [ncbi-genome-download](https://github.com/kblin/ncbi-genome-download): Scripts to download genomes from the NCBI FTP servers.

Example:

```
ncbi-genome-download --genera "Streptomyces coelicolor" bacteria
```

## To download NT

First download `nt` (nucl) or `nr` (prot) [here](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/). `nt` is 200Gb.

```bash
wget https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz
```

Then build the database

```bash
zcat nt.gz | makeblastdb -in - -dbtype nucl -out nt -title nt
```

# CAZY (Carbohydrate-Active enZYmes Database)

CAZY is database saved into a single file. There are 4 columns and each row correspond to a protein associated to a family.
1. The enzyme family
2. The domain
3. The organism name where it has been found
4. The Genbank ID

The idea here is to download the genbank IDs linked to the database file which can be further target with a blast approach or something like that.

## I. Vanilla installation

**1. Download the database and entrez**

```
wget www.cazy.org/IMG/cazy_data/cazy_data.zip
unzip cazy_data.zip
ln -s $(pwd)/ssd/biblio/cazy_data/cazy_data.txt .
```

**2. Download the proteins (snakemake)**

You have two choices:
- You can either download a pre-complete database but which might not be up-to-date [here](https://bcb.unl.edu/dbCAN2/download/)
- You can redownload the whole database using the snakemake under. **Warning**, using this snakemake use ``--core 1`` to comply with the number of requests which can be done at the same time. This might take a long time.

**If you choose to download the database yourself**

First download the entrez utility tool.

`conda install -c bioconda entrez-direct `

Then download all proteins.

```bash
while read -r protid; do
efetch -db protein -format fasta -id $protid | gzip >> cazy.prots.fa.gz
done < <(cut -f4 cazy_data.txt)
```

**Note**: Check that your database if complete at the end of the process.

You can then use the database to compare your proteins against it, using for example blastp or [diamond](https://github.com/bbuchfink/diamond).

## II. Other installation and usage

You can use the [dbcan](https://bcb.unl.edu/dbCAN2/) tool or server. Also see [this standalone](https://github.com/linnabrown/run_dbcan) `run_dbcan` tool. However I discourage usage of these tools for CAZY search only since it's basically only using an old version of the database and run diamond on this. You can easily reproduce the results (for CAZY) with [diamond](https://github.com/bbuchfink/diamond):

`diamond blastp -d CAZyDB.09242021.fa -e 1e-102 -q allprots.faa.gz -k 1 -p 16 -o diamond_out.tsv -f 6` 

## III. Other aspects

* [CazyBatchSearch](https://github.com/ericoporto/CazyBatchSearch):  A way to batch search the Carbohydrate-Active enZYmes Database using Python

# Using AWS CLI (version 1)

Download awscli either on their website or using conda:

```bash
mamba install -c conda-forge awscli
```

You may need credential for a bucket and create a profile:

```bash
aws configure --profile <PROFILE_NAME>
```

Put your preferences, ex `ap-southeast-1` for region and `JSON` for format.

You can list current profiles this way:
```bash
cat ~/.aws/credentials
```

You can then use the profile for queries:
```bash
aws s3 ls s3://<S3_BUCKET_NAME>/<PATH> --profile <PROFILE_NAME>
aws s3 cp <LOCAL_FILE> s3://<S3_BUCKET_NAME>/<PATH> --recursive --profile <PROFILE_NAME>
aws s3 sync <LOCAL_FILE> s3://<S3_BUCKET_NAME>/<PATH> --profile <PROFILE_NAME>
```