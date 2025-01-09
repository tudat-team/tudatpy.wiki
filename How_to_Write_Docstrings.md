# How to Write Docstrings

This guide explains how to write docstrings for tudatpy.

> **_NOTE:_**  
> Before diving into this guide, you should be familiar with the page: [API structure definition](add link) and [Exposing C++ to Python](add_link).

## What are docstrings? 
Docstrings are special comments in your code that explain what it does and how to use it. \
In **C++**, they are written using **raw string literals** (`R"(...)`). In **python**, they are written using **triple quotes** (`"""`). \
Just as an example, here is the actual tudatpy docstring for the function `body_origin_link_end_id()` of the `estimation_setup.observation` module.
``` C++
R"(
        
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
    from tudatpy.numerical_simulation.estimation_setup import observation

    # Input of body_origin_link_end_id are strings (name of bodies, or satellites, or ground stations, etc...)
    receiver = "Earth"
    transmitter = "Delfi-C3"

    # Call and print observation.body_origin_link_end_id with the proper inputs (receiver, transmitter)
    # a LinkEndId object is returned for both receiver and transmitter
    print(observation.body_origin_link_end_id(receiver))
    print(observation.body_origin_link_end_id(transmitter))
    
    
)";

```

## Why use docstrings? 
- Clarity for others (and future you!): makes your code easier to understand and maintain. 
- Professionalism: well-documented code is easier to share and collaborate on. 
- Integration with tools: Docstrings work with IDEs, linters, and tools like help() in Python to provide instant documentation.

The source of docstrings is located in the [*tudatpy/kernel/docstrings.h*](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/kernel/docstrings.h) file.
This is a very long file that, at a first glance, might seem complex, but gets very clear as soon as you start familiarizing with it. Let's give it a shot, shall we?

## When to write docstrings? 

- When adding a new functionality
- Whenever you make use of an undocumented functionality 

More in general, it's always a good time to write docstrings! 😜 

## Where to Write Docstrings?
As for tudatpy, the source of docstrings is located in the [*tudatpy/kernel/docstrings.h*](https://github.com/tudat-team/tudatpy/blob/develop/tudatpy/kernel/docstrings.h) file.
This is a very long file that, at a first glance, might seem complex, but gets very clear as soon as you start familiarizing with it. Let's give it a shot, shall we? \
For this purpose in mind, let's first take a look at how the docstrings.h file is made, and then let's take a look at the body_origin_link_end_id function of the observation module, whose docstring we have already encountered above.


