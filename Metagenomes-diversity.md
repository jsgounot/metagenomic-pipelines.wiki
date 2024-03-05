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

## Resources

### General informations

* [Carpentier](https://carpentries-incubator.github.io/metagenomics/aio/index.html): A general and nice documentation about this subject.
* [The Case of the Missing Mountaintop](https://mathbench.umd.edu/modules/env-science_mountaintop/page13.htm): About Simpson diversity.

### Technical documents

* [scikit-bio page](http://scikit-bio.org/docs/0.5.0/diversity.html) ([alpha](http://scikit-bio.org/docs/0.5.0/generated/skbio.diversity.alpha) and [beta](http://scikit-bio.org/docs/0.5.0/generated/skbio.diversity.beta.html#module-skbio.diversity.beta))
* [scipy pdist](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html#scipy.spatial.distance.pdist) for some usual metrics which can be used beta diversity