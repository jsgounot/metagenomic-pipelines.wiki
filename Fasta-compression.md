Fasta file compression for storage purpose. Three main options:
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