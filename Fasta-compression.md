Compression of fasta file is as expected a very well-studied field with a lot of options.
We can roughly set some main aspects when considering fasta compression tool:
* Whether you're interested to compress only one fasta or a large number
* What kind of organism, the type of sequence (genes, genomes) and the quality (MAGs, scaffold, chromosome)
* Need of a reference genome or not for compression and decompression
* Speed vs compression ratio

## Multi-fasta compression

One important factor to consider is the composition of your dataset: Same species or not? Compression of a bunch of strains from the species is not the same thing than compressing a dataset of different species.

Very limited list of recent tools:
* [GDC 2: Compression of large collections of genomes](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4479802/): Genome must be good quality
* [AGC: Assembled Genomes Compressor](https://github.com/refresh-bio/agc): Lower quality must reference genome needed
* [GeCo3: Efficient DNA sequence compression with neural networks](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7657843/): Good but slow
* [MBGC: Multiple Bacteria Genome Compressor](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8848312/): My personal favorite 

From my very limited experimentation, MBGC is the fastest (multi-threadable), available on conda an show the best compression ratio. It also allows you to uncompress using a pattern.

|        | Dataset1 (58 strains) | Dataset2 (200 strains) |
|--------|-----------------------|------------------------|
| Raw    | 220M                  | 976M                   |
| Tar.gz | 67M                   | 299M                   |
| AGC    | 42M                   | 60M                    |
| MBGC   | 9.4M                  | 12M                    |

**Compression using MBCG**

Conda install
```
mamba install -c bioconda mbgc 
```

Usage
```
ls -d path/to/your/fasta > seqs.merged.flist.txt
mbgc -c {mode} -t {threads} flist.txt archive.mbgc
```

## Single fasta compression

Three main options:
* Raw fasta without compression
* Gzipped fasta
* 2bit compression ([this](https://anaconda.org/bioconda/ucsc-fatotwobit) and [this](https://anaconda.org/bioconda/ucsc-twobittofa))

### Comparison

Using a 1000 metagenome sequences.

|           | Raw  | Gz   | 2bit |
|-----------|------|------|------|
| Sequences | 3.6G | 1.1G | 889M |
| Tar       | 1.1G | 1.1G | 866M |

Gzip compression level 9 has been used. 

### F2Bit example code 

Fast 2bit compression of all fasta within a directory with [parallel](http://manpages.ubuntu.com/manpages/artful/man1/parallel.1.html) and [pigz](https://zlib.net/pigz/) with 16 cores:

```
ls -1 yourdir/*.fa | parallel --jobs 16 --max-args 1 faToTwoBit {1} {1}.2bit
tar cf - yourdir/*.2bit | pigz -9 -p 16 > yourdir.tar.gz
rm yourdir/*.2bit
```

### Reads

* [Why Is Gzip Compression Of Fasta Less Efficient Than 2Bit?](https://www.biostars.org/p/69752/)

### Not tested

* [DELIMINATE—a fast and efficient method for loss-less compression of genomic sequences: Sequence analysis ](https://academic.oup.com/bioinformatics/article/28/19/2527/289087)
* [NAF](https://github.com/KirillKryukov/naf): **You should look at this**.