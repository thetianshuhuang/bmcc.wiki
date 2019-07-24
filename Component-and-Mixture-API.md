New Mixture Models and Component Models can be added using the C API.

You should be familiar with the [Python C API](https://docs.python.org/3/c-api/intro.html) before starting.

## Setting up headers and definitions
1. Copy the mixture headers (```include/mixture.h```) to your project.
2. In order to interact with the ```bmcc``` C API, your capsules must have the appropriate names. This can be loaded into your module using ```define_macros``` in ```setup.py```:

```python
import bmcc
# ...
C_EXTENSION = Extension(
    # ...
    define_macros = [
        ("COMPONENT_METHODS_API", bmcc.CONFIG["COMPONENT_METHODS_API"]),
        ("COMPONENT_PARAMS_API", bmcc.CONFIG["COMPONENT_PARAMS_API"]),
        # ...
    ]
```
3. You will likely need to interact with [Numpy's API](https://docs.scipy.org/doc/numpy/reference/c-api.html). Make sure to include ```import_array()``` in your main ```module.c```, and, if you have multiple files, ```#define PY_ARRAY_UNIQUE_SYMBOL ...``` in the main file and ```#define NO_IMPORT_ARRAY``` in all other files.

## Creating a custom Mixture Model
In order to create a mixture model, a ```ModelMethods``` struct needs to be exported by your library.
1. Define the underlying functions ```create```, ```destroy```, ```update```, ```log_coef```, and ```log_coef_new```. See the header file for more information. The ```MODEL_HYBRID``` implementation provides a fairly minimal example to follow.
**NOTE**: Each function takes a ```void *``` parameters pointer. This should be cast to the appropriate struct type, which should be privately defined by the model that uses it. The ```create``` method should therefore use this struct to allocate ```void *params```. 
**NOTE**: the ```destroy``` method is not responsible for freeing the outer ```void *params```, and should only free allocated memory held inside ```params``` (i.e. arrays or other dynamic structs)

2. Package the methods into a ```ModelMethods``` struct. By convention, all methods structs are named ```<NAME>_METHODS``` (i.e. ```DPM_METHODS```, ```MFM_METHODS```, etc).

3. Export the ```ModelMethods``` struct by adding it as a capsule to the module object.

In the main ```module.c```:

```C
// ...
PyMODINIT_FUNC PyInit_your_module()
{
    import_array();
    PyObject *mod = PyModule_Create(&YourModuleDef);
    // ...
    PyModule_AddObject(
        mod, "MODEL_YOUR_CUSTOM_MODEL", PyCapsule_New(
            &YOUR_CUSTOM_MODEL_METHODS, MODEL_METHODS_API, NULL));
    // ...
}
```

Note that ```MODEL_METHODS_API``` should come from the macro defined earlier.

## Creating a custom component method
The process here is more or less identical to the process for creating a mixture model.

Note that the ```ComponentMethods``` type has several additional parameters:
- ```params_create```, ```params_destroy``` vs ```create```, ```destroy```: ```params_create/destroy``` are used to create the parameters struct, while ```create``` and ```destroy``` are used to create each individual component. Make sure not to confuse the two!
- ```add```, ```remove```: the component is responsible for keeping track of points that belong to it. Note that this does not have to be explicit; the built in implementations all only keep track of the mean and other statistics, and update or downdate the statistics whenever points are added or removed.