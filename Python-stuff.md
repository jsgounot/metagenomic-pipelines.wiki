A page where I just write down nice python stuff I want to remember

A nice general [cheat sheet](https://gto76.github.io/python-cheatsheet/).

### Some color palettes

#### Number 1
- ![#000000](https://placehold.co/15x15/000000/000000.png) `#000000`
- ![#E69F00](https://placehold.co/15x15/E69F00/E69F00.png) `#E69F00`
- ![#56B4E9](https://placehold.co/15x15/56B4E9/56B4E9.png) `#56B4E9`
- ![#009E73](https://placehold.co/15x15/009E73/009E73.png) `#009E73`
- ![#F0E442](https://placehold.co/15x15/F0E442/F0E442.png) `#F0E442`
- ![#0072B2](https://placehold.co/15x15/0072B2/0072B2.png) `#0072B2`
- ![#D55E00](https://placehold.co/15x15/D55E00/D55E00.png) `#D55E00`
- ![#CC79A7](https://placehold.co/15x15/CC79A7/CC79A7.png) `#CC79A7`

```python3
cpal = ['#000000', '#E69F00', '#56B4E9', '#009E73', '#F0E442', '#0072B2', '#D55E00', '#CC79A7']
```

#### Number 2

- ![#626CB2](https://placehold.co/15x15/626CB2/626CB2.png) `#626CB2`
- ![#EF573E](https://placehold.co/15x15/EF573E/EF573E.png) `#EF573E`
- ![#43BB91](https://placehold.co/15x15/43BB91/43BB91.png) `#43BB91`
- ![#8B69AE](https://placehold.co/15x15/8B69AE/8B69AE.png) `#8B69AE`
- ![#F9A05C](https://placehold.co/15x15/F9A05C/F9A05C.png) `#F9A05C`
- ![#48C6E7](https://placehold.co/15x15/48C6E7/48C6E7.png) `#48C6E7`

```python3
cpal = ['#626CB2', '#EF573E', '#43BB91', '#8B69AE', '#F9A05C', '#48C6E7']
```
### Easy concurrent threads

In this case I tried to make a Counter of list of kmer stored in multiple files. A thread is create for each file which parse and create a counter. The concurrent executor take care of taking each result whenever it's done and merge it to the main counter. [More here](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.ProcessPoolExecutor).

```python3
import concurrent.futures
import gzip
from collections import Counter

fnames = snakemake.input

def get_counter(fname):
	print (f'Read file {fname}')
	with gzip.open(fname) as f:
		return Counter(line.strip() for line in f)

main_counter = Counter()

with concurrent.futures.ProcessPoolExecutor() as executor:
	for counter in executor.map(get_counter, fnames):
		main_counter += counter

main_counter = Counter(main_counter.values())

with open(snakemake.output[0], 'w') as f:
	for key in sorted(main_counter):
		f.write(f'{key}\t{main_counter[key]}\n')
```

### Easy python fasta parser

```python3
from itertools import groupby

def fasta_iter(fname):
    keyfun = lambda line: line[0] == '>'
    with open(fname) as f:
        faiter = (x[1] for x in groupby(f, keyfun))
        for header in faiter:
            header = next(header)[1:].strip()
            seq = ''.join(s.strip() for s in next(faiter))
            yield header, seq
```