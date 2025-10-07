Here we describe the procedure to add docstrings to the Tudatpy codebase and locally test and build the new docstrings. Formatting and guidelines for the docstrings themselves are provided on the [Guide: Docstrings for Tudatpy](https://github.com/tudat-team/tudatpy/wiki/Guide:-Writing-Docstrings-for-Tudatpy). Adding new docstrings to the API documentation requires modifications to two files:

* The .cpp or .py source file of the function to be documented (where the docstrings are added)
* The .rst file of the [corresponding module](https://github.com/tudat-team/tudatpy/tree/master/docs/tudatpy/source)

The former defines the text of the entry, the latter adds the entry to the API documentation

## Add or modify docstrings for a Python function with C++ backend
1. Locate the Python bindings for the C++ function in the tudatpy repository. Bindings are defined in `exposed_*.cpp` files.
2. Write the corresponding docstring entry in the C++ code (see [Guide: Docstrings for Tudatpy](https://github.com/tudat-team/tudatpy/wiki/Guide:-Writing-Docstrings-for-Tudatpy)
3. Verify that the function is listed in the `.rst` file of the corresponding tudatpy module. `.rst` files are located in `tudatpy/docs/tudatpy/source`. If the function is not included in the file, add it following the syntax of other functions listed in the file.
4. Build tudatpy and the API documentation locally to verify if the docstrings for the new function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/Building-the-API-Documentation#build-the-tudatpy-api-documentation-locally) to do this.


## Add or modify docstrings for a Python-native function (no C++ backend)
1. Open the tudatpy `.py` file where the function is defined.
2. Add or modify the function's docstrings in the usual Python way, inside the function declaration (see [Guide: Docstrings for Tudatpy](https://github.com/tudat-team/tudatpy/wiki/Guide:-Writing-Docstrings-for-Tudatpy)
3. Verify that the function is listed in the `.rst` file of the corresponding tudatpy module. `.rst` files are located in `tudatpy/docs/tudatpy/source`. If the function is not included in the file, add it following the syntax of other functions listed in the file.
4. Build tudatpy and the API documentation locally to verify the docstrings for the function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](https://github.com/tudat-team/tudatpy/wiki/Building-the-API-Documentation#build-the-tudatpy-api-documentation-locally) to do this.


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
1. Start from a local copy of the [tudatpy](https://github.com/tudat-team/tudatpy) repository
2. Checkout the desired branch of tudatpy
3. Follow the instructions in the tudatpy README file to build tudatpy.
    * By default, tudatpy will build the package in `tudatpy/build`. This path, used by Sphinx, is hard-coded in `tudatpy/docs/tudatpy/source/`. If you have built tudatpy in a different directory, modify the path in conf.py
4. With the tudatpy conda environment used in step 3 still activated, go to `tudatpy/docs/tudatpy/` and run `make html` to generate the documentation in html format. The newly created html files can be found in `tudatpy/docs/tudatpy/docs/build/html/` 
    * The packages needed to build the documentation are part of the tudatpy conda environment used in step 3.
5. Open the `tudatpy/docs/tudatpy/docs/build/html/` file with a web browser and enjoy the docs!
6. Making changes and updating the local build:
    * You modified the `.cpp` exposure files: Go back to step 3 and recompile Tudatpy before rerunning Sphinx
    * You *only* modified the `.rst` files: Go back to step 4 and rerun Sphinx

