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





