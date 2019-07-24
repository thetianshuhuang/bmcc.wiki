## Python

```bmcc``` is on PyPI (the Python Package Index):

```shell
pip install bmcc
```
(or ```pip3 install bmcc```, depending on your environment.
**NOTE**: Only Python 3 is supported. Python 2 may not work.

## R

First, make sure Python 3 is installed, and install with ```pip install bmcc``` as per above. Then, install the R package with 

```R
library(devtools)
install_github("https://github.com/thetianshuhuang/bmcc_r")
```

To use, load the package ```bmcc```. You will also need to load ```reticulate``` in order to deal with type conversions.

```R
library(bmcc)
library(reticulate)
```

## Data Types

**NOTE**: The R package is a ```reticulate``` wrapper around the Python ```bmcc``` module. See the [reticulate documentation](https://rstudio.github.io/reticulate/) for help with Reticulate.

Datasets should be an array with two dimensions, where each row is a data point. The data matrix should be centered. Arrays should be numpy arrays with data type float64, in contiguous C order.

- Python: ```data = np.array(<source>, dtype=np.float64)```
- R/reticulate: ```data = np_array(<source>, dtype="float64", order="C")```

Assignment vectors should be arrays. The value at each index indicates the cluster assignment. Since clusters are unordered, the value itself has no meaning, and should be ignored other than to determine uniqueness. Assignment vectors have type uint16.

- Python: ```assignments = np.array(<source>, dtype=np.uint16)```
- R/reticulate: ```assignments = np_array(<source>, dtype="uint16")```

**NOTE**: when using reticulate, R types default to 'numeric' (double). When calling functions that require integer arguments (i.e. indices, number of dimensions), integers must be explicitly specified:

```R
x <- 25
x <- as.integer(x)
# or
x <- 25L
```

