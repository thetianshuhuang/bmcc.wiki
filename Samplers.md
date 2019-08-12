## Gibbs
Generic gibbs sampler [(Neal, 2000)](References#neal-2000) that updates cluster assignments using gibbs moves; bound to ```bmcc.gibbs```. The gibbs moves use likelhoods and transition weights drawn from the [Component Model](Component-Models) and the [Mixture Model](Mixture-Models); this function merely provides the framework.

## Split Merge
Split merge sampler as described by [Jain & Neal](References#jain-neal-2004). Supports both DPM and MFM; bound to ```bmcc.split_merge```.