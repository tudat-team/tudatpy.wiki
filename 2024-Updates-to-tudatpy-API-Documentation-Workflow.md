In 2024, significant updates were made to the tudatpy API documentation generation system as part of a collaboration between the Tudat team and TU Delft’s [Digital Competence Centre](https://www.tudelft.nl/index.php?id=67120&L=1/). These updates introduced several key changes:
* The functionality of `tudat-multidoc` was deprecated. It was used a single time to produce:
    * `docstrings.h`: A file containing the docstrings for all tudatpy functions with a C++ backend.
    * `*.rst files`: documentation source files used by Sphinx to generate HTML pages.
* The generated `docstrings.h` and `*.rst` files are now committed directly to the tudatpy repository at the following locations:
    * `tudatpy/tudatpy/kernel/docstrings.h`
    * `tudatpy/docs/source/*.rst`
* Sphinx has been set up to retrieve docstrings from a pre-built `tudatpy` package. On local systems, this package defaults to the build directory of `tudat-bundle`.

These changes mean that:
* Docstring modifications for tudatpy functions with a C++ backend should now be made exclusively in `docstrings.h`
* For Python-native functions, docstring updates can be performed directly within the function definitions, following standard Python conventions.
* Docstrings are now embedded in all tudatpy builds by default, including the tudat-bundle build
* The path to the pre-built tudatpy package used by Sphinx is configurable via `tudatpy/docs/source/conf.py`


## Add or modify docstrings for an existing Python function with C++ backend
1. Locate the Python bindings for the C++ function in the tudatpy repository. Bindings are defined in `exposed_*.cpp` files.
2. Check that the binding declaration has `get_docstring("<name-of-function>").c_str()` as the last argument for the pybind11 function `def`. If it doesn't have it, add it. 
    * For example, the bindings for the Python function `legendre_normalization_factor` defined in [line 48 of tudatpy/kernel/expose_astro/expose_gravitation.cpp](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/tudatpy/kernel/expose_astro/expose_gravitation.cpp#L48):
```python
m.def("legendre_normalization_factor", # name of tudatpy Python function 
          &tbm::calculateLegendreGeodesyNormalizationFactor, # name of tudat C++ function
          py::arg("degree"), # first argument for the tudatpy function
          py::arg("order"), # second argument for the tudatpy function
          get_docstring("legendre_normalization_factor").c_str()); # docstrings for the tudatpy function
``` 
3. Open the tudatpy file `docstrings.h` and search for the name of your function:
    * If the function is included in `docstrings.h`, edit the docstrings which are located directly below the function's name.
    * If the function is not included, add it. For example, the docstrings for the Python function `legendre_normalization_factor` are declared in [line 2577 of docstrings.h](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/tudatpy/kernel/docstrings.h#L2577), inside the gravitation namespace.
4. Verify that the function is listed in the `.rst` file of the corresponding tudatpy module. `.rst` files are located in `tudatpy/docs/source`. If the function is not included in the file, add it following the syntax of other functions listed in the file.
5. Build tudatpy and the API documentation locally to verify if the docstrings for the new function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/2024-Updates-to-tudatpy-API-Documentation-Workflow#build-the-tudatpy-api-documentation-locally) to do this.


## Add or modify docstrings for an existing Python-native function (no C++ backend)
1. Open the tudatpy `.py` file where the function is defined.
2. Add or modify the function's docstrings in the usual Python way, inside the function declaration.
    * See [elements.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/elements.py) and [horizons_ephemeris.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/horizons_ephemeris.py) for examples.
3. Verify that the function is listed in the `.rst` file of the corresponding tudatpy module. `.rst` files are located in `tudatpy/docs/source`. If the function is not included in the file, add it following the syntax of other functions listed in the file.
4. Build tudatpy and the API documentation locally to verify the docstrings for the function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/2024-Updates-to-tudatpy-API-Documentation-Workflow#build-the-tudatpy-api-documentation-locally) to do this.


## Add docstrings for a new Python function with a C++ backend
1. Follow the tudat-team guidelines for adding a new function to tudat and its Python interface to tudatpy:
    * Declare & define your function in tudat. Declaration are made in `*.h` files in the tudat/include directory. Definitions are made in `*.cpp` files in the tudat/src directory.
    * Write the (pybind11) Python binding for your function in tudatpy. Bindings are defined in the `exposed_*.cpp` files.
    * Example: 
        * The tudat function `calculateLegendreGeodesyNormalizationFactor` is declared in [line 672 of tudat/include/tudat/math/basic/legendrePolynomials.h](https://github.com/tudat-team/tudat/blob/687fcf71ff93a1450ab8f794b2ae123faef742d8/include/tudat/math/basic/legendrePolynomials.h#L672) and defined in [line 827 of tudat/src/math/basic/legendrePolynomials.cpp](https://github.com/tudat-team/tudat/blob/687fcf71ff93a1450ab8f794b2ae123faef742d8/src/math/basic/legendrePolynomials.cpp#L827).
        * It is included in tudatpy via the Python function `legendre_normalization_factor`. The bindings that connect the C++ and Python functions are declared & defined in [line 48 of tudatpy/kernel/expose_astro/expose_gravitation.cpp](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/tudatpy/kernel/expose_astro/expose_gravitation.cpp#L48)
2. Add the docstrings for the new Python function to docstrings.h.
    * For example, the docstrings for the Python function `legendre_normalization_factor` are declared in [line 2577 of docstrings.h](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/tudatpy/kernel/docstrings.h#L2577), inside the gravitation namespace.
3. Go back to the binding definition created in step 1. Add `get_docstring("<name-of-function>").c_str()` as the last argument for the pybind11 function `def`. `get_docstring` will retrieve the documentation string from docstrings.h and`c_str` will convert it to a a C-style string, as required by pybind11's `def` function. 
    * For example, the bindings for the Python function `legendre_normalization_factor` defined in [line 48 of tudatpy/kernel/expose_astro/expose_gravitation.cpp](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/tudatpy/kernel/expose_astro/expose_gravitation.cpp#L48):
```python
m.def("legendre_normalization_factor", # name of tudatpy Python function 
          &tbm::calculateLegendreGeodesyNormalizationFactor, # name of tudat C++ function
          py::arg("degree"), # first argument for the tudatpy function
          py::arg("order"), # second argument for the tudatpy function
          get_docstring("legendre_normalization_factor").c_str()); # docstrings for the tudatpy function
```
4. Locate the `.rst` file for the module containing the new function in the `tudatpy/docs/source` directory. Add the name of the new function to this file, ensuring it follows the syntax used for the other listed functions.
    * For example, `legendre_normalization_factor` is listed twice in `gravitation.rst` file: on [line 28](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/docs/source/gravitation.rst?plain=1#L28) and [line 38](https://github.com/tudat-team/tudatpy/blob/3266a082b67a261429079f5159934cda37692932/docs/source/gravitation.rst?plain=1#L38). Line 28 adds the function to the table that summarises the functions in the module. Line 38 adds the function docstrings to the gravitation page. See the image below.
        <details>
        <summary> Rendered docstrings for `legendre_normalization_factor` </summary>

        ![lnf_docstrings](https://github.com/user-attachments/assets/0c1dbced-b6f6-440e-8b23-189d74ce65f6)
        </details>

5. Build tudatpy and the API documentation locally to verify the docstrings for the new function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/2024-Updates-to-tudatpy-API-Documentation-Workflow#build-the-tudatpy-api-documentation-locally) to do this.


## Add docstings for a new Python-native function (no C++ backend)
1. Follow the tudat-team guidelines for adding new Python-native functions.
2. Add the docstrings for the function in the usual Python way, inside the function declaration
    * See [elements.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/elements.py) and [horizons_ephemeris.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/horizons_ephemeris.py) for examples.
3. Ensure that the function is included in the `.rst` file of the corresponding tudatpy module, located in the `tudatpy/docs/source` directory. If the function is missing, add it to the file using the same syntax as the other listed functions.
4. Build tudatpy and the API documentation locally to verify the docstrings for the new function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/2024-Updates-to-tudatpy-API-Documentation-Workflow#build-the-tudatpy-api-documentation-locally) to do this.

## Add docstrings for a constant with C++ backend
Different from the previous exposure methods, constants are not documented in the C++ or Python source code directly, but are documented in the corresponding `.rst` file.
Since constants are exposed as module attributes, they cannot be assigned a docstring with pybind11 natively. Instead, the automatically generated docstring from autodoc is overwritten with a custom docstring (see https://github.com/tudat-team/tudatpy/pull/240 for details).

To add or modify a constants docstring, go to the `tudatpy/docs/source/constants.rst` file, add the to-be-documented constant using the `.. autodata::` directive and add the docstring as such:

```rst
.. autodata:: tudatpy.constants.SEA_LEVEL_GRAVITATIONAL_ACCELERATION
    
    Standard gravitational acceleration at sea-level.
    
```
The constants type will be automatically inferred from the variable type and prepended to the docstring using the [process_constants_docstring](https://github.com/tudat-team/tudatpy/blob/develop/docs/source/conf.py#L95) function.

## Build the tudatpy API documentation locally
1. Start from a local copy of the [tudat-bundle](https://github.com/tudat-team/tudat-bundle) repository
2. Checkout the desired branches of tudat and tudatpy
3. Follow the instructions in the tudat-bundle README file to build tudatpy.
    * By default, tudat-bundle will build the package in `tudat-bundle/build/tudatpy`. This path, used by Sphinx, is hard-coded in `tudatpy/docs/source/conf.py`. If you have built tudatpy in a different directory, modify the path in conf.py
4. With the tudat-bundle conda environment used in step 3 still activated, go to `tudat-bundle/tudatpy/docs/` and run `make html` to generate the documentation in html format. The newly created html files can be found in `tudat-bundle/tudatpy/docs/build/html/` 
    * The packages needed to build the documentation are part of the tudat-bundle conda environment used in step 3.
5. Open the `tudatpy/docs/build/html/index.html` file with a web browser and enjoy the docs!
6. Making changes and updating the local build:
    * You modified the `.cpp` exposure files: Go back to step 3 and recompile Tudatpy before rerunning Sphinx
    * You *only* modified the `.rst` files: Go back to step 4 and rerun Sphinx

