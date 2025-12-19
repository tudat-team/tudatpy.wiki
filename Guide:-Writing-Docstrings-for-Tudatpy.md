# Guide: Writing Docstrings for Tudatpy

## Purpose
To define the standard format and content for API documentation strings.

## Prerequisites
- Understanding of [Architecture: Python Bindings](Architecture - Python Bindings.md).

## Scope
Covers `numpydoc` style, templates for functions/classes, and where to place docstrings. Does **not** cover the build process (see [Guide: Building the API Documentation](Guide - Building the API Documentation.md)).

---

This guide first explains what docstrings are, followed by why, when, where, and especially **how to write them for TudatPy**.
You will also find [ad-hoc docstrings templates](#docstrings-templates).

> [!NOTE]
> Before diving into this guide, you should be familiar with the page: [Exposing C++ to Python](https://tudat-developer.readthedocs.io/en/latest/primer/software/exposing_cpp.html#exposing-c-to-python).

## What are docstrings?
Docstrings are special comments in your code that explain what it does and how to use it. In Tudatpy, we use these docstrings to generate both our [*API documentation*](https://py.api.tudat.space/en/latest/) and our stubs that are used by an IDE for autocompletion \
In **C++**, docstrings are written using **raw string literals** (`R"(...)`). In **python**, they are written using **triple quotes** (`"""`). Since most Tudatpy functionality is implemented in C++ and exposed to Python using pybind11, most docstrings are added to the C++ source code. \
Just as an example, here is the actual tudatpy exposure and docstring for the function `body_origin_link_end_id()` of the `estimation_setup.observable_models_setup.links` module. \
For context: this function enables the creation of a link identifier (e.g., receiver, transmitter, etc.) for a specified body.

``` C++

m.def( "body_origin_link_end_id",
           py::overload_cast< const std::string& >( &tom::linkEndId ),
           py::arg( "body_name" ),
           R"doc(

 Function to create a link end identifier for the origin (typically center of mass) of a body.

 Function to create a link end identifier for the origin (typically center of mass) of a body.
 Using this option will simulate the origin of a body transmitter, receiving, etc. the observation.
 Although this is typically not physically realistic, it can be a useful approximation, in particular for simulation studies.


 Parameters
 ----------
 body_name : str
     Name of the body

 Returns
 -------
 LinkEndId
     A LinkEndId object representing the center of mass of a body

 Examples
 --------
 .. code-block:: python

     # Code Snippet to showcase the use of the body_origin_link_end_id
     from tudatpy.estimation.observable_models_setup import links

     # Input of body_origin_link_end_id are strings (name of bodies, or satellites, or ground stations, etc...)
     receiver = "Earth"
     transmitter = "Delfi-C3"

     # Call and print links.body_origin_link_end_id with the proper inputs (receiver, transmitter)
     # a LinkEndId object is returned for both receiver and transmitter
     print(links.body_origin_link_end_id(receiver))
     print(links.body_origin_link_end_id(transmitter))

     )doc" );

```


This docstring is processed to generate the corresponding [*API documentation entry*](https://py.api.tudat.space/en/latest/estimation/observable_models_setup/links.html#tudatpy.estimation.observable_models_setup.links.body_origin_link_end_id) as well as the stubs 



## Why use docstrings? 
- Clarity for others (and future you!): makes your code easier to understand and maintain. 
- Professionalism: well-documented code is easier to share and collaborate on. 
- Integration with tools: Docstrings work with IDEs, linters, and tools like help() in Python to provide instant documentation.

## When to write docstrings? 

- When adding a new functionality
- Whenever you make use of an undocumented functionality 

## Where to Write Docstrings?

As for tudatpy, the source of docstrings is located in the same files where the C++ code is exposed to Python. For the example above, this is [*expose_links.cpp*](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/estimation/observable_models_setup/links/expose_links.cpp) 

## How to Write Docstrings?
Adding docstrings to a function, class or enumeration within a given namespace becomes straightforward once you establish clear rules for writing them.
To ensure consistency, we follow the [numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html) documentation style. As a result, in our API reference each function or class can accept all the fields specified by numpydoc (see [here](https://numpydoc.readthedocs.io/en/latest/format.html#sections) for an extensive list of available fields).

### Documenting Functions
While the [numpydoc list of available fields](https://numpydoc.readthedocs.io/en/latest/format.html#sections) is extensive, for functions we focus on four main fields:

1. Description - a few sentences giving a **short and an extended description**. Typically, the short description is just the first sentence of the extended one (see example below). 
2. Parameters - description of the function arguments, keywords and their respective types.
3. Returns - description of the returned values and their respective types.
4. Examples -  this field is meant to illustrate usage through a small, working and commented **code snippet**.

> [!NOTE]
> Although optional, including the **Examples** section is highly encouraged.

One example is often more valuable than words, so let's examine the docstrings for the `body_origin_link_end_id()` function of the `observation` module.

``` C++
    R"doc(

 Function to create a link end identifier for the origin (typically center of mass) of a body.

 Function to create a link end identifier for the origin (typically center of mass) of a body.
 Using this option will simulate the origin of a body transmitter, receiving, etc. the observation.
 Although this is typically not physically realistic, it can be a useful approximation, in particular for simulation studies.


 Parameters
 ----------
 body_name : str
     Name of the body

 Returns
 -------
 LinkEndId
     A LinkEndId object representing the center of mass of a body

 Examples
 --------
 .. code-block:: python

     # Code Snippet to showcase the use of the body_origin_link_end_id
     from tudatpy.estimation.observable_models_setup import links

     # Input of body_origin_link_end_id are strings (name of bodies, or satellites, or ground stations, etc...)
     receiver = "Earth"
     transmitter = "Delfi-C3"

     # Call and print links.body_origin_link_end_id with the proper inputs (receiver, transmitter)
     # a LinkEndId object is returned for both receiver and transmitter
     print(links.body_origin_link_end_id(receiver))
     print(links.body_origin_link_end_id(transmitter))

     )doc" );
```

Notice that among the four fields, the Summary is the only one that doesn’t require a keyword to initialize. The other three fields are initialized using the following format:

``` C++
<field_name> 
------------
```

Moreover, the `Examples` block should always specify the directive `.. code-block:: python`, telling the documentation tool to treat the next block of text as code written in Python.
``` C++
Examples
--------
.. code-block:: python
```

### Documenting Classes

Classes are documented in a more minimalistic manner, focused more on code design and hierarchy and less on the functional aspects.
We focus on just two fields:

1. Summary - a few sentences giving an extended description
2. Examples -  this field is meant to illustrate usage

> [!NOTE]
> Although optional, including the **Examples** section is highly encouraged.

We distinguish between **base classes** and **derived classes**.

- **Base Class**: it is a class from which other (derived) classes can "inherit" properties and methods, and then add their own.
- **Derived Class**: inherits attributes and methods from the **base class**. A derived class has all members of its base class, along with its own additional properties.

#### Documenting a Base Class

Base classes have to be identified as such in the description. For instance, let's show the docstrings for the LightTimeConvergenceCriteria base class.
Notice how the first line (short description) matches the first sentence of the extended description. 
Also notice how the Examples field specifies the `.. code-block:: python` directive.
``` C++
    R"doc(    

        Base class for criteria of light time convergence.

        Base class for criteria of light time convergence.
        This class is not used for calculations of corrections, but is used for the purpose of defining the light time convergence criteria.
        Specific light time convergence criteria must be defined using an object derived from this class.
        Instances of this class are typically created via the :func:`~tudatpy.numerical_simulation.estimation_setup.observation.light_time_convergence_settings` function.

        Examples
        --------
        .. code-block:: python

            # Code snippet to show the creation of a LightTimeConvergenceCriteria object
            from tudatpy.numerical_simulation.estimation_setup import observation

            # Create Default Light Time Convergence Settings (no args specified = setting default arguments)
            light_time_convergence_settings = observation.light_time_convergence_settings()

            # Show that it is an LightTimeConvergenceCriteria object.
            print(light_time_convergence_settings)


       )doc" );
```
#### Documenting a Derived Class

Derived classes follow the same rules as [base classes](#documenting-a-base-class) and should be clearly identified as such in the description.
The corresponding base class should also be mentioned. 

### Enumerations
Enumerations follow the same rules as [base and derived classes](#documenting-a-base-class) and should be clearly identified as such in the description.

### Documenting Constants
Different from the previous exposure methods, constants are not documented in the C++ or Python source code directly, but are documented in the corresponding `.rst` file.
Since constants are exposed as module attributes, they cannot be assigned a docstring with pybind11 natively. Instead, the automatically generated docstring from autodoc is overwritten with a custom docstring (see https://github.com/tudat-team/tudatpy/pull/240 for details).

To add or modify a constants docstring, go to the **source/constants.rst** file, add the to-be-documented constant using the `.. autodata::` directive and add the docstring as such:

```rst
.. autodata:: tudatpy.constants.SEA_LEVEL_GRAVITATIONAL_ACCELERATION
    
    Standard gravitational acceleration at sea-level.
    
```
The constants type will be automatically inferred from the variable type and prepended to the docstring using the [process_constants_docstring](https://github.com/tudat-team/tudatpy/blob/develop/source/conf.py#L95) function.

## Best Practices

### Use Raw String Literals for Docstrings
Always use `R"doc(...)doc"` for multi-line docstrings to avoid escaping issues:

```cpp
R"doc(
Multi-line docstring
with special characters: \n, ", etc.
)doc"
```

### Provide Type Hints via Docstrings
Since pybind11 doesn't auto-generate type stubs, include types in docstrings:

```cpp
R"doc(
Parameters
----------
position : numpy.ndarray
    3D position vector.
time : float
    Time in seconds.
)doc"
```

# Docstrings Templates
As an additional resource, we have assembled some templates to kickstart the writing process of docstrings.

> [!NOTE]
> All templates assume you are already in the namespace and you have already defined the `get_docstring()` function defined in the [namespaces section](#namespaces).


## Functions Template
``` C++
    R"doc(  

        Function for ... (short description - first line of extended description)
        
        Function for ... (extended description)
        Associated base class: :class:'<base_class>'
        
        Parameters
        ----------
        <arg_name> : <arg_type>
            <add_description>
        
        Returns
        -------
        <return_type>
            <add_description>
        
        Examples
        --------
        .. code-block:: python

        # Code Snippet to showcase the use of the <function_name> function
            <code_snippet>

     )doc" );
```

## Base Classes Template
``` C++
    R"doc(  

        Base class for defining settings for ...
        
        Base class for defining settings for ...
        This class ...
        Instances of this class are typically created via the :func:`<function_name(s)>` function(s).
        
        Examples
        --------
        .. code-block:: python

            # Code snippet to show the creation of a <base_class_name> object
            <code_snippet>

     )doc" );
```

## Derived Classes Template
``` C++
    R"doc(  

        Derived class for defining settings for ...
        
        Derived class for defining settings for ...
        This class, derived from <base_class_name> ...
        Instances of this class are typically created via the :func:`<function_name(s)>` function(s).
        
        Examples
        --------
        .. code-block:: python

            # Code snippet to show the creation of a <derived_class_name> object
            <code_snippet>

     )doc" );
```

## Enumerations Template

``` C++
    R"doc(  

        Enumeration of available link end types.
        
        Examples
        --------
        .. code-block:: python

            <code_snippet>

     )doc" );
```
