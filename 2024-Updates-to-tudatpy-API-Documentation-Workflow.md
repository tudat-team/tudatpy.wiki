In 2024, significant updates were made to the tudatpy API documentation generation system as part of a collaboration between the Tudat team and TU Delft’s [Digital Competence Centre](dcc.tudelft.nl). These updates introduced several key changes:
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

## Add or modify docstrings for an existing Python-native function (no C++ backend)

## Add docstrings for a new Python function with a C++ backend

## Add docstings for a new Python-native function (no C++ backend)
1. Follow the tudat-team guidelines for adding new Python-native functions.
2. Add the docstrings for your function in the usual Python way, inside the function declaration
    * See [elements.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/elements.py) and [horizons_ephemeris.py](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/horizons_ephemeris.py) for examples.
3. Add the name of your function to the .rst file of the module containing your function. The .rst files are located in `tudatpy/docs/source`.
4. Build and the API documentation locally to verify the docstrings for your new function are working. See below for instructions on how to do this.

## Build the tudatpy API documentation locally
1. Start from a local copy of the tudat-bundle repository
2. Checkout the desired branches of tudat and tudatpy
3. Follow the instructions in the tudat-bundle README file to build tudatpy.
    * By default, tudat-bundle will build the package in `tudat-bundle/build/tudatpy`. This path, used by Sphinx, is hard-coded in `tudatpy/docs/source/conf.py`. If you have built tudatpy in a different directory, modify the path in conf.py
4. Go to `tudat-bundle/tudatpy/docs/` and run `make html` to generate the documentation in html format
    * The packages needed to build the documentation are part of the tudat-bundle conda environment used in step 3.
5. Open the `tudatpy/docs/build/html/index.html` file with a web browser and enjoy the docs!


