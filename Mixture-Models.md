# Built-in Mixture Models

## DPM: Dirichlet Process Mixture Model

See [(Neal, 2000)]().

Takes four arguments: the initial dirichlet parameter ```alpha```, a boolean ```use_eb``` indicating whether empirical bayes updates should be used, and a start threshold ```eb_threshold``` and convergence threshold ```convergence``` for empirical bayes updates (these values ignored if ```use_eb=False```).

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

## MFM (Mixture of Finite Mixtures)
See [(Miller & Harrison, 2018)](). Takes two arguments: the dirichlet mixing parameter ```gamma```, and a log prior function ```prior``` on the number of clusters. ```gamma``` defaults to 1, and the prior defaults to ```poisson(mu=4)```.
**NOTE**: Make sure that the prior is given in log form!

**Python**:
```python
mixture_model = bmcc.MFM(
    gamma=1, prior=lambda k: poisson.logpmf(k, 4))
```

**R/reticulate**:
```R
prior <- function(k) { dpois(k, 4, log = TRUE) }
    mixture_model <- MFM(gamma = 1, prior = py_func(prior))
```

