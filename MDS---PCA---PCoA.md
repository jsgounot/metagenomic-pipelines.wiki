### Introduction

MDS is a non-linear technique for embedding data in a lower-dimensional space. It's similar to a PCA (it actually include the PCA), **however it works with non euclidian distances such as similarity values** [[which make MDS suitable to explore relationships of a dataset based on pairwise distances](https://stats.stackexchange.com/questions/87681/performing-pca-with-only-a-distance-matrix)](https://stats.stackexchange.com/questions/87681/performing-pca-with-only-a-distance-matrix). [[See here for more details on MDS vs PCA](https://stats.stackexchange.com/questions/14002/whats-the-difference-between-principal-component-analysis-and-multidimensional/132731#132731)](https://stats.stackexchange.com/questions/14002/whats-the-difference-between-principal-component-analysis-and-multidimensional/132731#132731). 

Euclidian distance is a distance value between two point in an Euclidian space. It can be calculated by comparing a pair of values (for example expression level of 2 genes between two samples) using Pythagore theorem. It is the base of **PCA** or **Principal <u>component</u> analysis** and this is why you can use PCA to explore distance between samples based on **values mesured for different features (such as gene expression level)**. 

However PCA does not work for other kind of distances. This include distances calculated from similar kind of input (gene expression level) but with another calculation method (for example using fold change instead, [[see this video](https://www.youtube.com/watch?v=GEn-_dAyYME)](https://www.youtube.com/watch?v=GEn-_dAyYME)), but also if you use any other distance calculation, such as ANI  or Bray-Curtis distances.

Now, **PCoA** or **Principal <u>coordinate</u> analysis**, also named **<u>metric</u> MDS** is similar to PCA expect that it can use non euclidian distance. Note therfore that giving euclidian distances as input to PCoA will return **same result** than PCA. Bascially PCoA is a PCA but where you can use other **linear** distance values (or any scale data). On the other hand, **<u>non metric</u> MDS** or **nMDS** use **ordinal** value or dissimilarity matrix. Ordinal data is a statistical type of quantitative data in which variables exist in naturally occurring ordered categories (for example a rank between peppers). The distance between two categories is not established using ordinal data (we don't know the distance between spicy and blend).

### Important note relative to python implementation of PCoA (metric MDS)

As strange as it seems, [[there are different ways to implement PCoA](https://github.com/scikit-learn/scikit-learn/issues/15272)](https://github.com/scikit-learn/scikit-learn/issues/15272). PCoA in scikit learn which can be found using [[MDS](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.MDS.html)](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.MDS.html) with `metric=True` uses the SMACOF algorithm while [[skbio PCoA](http://scikit-bio.org/docs/0.5.4/generated/generated/skbio.stats.ordination.pcoa.html)](http://scikit-bio.org/docs/0.5.4/generated/generated/skbio.stats.ordination.pcoa.html) uses singular value decomposition (SVD). SVD is what is used in most R packages and is most likely what someone have used when he talked of PCoA. [[You can read this too](https://stackoverflow.com/questions/38905833/why-is-sklearn-manifold-mds-random-when-skbios-pcoa-is-not)](https://stackoverflow.com/questions/38905833/why-is-sklearn-manifold-mds-random-when-skbios-pcoa-is-not). This also means that metric MDS in scikit will provide a stress value. Most of the articles online on PCoA are about **SVD** which does not provide stress value and is *not* random. [[skbio PCoA seems better in many ways](https://github.com/biocore/scikit-bio/issues/579#issuecomment-51549066)](https://github.com/biocore/scikit-bio/issues/579#issuecomment-51549066) and should be the de facto method when using non-ordinal distances.

### Important note relative to stress value with scikit

MDS generates a stress value relative to how much the data actually fit correctly the input distances or not. To be coherent and useful, the stress value should be normed **which is for now not the case in scikit** (only raw value is available). [[Look at this PR (last one from a serie) about this](https://github.com/scikit-learn/scikit-learn/pull/18094)](https://github.com/scikit-learn/scikit-learn/pull/18094). Until a normed stress value is available, it might be better to use either R or use [[custom code](https://stackoverflow.com/a/64271501/5016055)](https://stackoverflow.com/a/64271501/5016055) to calculate this value which should be needed for publication. 

### Main resources

* [[Skbio PCoA](http://scikit-bio.org/docs/0.5.4/generated/generated/skbio.stats.ordination.pcoa.html)](http://scikit-bio.org/docs/0.5.4/generated/generated/skbio.stats.ordination.pcoa.html)
* [[PCoA & NMDS (distance-based unconstrained ordination)](https://www.davidzeleny.net/anadat-r/doku.php/en:pcoa_nmds)](https://www.davidzeleny.net/anadat-r/doku.php/en:pcoa_nmds)

### Other resources

* [[Very nice article from stackabuse](https://stackabuse.com/guide-to-multidimensional-scaling-in-python-with-scikit-learn/)](https://stackabuse.com/guide-to-multidimensional-scaling-in-python-with-scikit-learn/)
* [[Scikit-learn documentatiom (python)](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.MDS.html#sklearn.manifold.MDS.fit_transform)](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.MDS.html#sklearn.manifold.MDS.fit_transform)
* [[Scikit-learn example](https://scikit-learn.org/stable/auto_examples/manifold/plot_mds.html#sphx-glr-auto-examples-manifold-plot-mds-py)](https://scikit-learn.org/stable/auto_examples/manifold/plot_mds.html#sphx-glr-auto-examples-manifold-plot-mds-py)
* [[You can also read this article about dimensionality reduction](https://stackabuse.com/dimensionality-reduction-in-python-with-scikit-learn/)](https://stackabuse.com/dimensionality-reduction-in-python-with-scikit-learn/)

### Code example for skbio

With a distance matrix as input

```python
from skbio.stats.ordination import pcoa

names = dfmatrix.columns
# number of dimensions can be higher but not lower than 3
r = pcoa(distances, number_of_dimensions=3)

res = r.samples.copy()
res['genomes'] = names

# Add to res your genomes metadata

labels = r.proportion_explained.to_dict()
labels = {key: key + ' (%.1f' %(value *100) + '%)' for key, value in labels.items()}

graph = Graph(res)
graph.sns.scatterplot(x='PC1', y='PC2') # add hue and style here

graph.ax.set_xlabel(labels['PC1'])
graph.ax.set_ylabel(labels['PC2'])

graph.set_size_inches(6, 6)
graph.tight_layout()
```

### Code example for scikit

**Please read paragraph about implementations before, you most likely want to use skbio instead** (unless you use ordinal values). If you want to use **nMDS**, just edit `metric=False` when calling MDS constructor.

As input you will need a **symetric** matrix (upper triangle == lower triangle) with pairwise distance without `nan` or `inf` values.

```python
from sklearn import manifold

# We consider here that you're using a pandas dataframe
labels = df.columns
matrix = df.values

mds = manifold.MDS(
    n_components=2,
    metric=True,
    max_iter=3000,
    random_state=0,
    dissimilarity="precomputed",
    n_jobs=-1 # all cores used
)

sfit = mds.fit_transform(matrix)

sfit = pd.DataFrame(sfit, columns=['x', 'y'])
sfit['labels'] = labels
sfit
```

After merging your new dataframe object with metadata, you can quickly plot results

```python
graph = Graph(sfit)
graph.sns.scatterplot(x='x', y='y', hue='hue')

graph.ax.set_xlabel('')
graph.ax.set_ylabel('')

graph.legend_outside()

graph.set_size_inches(8, 6)
graph.tight_layout()
```