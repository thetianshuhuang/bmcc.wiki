## DPM: Dirichlet Process Mixture Model

See [(Neal, 2000)](https://github.com/thetianshuhuang/bmcc/wiki/References#1-neal-2000).

Takes four arguments: the initial dirichlet parameter ```alpha```, a boolean ```use_eb``` indicating whether empirical bayes updates should be used, and a start threshold ```eb_threshold``` and convergence threshold ```convergence``` for empirical bayes updates (these values ignored if ```use_eb=False```).

Empirical bayes updates on alpha are implemented according to the procedure given by [(McAuliffe et. al., 2006)](References#3-mcauliffe-et-al-2006)

**Python**:
```python
mixture_model = bmcc.DPM(
    alpha=1, use_eb=True, convergence=0.01, eb_threshold=100)
```

**R**:
```R
mixture_model <- DPM(
    alpha = 1, use_eb = True, convergence = 0.01, eb_threshold = 100L)
```

## MFM: Mixture of Finite Mixtures
See [(Miller & Harrison, 2018)](References#2-miller--harrison-2018).

Takes two arguments: the dirichlet mixing parameter ```gamma```, and a log prior function ```prior``` on the number of clusters. ```gamma``` defaults to 1, and the prior defaults to ```poisson(mu=4)```.
**NOTE**: Make sure that the prior is given in log form!

**Python**:
```python
mixture_model = bmcc.MFM(
    gamma=1, prior=lambda k: poisson.logpmf(k, 4))
```

**R**:
```R
prior <- function(k) { dpois(k, 4, log = TRUE) }
mixture_model <- MFM(gamma = 1, prior = py_func(prior))
```

## Hybrid: DPM / MFM Hybrid

DPM tends to over-cluster, but converges very quickly; on the other hand, MFM greatly reduces over-clustering, at the cost of tending to take much longer to converge. Therefore, this method combines DPM and MFM by using DPM at the start, while gradually transitioning to MFM using some assignment function ```beta``` which may or may not be stochastic.

The Hybrid model takes three parameters: a ```MFM``` object, a ```DPM``` object, and a ```beta``` function. ```beta``` defaults to a step function at 100 iterations (```model=DPM``` for ```iter < 100```, and ```model=MFM``` for ```iter > 100```).

**Python**:

```python
mfm_model = bmcc.MFM(
    gamma=1, prior=lambda k: poisson.logpmf(k, 4))
dpm_model = bmcc.DPM(
    alpha=1, use_eb=True, convergence=0.01, eb_threshold=100)

hybrid_model = bmcc.Hybrid(mfm_model, dpm_model, lambda n: (n > 100)
```

**R**:

```R
prior <- function(k) { return dpois(k, 4, log = TRUE); }
mfm_model <- MFM(gamma = 1, prior = py_func(prior))
dpm_model <- DPM(
    alpha = 1, use_eb = True, convergence = 0.01, eb_threshold = 100L)

beta <- function(n) { return (n > 100); }
hybrid_model <- Hybrid(mfm_model, dpm_model, py_func(beta))
```

