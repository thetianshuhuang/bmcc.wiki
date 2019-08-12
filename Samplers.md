## Gibbs
Generic gibbs sampler [(Neal, 2000)](References#neal-2000) that updates cluster assignments using gibbs moves; bound to ```bmcc.gibbs```. The gibbs moves use likelhoods and transition weights drawn from the [Component Model](Component-Models) and the [Mixture Model](Mixture-Models); this function merely provides the framework.

## Split Merge
Split merge sampler as described by [Jain & Neal](References#jain-neal-2004). Supports both DPM and MFM; bound to ```bmcc.split_merge```.

## Hybrid
No hybrid model is natively defined, but one can easily define one outside of the library. For example, to implement a (5, 1) scheme:

```python
def hybrid_sampler(*args, **kwargs):
    for _ in range(5):
        bmcc.gibbs(*args, **kwargs)
    bmcc.split_merge(*args, **kwargs)
```

