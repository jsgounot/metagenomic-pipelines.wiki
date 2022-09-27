## Fasta / species rapid comparison

* [mash](https://github.com/marbl/Mash): The standard fast genome and metagenome distance estimation using MinHash.
* [bindash](https://github.com/zhaoxiaofei/BinDash): Fast and precise comparison of genomes and metagenomes (in the order of terabytes) on a typical personal laptop. **Potential mash successor**.
* [sourmash](https://sourmash.readthedocs.io/en/latest/): Another potential Mash successor. Allows containment and use kmer abundance to estimate species or reads abundance. Easier way to include new species to existing database.

### About mash

The easy way to run mash, given a list of MAGs

Make the sketch

```bash
ls -d /absolute/path/to/your/fasta/*.fa > fasta.list.txt
mash sketch -l fasta.list.txt -p 8 -k 21 -s 10000 -o sketch.k21.s10000.msh
```

With two sketch files, run mash:

```bash
mash dist -p 8 -d 0.1 sketch.k21.s10000.number1.msh sketch.k21.s10000.number1.msh | gzip > dist.d01.tsv.gz
```

You can quickly retrieve the best result (the one with the minimum mash distance) with this command line:

```bash
zcat dist.d01.tsv.gz | sort -nk3 | head
```

## Fasta / species finer comparison

* [FastANI](https://github.com/ParBLiSS/FastANI): Fast Whole-Genome Similarity (ANI) estimation. Slower than MinHash protocols.

[See also metagenome dereplication](https://github.com/jsgounot/metagenomic-pipelines/wiki/Metagenomic-Assembly#dereplication)

## Fasta / species rapid estimation

* [Refseq Masher](https://github.com/phac-nml/refseq_masher): Mash MinHash search your nucleotide sequences against a NCBI RefSeq genomes database 