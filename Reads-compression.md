Reads compression for storage. I need a tool which allows better compression that gzip.

Several aspects to consider:
* Speed and compression rate
* Lossless option
* Reliable tool
* Should be able to handle both short and long reads
* Should be able to handle fastq.gz input
* Ability to produce the same exact output for safety check (using zcmp or cmp)

### Reviews :

* [This (old) subject on biostar](https://www.biostars.org/p/163645/)

### Tested tools :

#### [lfqc](https://github.com/mariusmni/lfqc) **[bad]**

- Never ending decompression with my test data.
- [Issues with some reads](https://github.com/mariusmni/lfqc/issues/5)

#### [Alapy](https://github.com/ALAPY/alapy_arc) **[bad]**

- Private code and ALAPY no longer exist
- Free version is limited to one instance running at one time

#### [Spring](https://github.com/shubhamchandak94/Spring) **[looks good]**

- Fulfill almost everything
- Have a conda repository

I produced a [Snakemake pipeline](https://github.com/jsgounot/BioScripts/tree/main/SpringCompression) for this. 

**About NanoSpring**

This tool has a brother for Nanopore reads: [NanoSpring](https://github.com/qm2/NanoSpring). Note that NanoSpring compress only sequences and not header or quality score, which is very weird to me.

I tried with one file:
- Fastq.gz: 12G
- Fastq.gz (with only sequences): 3.5G
- NanoSpring: 2G

Note that NanoSpring took about **12H** with **16CPUs** to be able to produce the compressed file. Decompression is very fast (<2m).

### **Not** tested tools :

* [LFastqC](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0224806) [github](https://github.uconn.edu/sya12005/LFastqC)
* [MZPAQ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6547476/)

### Comparing two fastq

The fastest way is to simply use `cmp` or `zcmp` (this might be important since two compressions of the same file with different compression levels can lead to difference with `cmp`). Note that both of your files must be ordered in the same way, which mean that the order must be conserved.

Since the fastq file can have optional elements ([line3](https://en.wikipedia.org/wiki/FASTQ_format#Format)), two fastq files might bitwise differ using `cmp` but still bit the same. This is a potential output which can arise with Spring which remove the identifier after the `+`. One way to still compare them, which is computer expensive, is to do the comparison without this line :

```
awk '(NR%4!=3)' <(gzip -dc read1.fastq.gz) | gzip > read1.awked.fastq.gz
awk '(NR%4!=3)' <(gzip -dc read2.fastq.gz) | gzip > read2.awked.fastq.gz
zcmp read1.awked.fastq.gz read2.awked.fastq.gz
```