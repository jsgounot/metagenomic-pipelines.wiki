### Some documentations for reads manipulation

* [Calculating percentage of reads mapped to a reference genome](https://www.biostars.org/p/335579/)
* [Counting the number of reads in a BAM file](https://qnot.org/2012/04/14/counting-the-number-of-reads-in-a-bam-file/)
* [Sequence Alignment/Map Format Specification](https://samtools.github.io/hts-specs/SAMv1.pdf)
* [PySam doc with reference to CIGAR](https://pysam.readthedocs.io/en/latest/api.html#pysam.AlignedSegment.get_cigar_stats)
* [SAM and BAM filtering oneliners](https://gist.github.com/davfre/8596159)
* [Running BamTools Commands](https://hcc.unl.edu/docs/applications/app_specific/bioinformatics_tools/data_manipulation_tools/bamtools/running_bamtools_commands/)
* [BamTools Toolkit Tutorial](https://raw.githubusercontent.com/wiki/pezmaster31/bamtools/Tutorial_Toolkit_BamTools-1.0.pdf)

### Filter reads with bamtools filter

An example to clean reads based on alignment length and number of mismatches:

```bash
bamtools filter -tag "NM:<3" -in {bamfile}
```

Note that while NM is usually defined as the number of mismatches, it's actually the number of differences (mismatches plus inserted and deleted bases) between the sequence and the reference ([samtools manual](https://samtools.github.io/hts-specs/SAMtags.pdf)). **This definition may vary between softwares**.

### Extract the number of reads

One classic way to extract alignment information is using `samtools flagstat`:

```
samtools flagstat {bamfile}
```

The issue with this command line is that flagstat considers each multi mapping (same reads but with different alignments) as a single read. To extract the exact number of unique reads in your bamfile:

```
samtool view {bamfile} | cut -f 1 | sort -u  | wc -l
```

### Filter reads with [pysam](https://pysam.readthedocs.io/en/latest/api.html)

A simple example using pysam to filter reads based on alignment size and prc of mismatches.

```python3
import argparse
import pysam
import sys

parser = argparse.ArgumentParser()
parser.add_argument("--min_coverage", dest="min_coverage", default=0.8, type=float, help="a minimum read coverage [0,1] (default: 0.8)", required=False)
parser.add_argument("--min_identity", dest="min_identity", default=0.9, type=float, help="a minimum alignement identity [0,1] (default: 0.9)", required=False)
parser.add_argument("--input", dest="input", default="-", type=str, help="input file (default: stdin)", required=False)
parser.add_argument("--output", dest="output", default="-", type=str, help="output file (default: stdout)", required=False)

args = parser.parse_args()

pass_count = 0
fail_count = 0

idthreshold = 1 - args.min_identity
bamfile = pysam.AlignmentFile(args.input, "rb")
outfile = pysam.AlignmentFile(args.output, "wb", template=bamfile)

for read in bamfile.fetch(until_eof=True):
    if read.infer_query_length() != None and read.is_proper_pair:
        len_ops, num_ops = read.get_cigar_stats()
        # (M + I + D / read_length) and NM / (M + I + D)
        mid = sum(len_ops[0:3])
        if mid / read.infer_read_length() >= args.min_coverage and len_ops[10] / mid <= (1-args.min_identity):
            outfile.write(read)

bamfile.close()
outfile.close()
```

### Basic reads stats using [bionumpy](https://bionumpy.github.io/bionumpy/menu.html)

Done on version 0.2.11, 3 time faster than my regular python code. This is a version that capture all individual bases, check out code under for a more useful implementation.

```python3
from collections import Counter
import bionumpy as bnp
import numpy as np

counter_array = lambda array: Counter(dict(zip(* np.unique(array, return_counts=True))))

with bnp.open(fname) as f:
    quality = Counter()
    size    = Counter()

    for chunk in f:
        quality += counter_array(chunk.quality)
        size    += counter_array(chunk.sequence.shape[1])
    
print (quality, size)
```

**Better implementation and important note on read quality**

Mean **read** quality is **not** the mean of its Q scores, [as explained here](https://gigabaseorgigabyte.wordpress.com/2017/06/26/averaging-basecall-quality-scores-the-right-way/). You first need to transform your QScore to base-calling error probabilities and re-encode your mean probability to a QScore. Here is an implementation with pandas:

```python
import numpy as np
import bionumpy as bnp
import pandas as pd

df = []

fname = './data/test.fastq.gz'
with bnp.open(fname) as f:
    
    for chunk in f:

        # Average basecall quality of a read
        p = 10 ** (chunk.quality / -10)
        p = -10 * np.log10(np.mean(p, axis=1))

        df.append(pd.DataFrame(
            {
                'names': [str(e) for e in chunk.name],
                'length': chunk.sequence.shape[1],
                'quality': p
            }
        ))

df = pd.concat(df)
df
```

**Similar to read quality, mean dataset quality must be processed the same way**. Therefore, mean read**s** quality is:

```python
-10 * np.log10(np.mean((10 ** (df['quality'] / -10))))
```

### QScore basic manipulation

- [Illumina explanation](https://www.illumina.com/documents/products/technotes/technote_Q-Scores.pdf)
- [Another webpost](https://labs.epi2me.io/quality-scores/)

```python3
import math

def error_prob_2_qscore(error_prob):
    return -10 * math.log10(error_prob)

def qscore_2_error_prob(qscore):
    return pow(10, (-qscore / 10))

def basecall_accuracy(error_prob):
    return f'{100 - (error_prob * 100)}%'

basecall_accuracy(qscore_2_error_prob(30))
```
### Efficient bam window depth using python

```python
import sys, subprocess, io
import pandas as pd

def process_chunk(sdf, windowsize):
	sdf['window'] = (sdf['position'] - 1) // windowsize
	sdf = sdf.groupby(['contig', 'window'])['depth'].agg(['size', 'sum']).reset_index()
	sdf.columns = ['contig', 'window', 'npos', 'sum_depth']
	return sdf.reset_index()

def make_depth_window(bamfile, windowsize=10000):
	cmdline = f'samtools depth -aa {bamfile}'
	sp = subprocess.Popen(cmdline.split(), stdout=subprocess.PIPE)
	sio = io.TextIOWrapper(sp.stdout)
	names = ['contig', 'position', 'depth']
	iterator = pd.read_csv(sio, sep='\t', names=names, iterator=True, chunksize=100000)
	df = pd.concat(process_chunk(sdf, windowsize) for sdf in iterator)
	df = df.groupby(['contig', 'window'])['npos', 'sum_depth'].sum()
	df['mcov'] = df['sum_depth'] / df['npos']
	return df.reset_index()

bamfile = sys.argv[1]
try: windowsize = int(sys.argv[2])
except IndexError: windowsize = 10000
df = make_depth_window(bamfile, windowsize)
print (df)
```

### Reads simulation

Tools:
* [pbsim3](https://github.com/yukiteruono/pbsim3) [pacbio]
* [badreads](https://github.com/rrwick/Badread) [nanopore]
* [art](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm) [illumina]
* [insilicoseq](https://github.com/HadrienG/InSilicoSeq) [illumina but w/o insert size param]
* [hifi simulation using bbmap - from hifiasm](https://github.com/chhylp123/hifiasm/issues/33) [hifi]