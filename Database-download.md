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