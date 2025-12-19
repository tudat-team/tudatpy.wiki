# Guide: Building the API Documentation

## Purpose
To explain how to generate the HTML API documentation locally for verification.

## Prerequisites
- A working Tudatpy conda environment.
- `sphinx` and related tools installed.

## Scope
Covers the build steps for `.rst` and C++ docstrings.

---

Here we describe the procedure to add docstrings to the Tudatpy codebase and locally test and build the new docstrings. Formatting and guidelines for the docstrings themselves are provided on the [Guide: Writing Docstrings for Tudatpy](Guide - Writing Docstrings for Tudatpy.md). Adding new docstrings to the API documentation requires modifications to two files:

* The .cpp or .py source file of the function to be documented (where the docstrings are added)
* The .rst file of the [corresponding module](https://github.com/tudat-team/tudatpy/tree/master/docs/tudatpy/source)

The former defines the text of the entry, the latter adds the entry to the API documentation

## Add or modify docstrings for a Python function with C++ backend
1. Ensure the docstrings are implemented in the source code following [Guide: Writing Docstrings for Tudatpy](Guide:-Writing-Docstrings-for-Tudatpy.md).
2. Build tudatpy and the API documentation locally to verify if the docstrings for the new function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](Guide - Building the API Documentation.md#build-the-tudatpy-api-documentation-locally) to do this.


## Add or modify docstrings for a Python-native function (no C++ backend)
1. Ensure the docstrings are implemented in the source code following [Guide: Writing Docstrings for Tudatpy](Guide:-Writing-Docstrings-for-Tudatpy.md).
2. Build tudatpy and the API documentation locally to verify the docstrings for the function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](Guide - Building the API Documentation.md#build-the-tudatpy-api-documentation-locally) to do this.


## Add docstrings for a constant with C++ backend
1. Ensure the docstrings are implemented in the source code following [Guide: Writing Docstrings for Tudatpy](Guide:-Writing-Docstrings-for-Tudatpy.md).
2. Build tudatpy and the API documentation locally to verify the docstrings for the function are working. Follow the steps in the section [build-the-tudatpy-api-documentation-locally](Guide - Building the API Documentation.md#build-the-tudatpy-api-documentation-locally) to do this.

## Build the tudatpy API documentation locally
1. Start from a local copy of the [tudatpy](https://github.com/tudat-team/tudatpy) repository
2. Checkout the desired branch of tudatpy
3. Follow the instructions in the tudatpy README file to build tudatpy.
    * By default, tudatpy will build the package in **build** at the repository root. If you have built tudatpy in a different directory, you may need to adjust paths accordingly.
4. With the tudatpy conda environment used in step 3 still activated, go to **tudatpy** and run `make html` to generate the documentation in html format. The newly created html files can be found in **build/html/** 
    * The packages needed to build the documentation are part of the tudatpy conda environment used in step 3.
5. Open the **build/html/index.html** file with a web browser to view the documentation.
6. Making changes and updating the local build:
    * You modified the `.cpp` exposure files: Go back to step 3 and recompile Tudatpy before rerunning Sphinx
    * You *only* modified the `.rst` files: Go back to step 4 and rerun Sphinx
