# Architecture: Python Bindings

## Purpose
To explain the mechanism of exposing C++ functionality to Python via pybind11.

## Prerequisites
- C++ and Python proficiency.
- Familiarity with [Architecture: Software](Architecture - Software.md).

## Scope
Covers directory structure, binding flow, and pybind11 patterns.

---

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

For specific docstring formatting rules and standards, refer to [Guide: Writing Docstrings for Tudatpy](Guide:-Writing-Docstrings-for-Tudatpy.md).

### 1. Always Specify Argument Names

```cpp
// Good
m.def("function", &func, py::arg("param1"), py::arg("param2"));

// Bad
m.def("function", &func);  // Arguments unnamed in Python
```

### 2. Use Shared Pointers for Classes

```cpp
py::class_<MyClass, std::shared_ptr<MyClass>>(m, "MyClass")
```

This ensures proper memory management when objects are shared between C++ and Python.

### 3. Template Instantiation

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

### 4. Handle Exceptions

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
- [Guide: Writing Docstrings for Tudatpy](Guide - Writing Docstrings for Tudatpy.md)
- [Guide: Coding Guidelines](Guide - Coding Guidelines.md)
- [Guide: Building the API Documentation](Guide - Building the API Documentation.md)
