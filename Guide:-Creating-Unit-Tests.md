# Guide: Creating Unit Tests

## Purpose
To establish conventions and best practices for writing robust unit tests in C++ and Python.

## Prerequisites
- A built version of Tudatpy.
- Familiarity with the feature you are testing.

## Scope
Covers file naming, directory structure, and framework specifics (Boost.Test, pytest).

---

Unit tests are essential for maintaining code quality and ensuring that new features work correctly without breaking existing functionality. This guide outlines the conventions and best practices for writing unit tests in the tudatpy project, covering both C++ and Python tests.

---

## Overview

The tudatpy project uses different testing frameworks depending on the language:
- **C++ Tests**: Use the [Boost.Test](https://www.boost.org/doc/libs/release/libs/test/doc/html/index.html) framework
- **Python Tests**: Use the [pytest](https://docs.pytest.org/) framework

All tests are located in the **tests** directory at the repository root and are executed using [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html), CMake's testing tool.

---

## 1. C++ Unit Tests

### 1.1. File Naming Conventions

C++ test files follow a consistent naming pattern:
- **Format**: `test_<feature_name>.cpp`
- **Location**: Organized in subdirectories within **tests** that mirror the source code structure
- **Examples**:
  - `test_body.cpp` - Tests for body-related functionality
  - `test_ephemeris.cpp` - Tests for ephemeris calculations
  - `test_propagation_setup.cpp` - Tests for propagation setup functions

### 1.2. Test Structure

Each C++ test file should follow this general structure:

```cpp
// filepath: tests/<subdirectory>/test_<feature_name>.cpp

#define BOOST_TEST_DYN_LINK
#define BOOST_TEST_MAIN

#include <boost/test/unit_test.hpp>

// Include necessary headers from tudatpy
#include "tudat/simulation/simulation.h"
// ... other includes

namespace tudat
{
namespace unit_tests
{

BOOST_AUTO_TEST_SUITE( test_<feature_name> )

// Individual test case
BOOST_AUTO_TEST_CASE( testSpecificFunctionality )
{
    // Arrange: Set up test data and environment
    double expectedValue = 1.0;
    
    // Act: Execute the function being tested
    double actualValue = someFunction();
    
    // Assert: Verify the results
    BOOST_CHECK_CLOSE_FRACTION( actualValue, expectedValue, 1.0e-15 );
}

// Another test case
BOOST_AUTO_TEST_CASE( testEdgeCase )
{
    // Test edge cases and boundary conditions
    // ...
}

BOOST_AUTO_TEST_SUITE_END()

} // namespace unit_tests
} // namespace tudat
```

### 1.3. Key Boost.Test Macros

- **`BOOST_AUTO_TEST_SUITE( suite_name )`**: Groups related tests together
- **`BOOST_AUTO_TEST_CASE( test_name )`**: Defines an individual test case
- **`BOOST_CHECK( condition )`**: Checks a boolean condition (test continues if it fails)
- **`BOOST_REQUIRE( condition )`**: Requires a condition (test stops if it fails)
- **`BOOST_CHECK_CLOSE_FRACTION( val1, val2, tolerance )`**: Checks floating-point equality within a relative tolerance
- **`BOOST_CHECK_SMALL( value, tolerance )`**: Checks that a value is close to zero
- **`BOOST_CHECK_EQUAL( val1, val2 )`**: Checks exact equality

### 1.4. Best Practices for C++ Tests

1. **Use Appropriate Tolerances**: For floating-point comparisons, choose tolerances that reflect the numerical precision of your calculations (typically `1.0e-14` to `1.0e-15` for double precision).

2. **Test Multiple Scenarios**: Include tests for:
   - Normal operation (happy path)
   - Edge cases (empty inputs, boundary values)
   - Invalid inputs (if applicable)

3. **Keep Tests Independent**: Each test case should be self-contained and not depend on the state from other tests.

4. **Use Descriptive Names**: Test case names should clearly describe what is being tested (e.g., `testKeplerianToCartesianConversion`).

5. **Add Comments**: Explain complex setup or non-obvious assertions.

### 1.5. Adding C++ Tests to CMake

C++ tests in tudatpy are organized in a hierarchical directory structure under **tests/test_tudat/src/** that mirrors the main source code organization. The structure includes subdirectories such as:

- **tests/test_tudat/src/astro/** - Astrodynamics tests (aerodynamics, ephemerides, gravitation, propagators, etc.)
- **tests/test_tudat/src/basics/** - Basic functionality tests
- **tests/test_tudat/src/interface/** - Interface tests (SPICE, JSON, SOFA)
- **tests/test_tudat/src/math/** - Mathematical functions tests
- **tests/test_tudat/src/simulation/** - Simulation framework tests
- **tests/test_tudat/src/io/** - Input/output tests
- **tests/test_tudat/src/support/** - Support utilities tests

#### Adding a New Test

To add a new C++ test:

1. **Create your test file** in the appropriate subdirectory following the naming convention `test_<feature_name>.cpp`.

2. **Locate the corresponding `CMakeLists.txt`** in that subdirectory. For example:
   - For propagation tests: `tests/test_tudat/src/astro/propagators/CMakeLists.txt`
   - For JSON interface tests: `tests/test_tudat/src/interface/json/CMakeLists.txt`

3. **Add your test** to the `CMakeLists.txt` using the `TUDAT_ADD_TEST_CASE` macro:

```cmake
TUDAT_ADD_TEST_CASE(YourTestName PRIVATE_LINKS tudat_json_interface_library ${Tudat_PROPAGATION_LIBRARIES})
```

The macro follows this pattern:
- **First argument**: The test name (without the `test_` prefix or `.cpp` extension)
- **PRIVATE_LINKS**: Keyword followed by the required libraries
- **Libraries**: Link against the appropriate Tudat libraries based on what your test needs:
  - `${Tudat_PROPAGATION_LIBRARIES}` - For propagation and dynamics tests
  - `${Tudat_ESTIMATION_LIBRARIES}` - For estimation and observation tests (requires `BUILD_WITH_ESTIMATION_TOOLS`)
  - Specific libraries like `tudat_json_interface_library` for interface tests

4. **Conditional compilation**: Some tests are only built when specific features are enabled:

```cmake
if (BUILD_WITH_ESTIMATION_TOOLS)
    TUDAT_ADD_TEST_CASE(Observation PRIVATE_LINKS tudat_json_interface_library ${Tudat_ESTIMATION_LIBRARIES})
endif ()
```

#### Example: Adding a Propagation Test

If you create a new test file `tests/test_tudat/src/astro/propagators/test_encke_propagator.cpp`:

1. Open `tests/test_tudat/src/astro/propagators/CMakeLists.txt`
2. Add the line:
```cmake
TUDAT_ADD_TEST_CASE(EnckePropagator PRIVATE_LINKS ${Tudat_PROPAGATION_LIBRARIES})
```

The test will be automatically discovered and registered with CTest during the CMake configuration phase.

---

## 2. Python Unit Tests

### 2.1. File Naming Conventions

Python test files follow the pytest naming convention:
- **Format**: `test_<feature_name>.py`
- **Location**: Organized in the **tests/test_tudatpy/** directory
- **Examples**:
  - `test_numerical_simulation.py`
  - `test_data_horizons.py`
  - `test_data_mpc.py`
  - `test_processTrk234.py`

### 2.2. Test Structure

Each Python test file should follow this structure:

```python
# filepath: tests/test_tudatpy/test_<feature_name>.py

"""
Description of what this test module covers.
"""

import pytest
import numpy as np
from tudatpy.kernel import numerical_simulation
from tudatpy.kernel.numerical_simulation import environment_setup
# ... other imports


class TestFeatureName:
    """Test suite for <feature name> functionality."""
    
    def test_basic_functionality(self):
        """Test the basic functionality of <feature>."""
        # Arrange
        expected_value = 1.0
        
        # Act
        actual_value = some_function()
        
        # Assert
        assert actual_value == pytest.approx(expected_value, rel=1e-15)
    
    def test_edge_case(self):
        """Test edge cases and boundary conditions."""
        # Test implementation
        pass
    
    def test_raises_exception(self):
        """Test that invalid inputs raise appropriate exceptions."""
        with pytest.raises(ValueError):
            some_function(invalid_input)


def test_standalone_function():
    """Tests can also be defined as standalone functions."""
    # Test implementation
    pass
```

### 2.3. Key pytest Features

- **Test Discovery**: pytest automatically discovers test files and functions that follow naming conventions (`test_*.py` and `test_*()` or `*_test.py` and `*_test()`)
- **`pytest.approx()`**: For floating-point comparisons with tolerance
- **`pytest.raises()`**: Context manager for testing exceptions
- **Fixtures**: Use `@pytest.fixture` for reusable test data or setup
- **Parametrization**: Use `@pytest.mark.parametrize` to run the same test with different inputs

### 2.4. Common Assertions

```python
# Exact equality
assert actual == expected

# Floating-point comparison
assert actual == pytest.approx(expected, rel=1e-15)

# Array comparisons (using numpy)
np.testing.assert_array_almost_equal(actual_array, expected_array, decimal=14)
np.testing.assert_allclose(actual_array, expected_array, rtol=1e-15)

# Check for exceptions
with pytest.raises(ExceptionType):
    function_that_should_raise()

# Check exception with message matching
with pytest.raises(ValueError, match="Invalid gravitational parameter"):
    function_with_specific_error()

# Boolean checks
assert condition
assert not condition

# Check if paths exist
assert os.path.exists(path)

# Check for null bytes (platform-specific tests)
assert '\x00' not in string_value
```

### 2.5. Using Fixtures

Fixtures are a powerful pytest feature for setting up reusable test data:

```python
@pytest.fixture
def simple_bodies():
    """Create a simple SystemOfBodies for testing."""
    spice.load_standard_kernels()
    body_settings = environment_setup.get_default_body_settings(
        ["Earth", "Moon"], "SSB", "J2000"
    )
    bodies = environment_setup.create_system_of_bodies(body_settings)
    return bodies


def test_with_fixture(simple_bodies):
    """Test that uses the fixture."""
    # simple_bodies is automatically passed to the test
    assert "Earth" in simple_bodies.keys()
    assert "Moon" in simple_bodies.keys()
```

### 2.6. Parametrized Tests

Parametrization allows running the same test with different inputs, improving test coverage while reducing code duplication:

```python
# Define test parameters as a list of tuples
test_cases = [
    (433, "500@399", "J2000", "Earth"),
    (299, "500@SSB", "J2000", "SSB"),
    (-64, "500@SSB", "J2000", "SSB"),
]

@pytest.mark.parametrize("query_id,location,frame_orientation,frame_origin", test_cases)
def test_horizons_query(query_id, location, frame_orientation, frame_origin):
    """Test Horizons query with different parameters."""
    query = HorizonsQuery(
        query_id=query_id,
        location=location,
        epoch_start=datetime.datetime(2020, 1, 1),
        epoch_end=datetime.datetime(2023, 1, 1),
        epoch_step="1d",
    )
    
    # Verify the query was created successfully
    assert query is not None
    
    # Test retrieving Cartesian states
    states = query.cartesian(frame_orientation=frame_orientation)
    assert states.shape[1] == 7  # time + 6 state components
```

### 2.7. Testing with External Data

When testing functionality that relies on external data sources or files:

```python
def test_data_paths_exist():
    """Verify that all required data paths exist."""
    from tudatpy import data
    
    assert os.path.exists(data.get_resource_path())
    assert os.path.exists(data.get_ephemeris_path())
    assert os.path.exists(data.get_spice_kernel_path())
    assert os.path.exists(data.get_atmosphere_tables_path())


def test_download_and_process_file():
    """Test downloading and processing external data."""
    import requests
    
    # Download test data
    url = "https://example.com/data.txt"
    response = requests.get(url)
    assert response.status_code == 200
    
    # Save to temporary location
    tmp_dir = os.getcwd()
    local_file = os.path.join(tmp_dir, "data.txt")
    with open(local_file, "wb") as f:
        f.write(response.content)
    
    # Process the file
    result = process_data_file(local_file)
    assert result is not None
    
    # Cleanup
    os.remove(local_file)
```

### 2.8. Testing Numerical Accuracy

When comparing numerical results (e.g., from different propagation methods or external sources):

```python
def test_compare_propagation_methods(pos_tolerance=1e3, vel_tolerance=1e-3):
    """Compare results from two different propagation methods."""
    # Setup simulation
    times = np.linspace(0, 86400, 100)  # 1 day, 100 points
    
    # Method 1: Cowell propagator
    states_cowell = propagate_with_cowell(times)
    
    # Method 2: Encke propagator
    states_encke = propagate_with_encke(times)
    
    # Compare results
    diff = np.abs(states_cowell - states_encke)
    max_pos_diff = diff[:, 0:3].max()
    max_vel_diff = diff[:, 3:6].max()
    
    assert max_pos_diff < pos_tolerance
    assert max_vel_diff < vel_tolerance


def test_state_conversion_accuracy():
    """Test accuracy of state element conversions."""
    # Define initial Keplerian elements
    gravitational_parameter = 3.986004418e14
    keplerian_elements = np.array([
        7000.0e3,  # Semi-major axis (m)
        0.01,      # Eccentricity
        np.deg2rad(45.0),  # Inclination (rad)
        0.0,       # RAAN (rad)
        0.0,       # Argument of periapsis (rad)
        0.0        # True anomaly (rad)
    ])
    
    # Convert to Cartesian
    cartesian_state = element_conversion.keplerian_to_cartesian(
        keplerian_elements, gravitational_parameter
    )
    
    # Convert back to Keplerian
    keplerian_recovered = element_conversion.cartesian_to_keplerian(
        cartesian_state, gravitational_parameter
    )
    
    # Verify round-trip conversion
    np.testing.assert_array_almost_equal(
        keplerian_elements, keplerian_recovered, decimal=10
    )
```

### 2.9. Context Managers for Exception Testing

Use context managers to test expected exceptions with detailed control:

```python
def test_error_handling_with_context():
    """Test that specific errors are raised with correct messages."""
    from contextlib import nullcontext as does_not_raise
    
    test_cases = [
        (valid_input, does_not_raise()),
        (invalid_input, pytest.raises(ValueError)),
        (wrong_type, pytest.raises(TypeError)),
    ]
    
    for input_data, expectation in test_cases:
        with expectation:
            process_data(input_data)
```

### 2.10. Best Practices for Python Tests

1. **Use Classes for Organization**: Group related tests in classes for better structure:
   ```python
   class TestPropagation:
       """Tests for propagation functionality."""
       
       def test_cowell_propagator(self):
           pass
       
       def test_encke_propagator(self):
           pass
   ```

2. **Descriptive Docstrings**: Add clear docstrings explaining what each test validates:
   ```python
   def test_ephemeris_interpolation():
       """
       Test that ephemeris interpolation produces accurate results
       for both position and velocity components.
       """
   ```

3. **Appropriate Tolerances**: Choose tolerances based on the physical problem:
   - Position comparisons: typically 1-1000 m depending on application
   - Velocity comparisons: typically 1e-3 to 1 m/s
   - Dimensionless quantities: typically 1e-12 to 1e-15

4. **Test Isolation**: Ensure tests don't depend on each other:
   ```python
   def setup_method(self):
       """Run before each test method."""
       self.bodies = create_test_bodies()
   
   def teardown_method(self):
       """Run after each test method."""
       # Cleanup if necessary
       pass
   ```

5. **Use Fixtures for Common Setup**: Avoid code duplication with fixtures:
   ```python
   @pytest.fixture
   def simulation_environment():
       """Create a standard simulation environment."""
       spice.load_standard_kernels()
       bodies = environment_setup.create_simplified_system_of_bodies()
       return bodies
   ```

6. **Parametrize Similar Tests**: Instead of writing multiple similar tests:
   ```python
   @pytest.mark.parametrize("propagator_type,tolerance", [
       ("cowell", 1e-10),
       ("encke", 1e-12),
       ("gauss_keplerian", 1e-8),
   ])
   def test_propagator_accuracy(propagator_type, tolerance):
       result = propagate(propagator_type)
       assert verify_accuracy(result) < tolerance
   ```

7. **Test Documentation Examples**: If your code includes usage examples in docstrings, add corresponding tests:
   ```python
   def test_docstring_example():
       """Verify that the example in the docstring works."""
       # Copy the example code from the docstring
       # and verify it executes without errors
   ```

8. **Platform-Specific Tests**: Use markers for platform-dependent tests:
   ```python
   @pytest.mark.skipif(sys.platform == "win32", reason="Unix-only test")
   def test_unix_specific_feature():
       pass
   ```

9. **Skip Long-Running Tests**: Mark tests that take a long time:
   ```python
   @pytest.mark.slow
   def test_long_propagation():
       """This test takes several minutes to complete."""
       pass
   ```
   
   Run only fast tests with: `pytest -m "not slow"`

10. **Compare Against Reference Data**: When possible, validate against known results:
    ```python
    def test_against_spice_ephemeris():
        """Compare custom ephemeris against SPICE kernels."""
        times = np.linspace(start_epoch, end_epoch, 100)
        
        for time in times:
            custom_state = get_custom_ephemeris(time)
            spice_state = spice.get_body_cartesian_state_at_epoch(
                "Venus", "Earth", "J2000", "NONE", time
            )
            
            position_error = np.linalg.norm(custom_state[:3] - spice_state[:3])
            assert position_error < 1e3  # 1 km tolerance
    ```

---

## 3. Running Tests

### 3.1. Running All Tests

From the **build** directory:

```bash
ctest
```

Or with verbose output:

```bash
ctest -V
```

### 3.2. Running Specific Tests

Run tests matching a pattern:

```bash
ctest -R <pattern>
```

For example, to run only propagation tests:

```bash
ctest -R propagation
```

### 3.3. Running Python Tests Directly

You can also run pytest directly for more detailed output:

```bash
pytest tests/
```

Run a specific test file:

```bash
pytest tests/test_propagation.py
```

Run tests with verbose output:

```bash
pytest -v tests/
```

Run a specific test function:

```bash
pytest tests/test_propagation.py::TestPropagation::test_basic_propagation
```

---

## 4. Test Coverage Guidelines

When adding new features or fixing bugs, ensure that your tests cover:

1. **Normal Operation**: The primary use case(s) of your feature
2. **Edge Cases**: Boundary conditions, empty inputs, maximum values
3. **Error Handling**: Invalid inputs should raise appropriate exceptions
4. **Integration**: How your feature interacts with existing functionality
5. **Performance**: For critical code paths, consider adding performance benchmarks

---

## 5. Continuous Integration

All tests are automatically run by the CI system when you:
- Create a pull request
- Push commits to an open pull request
- Merge to the `develop` branch

**Your PR will not be merged if tests fail.** Always run tests locally before pushing to ensure they pass.

---

## 6. Common Patterns and Examples

### 6.1. Testing Numerical Accuracy

```cpp
// C++
BOOST_AUTO_TEST_CASE( testNumericalAccuracy )
{
    Eigen::Vector3d result = computeVector();
    Eigen::Vector3d expected(1.0, 2.0, 3.0);
    
    for(int i = 0; i < 3; i++)
    {
        BOOST_CHECK_CLOSE_FRACTION(result(i), expected(i), 1.0e-15);
    }
}
```

```python
# Python
def test_numerical_accuracy():
    result = compute_vector()
    expected = np.array([1.0, 2.0, 3.0])
    
    np.testing.assert_array_almost_equal(result, expected, decimal=14)
```

### 6.2. Testing State Conversions

```python
def test_keplerian_to_cartesian_conversion():
    """Test conversion from Keplerian to Cartesian elements."""
    # Define Keplerian elements
    gravitational_parameter = 3.986004418e14
    keplerian_elements = np.array([
        7000.0e3,  # Semi-major axis (m)
        0.01,      # Eccentricity
        np.deg2rad(45.0),  # Inclination (rad)
        0.0,       # Argument of periapsis (rad)
        0.0,       # Right ascension of ascending node (rad)
        0.0        # True anomaly (rad)
    ])
    
    # Convert to Cartesian
    cartesian_state = element_conversion.keplerian_to_cartesian(
        keplerian_elements, gravitational_parameter
    )
    
    # Convert back to Keplerian
    keplerian_recovered = element_conversion.cartesian_to_keplerian(
        cartesian_state, gravitational_parameter
    )
    
    # Check round-trip conversion
    np.testing.assert_array_almost_equal(
        keplerian_elements, keplerian_recovered, decimal=10
    )
```

### 6.3. Testing Exception Handling

```python
def test_invalid_input_raises_error():
    """Test that invalid inputs raise appropriate errors."""
    with pytest.raises(RuntimeError, match="Invalid gravitational parameter"):
        element_conversion.keplerian_to_cartesian(
            keplerian_elements=[7000.0e3, 0.01, 0.0, 0.0, 0.0, 0.0],
            gravitational_parameter=-1.0  # Invalid negative value
        )
```
