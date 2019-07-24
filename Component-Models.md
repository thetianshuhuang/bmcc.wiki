## SymmetricNormal

A symmetric normal component model; not so useful for real-world data, but a useful point of comparison between more general Bayesian methods and conventional clustering algorithms that implicitly assume component symmetry such as K-means.

Initialize with a single parameter, ```scale```, which sets the component covariance to ```scale * Identity```.

Cluster assignment likelihood is given by the normal PDF from the point in question to the centers of each cluster; new cluster likelihoods are given by likelihood of the normal PDF of the overall point distribution. This is also approximated by a symmetric normal, with scale given by the 2-norm of the data covariance.

**Python**:
```python
component_model = bmcc.SymmetricNormal(scale=1.0)
```

**R**:
```R
component_model <- SymmetricNormal(scale = 1)
```

## NormalWishart

Multivariate normal components, with component covariances sampled from a Wishart distribution. This is the primary scheme used by [Miller & Harrison, 2018](References#2-miller--harrison-2018).

Takes a single parameter, ```df```, which indicates the Wishart degrees of freedom. Note that we must have ```df >= dim```.

The scale matrix for the Wishart distribution is ```1/df * Cov^-1(data)```, as specified by [Miller & Harrison, 2018](References#2-miller--harrison-2018).

**Python**:
```python
component_model = bmcc.NormalWishart(df=3)
```

**R**:
```R
component_model <- NormalWishart(df = 3)
```
