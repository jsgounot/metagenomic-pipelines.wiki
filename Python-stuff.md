A page where I just write down nice python stuff I want to remember

A nice general [cheat sheet](https://gto76.github.io/python-cheatsheet/).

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