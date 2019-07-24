# LstsqResult: Least Squares Clustering Configuration Selection for MCMC Clustering Algorithms

Implements Least Squares Clustering [(Dahl, 2006)](References#4-dahl-2006).

## Initialization

Takes parameters ```data```, ```hist```, and ```burn_in```:

```python
res = LstsqResult(data, hist, burn_in=100)
```

- ```data``` is a data matrix, where each row ```data[i]``` is a data point
- ```hist``` is a history matrix, where each row ```hist[i]``` is a sampled clustering assignment
- ```burn_in``` is the number of burn in iterations to discard.

Instead of calling ```LstsqResult``` manually, ```GibbsMixtureModel``` has a binding ```GibbsMixtureModel.select_lstsq``` that wraps this class:

**Python**:

```python
res = bmcc.LstsqResult(sampler.data, sampler.hist, burn_in=100)
# is equivalent to
res = sampler.select_lstsq(burn_in=100)
```

**R**:

```R
res <- LstsqResult(sampler$data, sampler$hist, burn_in=100L)
# is equivalent to
res <- sampler$select_lstsq(burn_in=100L)
```

On initialization, the LstsqResult object will compute the least squares clustering [(Dahl, 2006)](References#4-dahl-2006) given the history. This exposes the following attributes:
- ```num_clusters```: trace of the number of clusters across the sampler history
- ```matrix```: pairwise probability matrix
- ```residuals```: squared residuals between clustering configuration and pairwise probability matrix (Frobenius norm of matrix)
- ```best_idx```: index of "best" configuration according to least squares clustering
- ```best```: assignment vector of best clustering configuration

## Evaluation

If ground truths are available, call the ```evaluate``` method of the resulting ```LstsqResult``` object to run evaluation statistics.

If oracle information is available, the ```oracle``` (oracle assignments) and ```oracle_matrix``` (oracle pairwise probability) arguments can optionally be passed to allow comparison.

If no oracle information is available, the ground truths are used as the oracle values.

**Python**:

```python
res.evaluate(
    dataset.assignments,
    oracle=dataset.oracle,
    oracle_matrix=dataset.oracle_matrix)
# Plot traces
res.trace(plot=True)
# Plot pairwise membership and probability matrices
res.matrices(plot=True)
# Plot clustering
res.clustering(plot=True)
```

**R**:

```R
res$evaluate(
    dataset$assignments,
    oracle = dataset$oracle,
    oracle_matrix = dataset$oracle_matrix)
# Plot traces
res$trace(plot = TRUE)https://github.com/thetianshuhuang/bmcc/blob/master/preview/matrices.png
# Plot pairwise membership and probability matrices
res$matrices(plot = TRUE)
# Plot clustering
res$clustering(plot = TRUE)
```

## Sample Plots

### Trace
![](https://github.com/thetianshuhuang/bmcc/blob/master/preview/trace.png)

### Clustering Configuration
![](https://github.com/thetianshuhuang/bmcc/blob/master/preview/scatter.png)

### Pairwise Probability Matrices
![](https://github.com/thetianshuhuang/bmcc/blob/master/preview/matrices.png)