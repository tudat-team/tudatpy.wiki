# Guide: Python Bindings Architecture

This guide explains how tudatpy exposes C++ functionality to Python using pybind11, combining both C++-native and Python-native code to create a seamless Python interface for the Tudat astrodynamics library.

---

## Overview

Tudatpy uses [pybind11](https://pybind11.readthedocs.io/) to create Python bindings for the C++ Tudat library. This allows users to access high-performance C++ implementations through an intuitive Python interface while maintaining the flexibility to extend functionality with pure Python code.

### Key Components

1. **C++ Core (tudat)**: High-performance astrodynamics algorithms
2. **C++ Bindings (tudatpy/src)**: Pybind11 exposure code
3. **Python Layer (tudatpy/tudatpy)**: Pure Python extensions and utilities
4. **Kernel Module**: The compiled Python extension containing all C++ bindings

---

## Architecture Overview

### Directory Structure

```
tudatpy/
├── src/tudatpy/              # C++ binding code
│   ├── kernel.cpp            # Main module definition
│   ├── add_astro_to_kernel.cpp
│   └── astro/                # Astro submodule bindings
│       ├── expose_astro.cpp
│       ├── expose_astro.h
│       └── fundamentals/
│           ├── expose_fundamentals.cpp
│           └── expose_fundamentals.h
└── tudatpy/                  # Python package
    ├── __init__.py
    └── astro/
        ├── __init__.py
        └── fundamentals/
            └── __init__.py   # Re-exports from kernel
```

### Binding Flow

1. **C++ Exposure Files** (`expose_*.cpp`) define pybind11 bindings
2. **Kernel Assembly** (`add_*_to_kernel.cpp`) aggregates bindings into submodules
3. **Main Kernel** (`kernel.cpp`) creates the top-level extension module
4. **Python Layer** (`__init__.py` files) imports and potentially extends the kernel

---

## The Link Between Python and C++

### Module Hierarchy

The binding architecture creates a hierarchical module structure:

```python
tudatpy.kernel          # Compiled C++ extension
    ├── math            # Mathematical utilities
    ├── astro           # Astrodynamics functions
    │   ├── fundamentals
    │   ├── element_conversion
    │   └── ...
    ├── dynamics        # Simulation dynamics
    └── ...
```

Each submodule is created through a chain of function calls:

1. **kernel.cpp** creates the top-level module and delegates to `add_*_to_kernel()` functions
2. **add_astro_to_kernel.cpp** creates the `astro` submodule and calls `expose_astro()`
3. **expose_astro.cpp** creates sub-submodules (e.g., `fundamentals`) and calls their expose functions
4. **expose_fundamentals.cpp** defines the actual bindings (functions, classes, etc.)

### Example: Shadow Function Binding

Let's trace how `compute_shadow_function` is exposed:

**C++ Implementation** (in Tudat core library):
```cpp
// tudat/include/tudat/astro/basic_astro/missionGeometry.h
namespace tudat::mission_geometry {
    double computeShadowFunction(
        const Eigen::Vector3d& occultedBodyPosition,
        const double occultedBodyRadius,
        const Eigen::Vector3d& occultingBodyPosition,
        const double occultingBodyRadius,
        const Eigen::Vector3d& satellitePosition
    );
}
```

**Pybind11 Binding**:
```cpp
// src/tudatpy/astro/fundamentals/expose_fundamentals.cpp
void expose_fundamentals(py::module &m) {
    m.def("compute_shadow_function",
          &tmg::computeShadowFunction,
          py::arg("occulted_body_position"),
          py::arg("occulted_body_radius"),
          py::arg("occulting_body_position"),
          py::arg("occulting_body_radius"),
          py::arg("satellite_position"),
          R"doc(...)doc");
}
```

**Python Access**:
```python
from tudatpy.kernel.astro.fundamentals import compute_shadow_function
# or via re-export:
from tudatpy.astro.fundamentals import compute_shadow_function
```

---

## Combining Python-Native and C++-Native Code

### The Kernel Pattern

Tudatpy uses a "kernel" pattern where compiled C++ bindings are re-exported through pure Python modules:

**Compiled Kernel** (`tudatpy.kernel`):
- Contains all C++ bindings
- Created by pybind11 compilation
- Direct access to high-performance C++ code

**Python Layer** (`tudatpy`):
- Re-exports kernel functionality
- Adds pure Python utilities
- Provides a cleaner, more Pythonic interface

### Re-export Example

```python
# src/tudatpy/astro/fundamentals/__init__.py
from tudatpy.kernel.astro.fundamentals import *
```

This pattern allows users to import from `tudatpy.astro.fundamentals` instead of the more verbose `tudatpy.kernel.astro.fundamentals`, while maintaining the flexibility to add Python-only code to the same namespace.

### Extending with Pure Python

You can add Python-only functionality alongside C++ bindings:

```python
# src/tudatpy/astro/fundamentals/__init__.py
from tudatpy.kernel.astro.fundamentals import *

# Pure Python extension
def helper_function(arg1, arg2):
    """A Python-only helper function."""
    result = compute_shadow_function(...)  # Uses C++ binding
    return process_result(result)
```

---

## Pybind11 Binding Examples

### Exposing Functions

#### Basic Function Binding

```cpp
void expose_fundamentals(py::module &m) {
    m.def("function_name",
          &namespace::functionName,
          py::arg("parameter_name"),
          "Brief description");
}
```

#### Function with Default Arguments

```cpp
m.def("propagate_kepler_orbit",
      &orbital_element_conversions::propagateKeplerOrbit<double>,
      py::arg("initial_state"),
      py::arg("propagation_time"),
      py::arg("gravitational_parameter"),
      py::arg("root_finder") = nullptr,  // Default value
      R"doc(Propagate Kepler orbit...)doc");
```

#### Overloaded Functions

```cpp
// Expose specific overload using py::overload_cast
m.def("convert_to_cartesian",
      py::overload_cast<const Eigen::Vector6d&, double>(
          &orbital_element_conversions::convertKeplerianToCartesianElements<double>
      ),
      py::arg("keplerian_elements"),
      py::arg("gravitational_parameter"));
```

### Exposing Classes

#### Basic Class Binding

```cpp
py::class_<ClassName>(m, "ClassName", "Class description")
    .def(py::init<double, double>(),
         py::arg("param1"),
         py::arg("param2"),
         "Constructor description")
    .def("method_name", &ClassName::methodName,
         py::arg("arg1"),
         "Method description")
    .def_property_readonly("property_name", &ClassName::getPropertyName,
                          "Property description");
```

#### Class with Inheritance

```cpp
// Base class
py::class_<BaseClass, std::shared_ptr<BaseClass>>(
    m, "BaseClass", "Base class description")
    .def("base_method", &BaseClass::baseMethod);

// Derived class
py::class_<DerivedClass, BaseClass, std::shared_ptr<DerivedClass>>(
    m, "DerivedClass", "Derived class description")
    .def(py::init<>())
    .def("derived_method", &DerivedClass::derivedMethod);
```

#### Abstract Base Class

```cpp
// For classes that cannot be instantiated directly
py::class_<AccelerationModel<Eigen::Vector3d>, 
           std::shared_ptr<AccelerationModel<Eigen::Vector3d>>>(
    m, "AccelerationModel3d", "Abstract base class for accelerations")
    .def("get_acceleration", &AccelerationModel<Eigen::Vector3d>::getAcceleration)
    .def("update_members", &AccelerationModel<Eigen::Vector3d>::updateMembers,
         py::arg("current_time") = NAN);
```

### Exposing Enumerations

#### Basic Enum

```cpp
py::enum_<EnumType>(m, "EnumType", "Enum description")
    .value("FIRST_VALUE", EnumType::first_value, "First value description")
    .value("SECOND_VALUE", EnumType::second_value, "Second value description")
    .export_values();  // Allows access without EnumType. prefix
```

#### Enum Class (C++11)

```cpp
py::enum_<AvailableAcceleration>(m, "AvailableAcceleration",
    R"doc(Enumeration of acceleration model types available in simulations.)doc")
    .value("POINT_MASS_GRAVITY", AvailableAcceleration::point_mass_gravity)
    .value("SPHERICAL_HARMONIC_GRAVITY", AvailableAcceleration::spherical_harmonic_gravity)
    .export_values();
```

### Adding Docstrings

#### Function Docstrings (NumPy Style)

```cpp
m.def("compute_shadow_function",
      &tmg::computeShadowFunction,
      py::arg("occulted_body_position"),
      py::arg("occulted_body_radius"),
      py::arg("occulting_body_position"),
      py::arg("occulting_body_radius"),
      py::arg("satellite_position"),
      R"doc(
Compute the shadow function.

Returns the value of the shadow function. Returns 0 if the satellite is in umbra, 
1 if fully exposed, and a value between 0 and 1 if in penumbra or antumbra.

Parameters
----------
occulted_body_position : numpy.ndarray
    Cartesian coordinates of the occulted body (e.g., Sun).
occulted_body_radius : float
    Mean radius of the occulted body.
occulting_body_position : numpy.ndarray
    Cartesian coordinates of the occulting body (e.g., Earth).
occulting_body_radius : float
    Mean radius of the occulting body.
satellite_position : numpy.ndarray
    Cartesian coordinates of the satellite.

Returns
-------
float
    Shadow function value between 0 (umbra) and 1 (fully exposed).

Examples
--------
.. code-block:: python

    import numpy as np
    from tudatpy.astro.fundamentals import compute_shadow_function
    
    sun_position = np.array([0, 0, 0])
    earth_position = np.array([1.5e11, 0, 0])
    satellite_position = np.array([1.5e11 + 6.7e6, 0, 0])
    
    shadow = compute_shadow_function(
        sun_position, 6.96e8,
        earth_position, 6.371e6,
        satellite_position
    )
)doc");
```

#### Class Docstrings

```cpp
py::class_<BodyShapeModel, std::shared_ptr<BodyShapeModel>>(
    m, "BodyShapeModel",
    R"doc(
Base class for body shape models.

Base class for shape models for celestial bodies, such as spheres, ellipsoids,
or polyhedrons. Used to calculate altitude above the surface or determine 
local radius.

See Also
--------
SphericalBodyShapeModel : Spherical shape approximation
OblateSpheroidBodyShapeModel : Flattened sphere approximation
PolyhedronBodyShapeModel : High-fidelity polyhedral shape
)doc")
    .def("get_altitude", &BodyShapeModel::getAltitude,
         py::arg("body_fixed_position"),
         R"doc(
Calculate altitude above the shape.

Parameters
----------
body_fixed_position : numpy.ndarray
    Cartesian position in body-fixed frame.

Returns
-------
float
    Altitude above the body surface.
)doc");
```

---

## Complete Binding Example

Here's a complete example showing how to expose a new module with functions, classes, and enums:

### Step 1: Create Exposure Header

```cpp
// src/tudatpy/astro/my_module/expose_my_module.h
#ifndef TUDATPY_EXPOSE_MY_MODULE_H
#define TUDATPY_EXPOSE_MY_MODULE_H

#include <pybind11/pybind11.h>

namespace py = pybind11;

namespace tudatpy {
namespace astro {
namespace my_module {

void expose_my_module(py::module &m);

}  // namespace my_module
}  // namespace astro
}  // namespace tudatpy

#endif  // TUDATPY_EXPOSE_MY_MODULE_H
```

### Step 2: Implement Exposure

```cpp
// src/tudatpy/astro/my_module/expose_my_module.cpp
#define PYBIND11_DETAILED_ERROR_MESSAGES
#include "expose_my_module.h"

#include <pybind11/eigen.h>
#include <pybind11/stl.h>
#include <tudat/astro/my_feature.h>

namespace py = pybind11;
namespace tmf = tudat::my_feature;

namespace tudatpy {
namespace astro {
namespace my_module {

void expose_my_module(py::module &m) {
    
    // Expose enum
    py::enum_<tmf::OptionType>(m, "OptionType")
        .value("OPTION_A", tmf::OptionType::option_a)
        .value("OPTION_B", tmf::OptionType::option_b)
        .export_values();
    
    // Expose class
    py::class_<tmf::MyClass, std::shared_ptr<tmf::MyClass>>(
        m, "MyClass",
        R"doc(Description of MyClass.)doc")
        .def(py::init<double, tmf::OptionType>(),
             py::arg("parameter"),
             py::arg("option_type"),
             R"doc(Constructor.)doc")
        .def("compute", &tmf::MyClass::compute,
             py::arg("input"),
             R"doc(Compute result from input.)doc")
        .def_property_readonly("value", &tmf::MyClass::getValue,
                              R"doc(Get the stored value.)doc");
    
    // Expose function
    m.def("helper_function",
          &tmf::helperFunction,
          py::arg("input_array"),
          py::arg("scale_factor") = 1.0,
          R"doc(
Helper function description.

Parameters
----------
input_array : numpy.ndarray
    Input data array.
scale_factor : float, optional
    Scaling factor (default: 1.0).

Returns
-------
numpy.ndarray
    Processed array.
)doc");
}

}  // namespace my_module
}  // namespace astro
}  // namespace tudatpy
```

### Step 3: Register with Parent Module

```cpp
// src/tudatpy/astro/expose_astro.h
#include "my_module/expose_my_module.h"

// src/tudatpy/astro/expose_astro.cpp
void expose_astro(py::module &m) {
    // ...existing submodules...
    
    auto my_module = m.def_submodule("my_module");
    my_module::expose_my_module(my_module);
}
```

### Step 4: Create Python Re-export

```python
# src/tudatpy/astro/my_module/__init__.py
from tudatpy.kernel.astro.my_module import *

# Optional: Add pure Python extensions
def python_helper(arg):
    """Pure Python utility function."""
    return MyClass(arg, OptionType.OPTION_A)
```

---

## Best Practices

### 1. Use Raw String Literals for Docstrings

Always use `R"doc(...)doc"` for multi-line docstrings to avoid escaping issues:

```cpp
R"doc(
Multi-line docstring
with special characters: \n, ", etc.
)doc"
```

### 2. Always Specify Argument Names

```cpp
// Good
m.def("function", &func, py::arg("param1"), py::arg("param2"));

// Bad
m.def("function", &func);  // Arguments unnamed in Python
```

### 3. Provide Type Hints via Docstrings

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

### 4. Use Shared Pointers for Classes

```cpp
py::class_<MyClass, std::shared_ptr<MyClass>>(m, "MyClass")
```

This ensures proper memory management when objects are shared between C++ and Python.

### 5. Template Instantiation

Explicitly instantiate templates for the types you need:

```cpp
// For double precision
m.def("convert_elements",
      &convertElements<double>,
      ...);

// If you need multiple precisions, create separate bindings
m.def("convert_elements_long_double",
      &convertElements<long double>,
      ...);
```

### 6. Handle Exceptions

Pybind11 automatically translates C++ exceptions to Python, but you can customize:

```cpp
py::register_exception<CustomException>(m, "CustomException");
```

---

## Common Patterns

### Optional Arguments

```cpp
m.def("function",
      &func,
      py::arg("required_arg"),
      py::arg("optional_arg") = default_value);
```

### Keyword-Only Arguments

```cpp
m.def("function",
      &func,
      py::arg("arg1"),
      py::kw_only(),  // All following args are keyword-only
      py::arg("kwarg1") = value1,
      py::arg("kwarg2") = value2);
```

### Return Value Policies

```cpp
// Return a reference (object owned by C++)
m.def("get_data", &getData, py::return_value_policy::reference);

// Return a copy (Python owns the object)
m.def("get_data", &getData, py::return_value_policy::copy);
```

### Lambda Functions

```cpp
m.def("wrapper_function",
      [](double arg) {
          return complexCppFunction(arg, additionalContext);
      },
      py::arg("arg"));
```

---

## Debugging Tips

### 1. Enable Detailed Error Messages

Always include at the top of binding files:
```cpp
#define PYBIND11_DETAILED_ERROR_MESSAGES
```

### 2. Check Symbol Names

Ensure C++ symbols are correctly namespaced and accessible.

### 3. Verify Template Instantiations

Template functions must be explicitly instantiated for the types you bind.

### 4. Test Incrementally

Add bindings gradually and test each addition before proceeding.

### 5. Use Python Help

```python
import tudatpy
help(tudatpy.astro.fundamentals.compute_shadow_function)
```

---

## Summary

The tudatpy binding architecture provides:

1. **Clean Separation**: C++ bindings in `src/tudatpy`, Python extensions in `tudatpy/`
2. **Hierarchical Organization**: Mirrors the C++ namespace structure
3. **Flexibility**: Combine C++ performance with Python convenience
4. **Extensibility**: Easy to add new bindings or pure Python utilities

By following these patterns and best practices, you can effectively expose C++ functionality to Python users while maintaining a clean, Pythonic interface.

---

## Further Reading

- [Pybind11 Documentation](https://pybind11.readthedocs.io/)
- [Guide: Writing Docstrings for Tudatpy](Guide:-Writing-Docstrings-for-Tudatpy.md)
- [Guide: Coding Guidelines](Guide:-Coding-Guidelines.md)
- [Building the API Documentation](Building-the-API-Documentation.md)
