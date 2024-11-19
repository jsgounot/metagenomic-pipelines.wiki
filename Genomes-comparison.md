## Fasta / species rapid comparison

* [skani](https://github.com/bluenote-1577/skani): The last ANI tool designed by Jim. **Just use this for now**.
* [mash](https://github.com/marbl/Mash): The standard fast genome and metagenome distance estimation using MinHash.
* [bindash](https://github.com/zhaoxiaofei/BinDash): Fast and precise comparison of genomes and metagenomes (in the order of terabytes) on a typical personal laptop.
* [sourmash](https://sourmash.readthedocs.io/en/latest/): Another potential Mash successor. Allows containment and use kmer abundance to estimate species or reads abundance. Easier way to include new species to existing database.

### ANI to global alignment

While kmer based ANI calculation are important for large dataset, global alignments provide a more reliable values, especially for close genomes. To minimize the number of pairwise global alignments, we can use an approach similar to [drep](https://github.com/MrOlm/drep), like [this pipeline](https://github.com/jsgounot/SkANI2Mummer) that run SkANI and then Mummer4 for selected pair with ANI < X.

-------------

## Archive part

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

### About sourmash

This is a nice update to mash using SBT-minhash, including multiple features:
* Containment 
* Scalability
* You can update a previously built sketch
* There are multiple function such as reads classification 

Issue:
* [So far only one genome at a time](https://github.com/sourmash-bio/sourmash/issues/2069).

## Fasta / species finer comparison

* [FastANI](https://github.com/ParBLiSS/FastANI): Fast Whole-Genome Similarity (ANI) estimation. Slower than MinHash protocols
* [SKANI](https://github.com/bluenote-1577/skani): Accurate, fast nucleotide identity calculation for MAGs and databases
* [Mummer4](https://github.com/mummer4/mummer): Slow but more accurate
* [FASTGA](https://github.com/thegenemyers/FASTGA) - To test, might not be the best for bacterial genomes

[See also metagenome dereplication](https://github.com/jsgounot/metagenomic-pipelines/wiki/Metagenomic-Assembly#dereplication)

## Fasta / species rapid estimation

* [Refseq Masher](https://github.com/phac-nml/refseq_masher): Mash MinHash search your nucleotide sequences against a NCBI RefSeq genomes database 