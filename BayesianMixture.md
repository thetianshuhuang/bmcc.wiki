# BayseianMixture: Gibbs Sampler for Bayesian Mixture Models
Currently, collapsed gibbs samplers and split merge samplers are implemented. Is is possible to extend this to a general gibbs sampler using the API (documentation todo), but for now, the core library only implements collapsed gibbs.

## Models

The Gibbs sampler takes a sampler and two models (a mixture model and a component model). Currently, two samplers, two component models, and three component models are implemented. These models must be initialized before being passed to BayesianMixture.

Samplers:
- [Gibbs](Samplers#gibbs)
- [Split Merge](Samplers#split-merge)

Component Models:
- [Symmetric Normal components](Component-Models#symmetricnormal)
- [Wishart-Distributed Normal](Component-Models#normalwishart)

Mixture Models:
- [DPM](Mixture-Models#dpm-dirichlet-process-mixture-model)
- [MFM](Mixture-Models#mfm-mixture-of-finite-mixtures)
- [Hybrid Model](Mixture-Models#hybrid-dpm--mfm-hybrid)

## Using the Gibbs Sampler

The ```GibbsMixtureModel``` gibbs sampler takes 5 arguments: the dataset, the two models as discussed above, an initial assignment vector (usually assigning all points to the same cluster), and a thinning factor. If the thinning factor is 1, all samples are kept; otherwise, only one sample out of every ```thinning``` samples are kept, with the rest being immediately discarded.

**Python**:
```python
sampler = bmcc.GibbsMixtureModel(
    data=data,
    sampler=bmcc.gibbs,
    component_model=component_model,
    mixture_model=mixture_model,
    assignments=np.zeros(1000).astype(np.uint16),
    thinning=1)
```

**R**:
```R
sampler <- GibbsMixtureModel(
    data = data,
    sampler = gibbs
    component_model = component_model,
    mixture_model = mixture_model,
    assignments = np_array(rep(0, 1000), dtype="uint16"),
    thinning = 1L)
```

After initialization, simply call the ```iter``` method to run a single iteration:

**Python**:
```python
for i in range(1000):
    sampler.iter()
```

**R**:
```R
for(i in 1:1000):
    sampler$iter()
```

You can also call ```iter``` with a single integer argument (i.e. ```sampler.iter(10)``` or ```sampler$iter(10L)```) to run multiple iterations at once. I suggest running the loop with a progress bar of some sort:

**Python**:
```python
from tqdm import tqdm
# ...
for i in tqdm(range(1000)):
    sampler.iter()
```

**R**:
```R
pb <- txtProgressBar(min = 0, max = 5000, style = 3)
for(i in 1:5000) {
    model$iter()
    setTxtProgressBar(pb, i)
}
close(pb)
```

## Getting the Results

Analyze results using the ```select_lstsq``` method, which returns a [```LstsqResult``` object](LstsqResult):

**Python**:
```python
res = sampler.select_lstsq(burn_in=100)
```

**R**:
```R
res <- sampler$select_lstsq(burn_in = 100L)
```

Alternatively, results can be manually obtained by referencing the ```hist``` attribute of the ```GibbsMixtureModel``` object:

**Python**:
```python
hist = sampler.hist
hist[0]  # should be a single sample
```

**R**:
```R
hist <- sampler$hist
hist[0,]  # should be a single sample
```


