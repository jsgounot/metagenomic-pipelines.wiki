**Under construction**

## From Kraken data using [skbio](http://scikit-bio.org/docs/0.5.0/diversity.html)

Based on multiple Bracken reports, here using UHGG database.

### Alpha diversity

First we read the bracken reports with the idea that you have a file tree like this: `reports/sampleid/bracken.report.tsv`

```python3
import os, glob
import pandas as pd

fnames = 'reports/*/bracken.report.tsv'
fnames = glob.glob(fnames)

df = []
for fname in fnames:
    sample = os.path.basename(os.path.dirname(fname))
    sdf = pd.read_csv(fname, sep='\t', names=names)
    sdf['sample'] = sample
    df.append(sdf)
    
df = pd.concat(df)
df.head()
```

Now we can clean the dataframe, with a minimum abundance value of 0.05 and the rank (**which might change for your db**). We then produce a matrix which will be used as an input to calculate sample diversity.

```python3
from skbio.diversity import alpha_diversity

sdf = df[(df['abundance'] > 0.05) & (df['rank'] == 'R7')]

sdf = pd.pivot_table(sdf, index='sample', columns='taxid', values='#assigned', fill_value=0)

shannon = alpha_diversity('shannon', sdf.values, sdf.index).rename('Shannon').reset_index()
simpson = alpha_diversity('simpson', sdf.values, sdf.index).rename('Simpson').reset_index()

adiv = shannon.merge(simpson, on='sample')
adiv.head()
```

Simpson is less sensitive to difference in taxa richness. So if you expect that your samples vary drastically with richness, then you might want to go with Simpson. Anyway you could do both and compare results.

### Beta diversity

There are multiple way to calculate beta diversity, you could go for UniFrac (available in [skbio](http://scikit-bio.org/docs/0.5.0/generated/skbio.diversity.beta.html#module-skbio.diversity.beta)) or use more common distance metrics available in [scipy pdist](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html#scipy.spatial.distance.pdist). In this example, I will use Bray-Curtis from scipy.

Using the same dataframe produced for the alpha diversity.

```python3
from scipy.spatial.distance import pdist, squareform

# We reapply filters
sdf = df[(df['abundance'] > 0.05) & (df['rank'] == 'R7')]

sdf = pd.pivot_table(sdf, index='taxid', columns='sample', values='abundance', fill_value=0)
sdf = pd.DataFrame(squareform(pdist(sdf.T.values, 'braycurtis')), index=sdf.columns, columns=sdf.columns)
sdf.head()
```

We then clean the matrix to remove duplicates

```python3
sdf = sdf.melt(ignore_index=False)
sdf.columns = ['sample2', 'correlation']
sdf = sdf.reset_index()

pair_name = lambda row: '_'.join(sorted((row['sample'], row['sample2'])))
sdf['pair_name'] = sdf.apply(pair_name, axis=1)
sdf = sdf.drop_duplicates('pair_name')

sdf = sdf[sdf['sample'] != sdf['sample2']]
sdf.head()
```

[Update] A cleaner way to do last code block:

```python3
sdf = pd.DataFrame(squareform(pdist(sdf.T.values, 'braycurtis')), index=sdf.columns, columns=sdf.columns)
sdf = sdf.where(np.triu(np.ones(sdf.shape)).astype(bool))
sdf = sdf.stack().reset_index()
sdf.columns = ['sample1', 'sample2', 'distance']
sdf = sdf[sdf['sample1'] != sdf['sample2']]
```

And you're done!

### Running unifrac with metaphlan

A. Download the newick file corresponding to the metaphlan database used [here](http://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/).
B. Create an environment with [scikit.bio](https://scikit.bio/) and [unifrac](https://github.com/biocore/unifrac)
C. Merge all your metaphlan data into a single table

Note: The newick file contains the distance between SGB and EUK identifiers, not taxids.

```python3
import os, glob, gzip
import pandas as pd

import unifrac

from skbio import read, write
from skbio.tree import TreeNode
from skbio.table import Table

bname = os.path.basename
dname = os.path.dirname

# --------------------------------------------------------

fname = 'mpa_vJun23_CHOCOPhlAnSGB_202403.nwk'
with open(fname) as f:
	tree = read(f, format="newick", into=TreeNode)
	nodes = {str(node.name) for node in tree.traverse()}


fname = 'merged.metaphlan.profiles.tsv.gz'
df = pd.read_csv(fname, sep='\t')
df = df[df['name'].str.contains('t__')]

df['sid'] = df['lname'].apply(lambda name: name[3:].split('_')[0])
df['abd2'] = df['abundance'] * 100 / df.groupby(['cohort', 'sample', 'mapper'])['abundance'].transform('sum')

sdf = df[~ df['sid'].isin(nodes)]
# This is important to check
print (sdf.groupby('sample')['abd2'].sum().describe())

# here we have two choices:
# 1. Either we renormalize with the risk that missing nodes are going to shift the distribution for some samples. This can be the case when you have a lot of yeast
# 2. Or we keep as it is but the sum(abundance) != 100
df = df[df['sid'].isin(nodes)]
# df['abd2'] = df['abundance'] * 100 / df.groupby(['cohort', 'sample', 'mapper'])['abundance'].transform('sum')

sdf = df.pivot_table(columns='sample', index='sid', values='abd2', fill_value=0, aggfunc='sum')
sdf = Table(sdf.values, observation_ids=sdf.index, sample_ids=sdf.columns)

outfile = 'merged.all.sgbid.biom'
with open(outfile, 'wb') as f:
	sdf.write(f)

table = outfile
phylo = 'mpa_vJun23_CHOCOPhlAnSGB_202403.nwk'
# print (unifrac.generalized.__doc__)
t = unifrac.generalized(table=table, phylogeny=phylo)

outfile = 'merged.all.sgbid.generalized_unifrac.lsmat'
with open(outfile, 'w') as f:
	t.write(f)
```

## Resources

### General informations

* [Carpentier](https://carpentries-incubator.github.io/metagenomics/aio/index.html): A general and nice documentation about this subject.
* [The Case of the Missing Mountaintop](https://mathbench.umd.edu/modules/env-science_mountaintop/page13.htm): About Simpson diversity.

### Technical documents

* [scikit-bio page](http://scikit-bio.org/docs/0.5.0/diversity.html) ([alpha](http://scikit-bio.org/docs/0.5.0/generated/skbio.diversity.alpha) and [beta](http://scikit-bio.org/docs/0.5.0/generated/skbio.diversity.beta.html#module-skbio.diversity.beta))
* [scipy pdist](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html#scipy.spatial.distance.pdist) for some usual metrics which can be used beta diversity