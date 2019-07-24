# DPM: Dirichlet Process Mixture Model

See [(Neal, 2000)]().

Takes four arguments: the initial dirichlet parameter ```alpha```, a boolean ```use_eb``` indicating whether empirical bayes updates should be used, and a start threshold ```eb_threshold``` and convergence threshold ```convergence``` for empirical bayes updates (these values ignored if ```use_eb=False```).

**Python**:
```python
mixture_model = bmcc.DPM(
    alpha=1, use_eb=False, convergence=0.01, eb_threshold=100)
```

**R**:
```R
mixture_model <- DPM(
    alpha = 1, use_eb = True, convergence = 0.01, eb_threshold = 100L)
```
