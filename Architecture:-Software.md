# Architecture: Software

## Purpose
To detail the core design principles of the Tudat C++ library.

## Prerequisites
- Strong understanding of astrodynamics concepts.

## Scope
Covers propagation architecture, settings framework, and simulation workflow.

---

Welcome to the Tudat software architecture guide. This wiki is intended for developers who wish to understand the core design principles and patterns that govern the entire library.

At its heart, Tudat is built on a foundational philosophy: a clear separation between configuration (the "preparers") and execution (the "doers"). This architectural pattern is a cornerstone of Tudat's flexibility. It allows you to define complex models and processes with clarity using a comprehensive suite of settings objects, without needing to modify the underlying computational engines that perform the work.

This documentation will progressively cover all major frameworks within Tudat.

# Propagation Architecture
This overview aims at giving a better understanding of **Tudat's propagation architecture**.
Tudat's propagation framework is founded on a **modular and hierarchical philosophy**: the user defines the entire simulation by creating and linking various **settings objects**, which are then used by factory functions to construct the actual propagation machinery. This approach effectively separates the simulation's **configuration** (the "*preparers*") from its **execution** (the "*doers*"), allowing users to specify complex physical models and propagation strategies with clarity and precision. 

The overview is structured as follows: in section 1, we cover the fundamental concepts of state and frame management. The configuration process ("*preparers*") is outlined in section 2. In section 3, we cover the execution workflow ("*doers*").

## 1. Core Concepts: Frames, States, and Time
Understanding how Tudat manages reference frames, state representations, and time is crucial for correctly setting up and interpreting a simulation.

### 1.1. Managing Frames of Reference
A Tudat simulation can involve three distinct reference frame origins simultaneously:

- **Global Frame Origin:** This is the **origin used for all internal calculations** to ensure consistency. Typically, it is set as the Solar System Barycenter (SSB). Although the propagation results might be given with respect to some other Frame Origin, **the internal propagation of Tudat is always performed with respect to the global frame's origin and orientation.**
- **Ephemeris Origin:** This is the **origin against which an external ephemeris model, such as a SPICE kernel, is defined**. For example, the ephemeris for the JUICE spacecraft might be provided with respect to Jupiter.
- **Propagation Origin:** This is the **central body with respect to which the state is propagated and returned**. Although the internal propagation of Tudat is always performed with respect to the global frame origin, the **results of the propagation (such as the state history) are returned relative to this origin**. For instance, one might propagate JUICE with respect to Ganymede. 

Tudat automatically manages the necessary conversions between these frames using a dedicated `ReferenceFrameManager` object, which is created during the setup phase.

<img width="1024" height="1024" alt="frame_origin" src="https://github.com/user-attachments/assets/884dbed7-afea-472c-b36a-0fa317016e59" />

### 1.2. Processed vs. Unprocessed Elements

Tudat distinguishes between the state representation that the user interacts with, and the one used internally for integration.

- **Processed Elements:** These are elements (states, accelerations, torques, environment models) users interact with, used for user inputs (e.g., initial state) and outputs (e.g., final state history). **Processed elements are usually given in Cartesian representation** (e.g., Cartesian states).
    
- **Unprocessed (or Propagated) Elements:** These are the elements (states, accelerations, torques, environment models) users **do not necessarily interact with**, as they are used internally within the differential equations during the integration. **Their representation is not necessarily a Cartesian one. For example, a propagation might be configured to use Equinoctial or Keplerian elements** for better numerical stability. While the final output is converted back to the processed form (e.g. Cartesian), users can access the history of the unprocessed elements directly from the [`unprocessed_state_history`](https://py.api.tudat.space/en/latest/propagation.html#tudatpy.numerical_simulation.propagation.SingleArcSimulationResults.unprocessed_state_history) in the simulation results if needed.

<img width="800" height="500" alt="processed_unprocessed" src="https://github.com/user-attachments/assets/592cd412-8704-435a-bffa-533d8ea251f6" />

### 1.3. Time Scale

All time-related calculations during the propagation are handled in the [Barycentric Dynamical Time (TDB)](https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/FORTRAN/req/time.html#Barycentric%20Dynamic%20Time%20TDB) scale, with time being represented internally as [seconds since the J2000 epoch](https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/FORTRAN/req/time.html#Barycentric%20Dynamic%20Time%20TDB:~:text=Top-,The%20J2000%20Epoch,-The%20basic%20spatial).

## 2. Configuring a Propagation: The Settings Framework

Every aspect of a Tudat propagation is defined through a nested structure of **settings** objects to be **configured by the user**. You begin with a top-level settings object and progressively add component-level settings to define the dynamics, integrator, termination conditions, and output. **Once the environment and propagators are constructed from these settings, the settings objects themselves are no longer used in the computation**.

### 2.1. Top-Level Propagator Settings

The foundation of any simulation configuration is the [tudat::propagators::PropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h) base class. For most applications, you will use its primary derived class, [SingleArcPropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h), which allows to set the core settings for any propagation over a single, continuous time arc:

- **Termination Settings:** A `std::shared_ptr<PropagationTerminationSettings>` that defines when the propagation should stop.
- **Integrator Settings:** A `std::shared_ptr<IntegratorSettings>` specifying the numerical integrator (e.g., Runge-Kutta 4) and its parameters (e.g., step size).
- **Dependent Variable Settings:** A list of `SingleDependentVariableSaveSettings` that tells the propagator which additional quantities to calculate and save at each step.
- **Output Settings:** A [SingleArcPropagatorProcessingSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagationOutputSettings.h) object to control post-processing, data saving, and console printing behavior.
    
### 2.2. Available Propagation Models

Tudat provides a comprehensive suite of state derivative models, allowing users to choose the formulation that best suits their problem. These models are constructed by dedicated factory functions (e.g., in [createStateDerivativeModel.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/createStateDerivativeModel.h)) based on the user-defined settings.

#### 2.2.1. Translational State Propagators

These models compute the acceleration ($\frac{d^2 \vec{r}}{dt^2}$) for bodies.

- **Cowell Propagator** ([nBodyCowellStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyCowellStateDerivative.h)): The most common method, integrating equations of motion in Cartesian coordinates. In this case, **processed and unprocessed elements coincide**. 
- **Encke's Method** ([nBodyEnckeStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyEnckeStateDerivative.h)): A high-precision method that propagates only the deviation from a reference orbit.
- **Gauss' Method (Variational Equations):** Propagates orbital elements instead of Cartesian states. In this case, **processed elements will be given in Cartesian** representation, while the **unprocessed** ones will be **Keplerian or Equinoctial** elements.
    - Keplerian Elements ([nBodyGaussKeplerStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyGaussKeplerStateDerivative.h))
    - Modified Equinoctial Elements ([nBodyGaussModifiedEquinoctialStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyGaussModifiedEquinoctialStateDerivative.h))
- **Unified State Model (USM):** Simultaneously propagates translational and rotational motion.
    - USM with Quaternions ([nBodyUnifiedStateModelQuaternionsStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyUnifiedStateModelQuaternionsStateDerivative.h))
    - USM with Modified Rodrigues Parameters (MRPs) ([nBodyUnifiedStateModelModifiedRodriguesParametersStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyUnifiedStateModelModifiedRodriguesParametersStateDerivative.h))
    - USM with Exponential Maps ([nBodyUnifiedStateModelExponentialMapStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/nBodyUnifiedStateModelExponentialMapStateDerivative.h))

#### 2.2.2. Rotational State Propagators

These models compute the angular acceleration using different attitude representations ([rotationalMotionStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/rotationalMotionStateDerivative.h)).

- Quaternions ([rotationalMotionQuaternionsStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/rotationalMotionQuaternionsStateDerivative.h))
- Modified Rodrigues Parameters (MRPs) ([rotationalMotionModifiedRodriguesParametersStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/rotationalMotionModifiedRodriguesParametersStateDerivative.h))
- Exponential Maps ([rotationalMotionExponentialMapStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/rotationalMotionExponentialMapStateDerivative.h))

##### 2.2.3. Other Propagators

- **Mass Propagator** ([bodyMassStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/bodyMassStateDerivative.h)): Propagates the change in mass ($\frac{dm}{dt}$).
- **Custom State Propagator** ([customStateDerivative.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/customStateDerivative.h)): Propagates any user-defined state vector.

### 2.3. Specialized Propagator Settings

To be functional, a `SingleArcPropagatorSettings` object must be instantiated as one of its specialized derived classes, which define the _type_ of state being propagated.

- **[TranslationalStatePropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h):** Propagates the translational state (position and velocity). Its key configuration is the `accelerationsMap`, which maps bodies to a list of the acceleration models that act on them.
    
- **[RotationalStatePropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h):** Propagates the rotational state (attitude and angular velocity). It is configured via the `torqueModelMap`, which maps bodies to the torque models acting on them.
    
- **[MassPropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h):** Propagates the mass of a body, configured with a map of mass rate models (e.g., for fuel consumption).
    
- **[CustomStatePropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h):** Allows for the propagation of a user-defined state by providing a `std::function` to compute the state derivative.
- **[MultiTypePropagatorSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagatorSettings.h):** A powerful class that combines multiple propagation types into a single simulation. For example, it can simultaneously propagate a spacecraft's translational state, its mass, and the rotational state of its central body. It is configured by providing a list of other `SingleArcPropagatorSettings` objects.  

### 2.3. Component-Level Settings

The top-level settings classes are built upon more specific settings objects that configure individual physical models and numerical components.

- **Acceleration and Torque Settings:** Allow to create settings objects for a given acceleration/torque model (see [accelerationSettings.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/accelerationSettings.h) and [createTorqueModel.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/createTorqueModel.h) to check the different available types). For example, `pointMassGravityAccelerationSettings` defines a point-mass gravity model. These objects are then passed to factory functions like [createAccelerationModels](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/createAccelerationModels.h) to construct the actual `AccelerationModel`objects.
- **Termination Settings:** Defined in [propagationTerminationSettings.h](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagationTerminationSettings.h), these classes define the stopping conditions. Available types include Time, CPU Time, Dependent Variable, Hybrid, and Custom termination.

### 2.4. Configuring Output and Processing

The management of results and console output is designed to be both flexible and efficient, separating data storage from presentation and post-processing. This is handled by three main components:

- **1. `SimulationResults` - The Data Container**

The core of results management is the [tudat::propagators::SimulationResults](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_results/simulationResults.h) class (primarily `SingleArcSimulationResults`). This object is a comprehensive container for all data generated during a propagation arc, including:  
    - **State History**: A map of time to the propagated state vector.  
    - **Dependent Variable History**: A map of time to all requested dependent variables (e.g., altitude, relative velocity).  
    - **Termination Details**: The exact reason why the propagation ended.   
    - **Performance Data**: Computation time and the number of function evaluations. This `SimulationResults`object is returned to the user once the propagation is complete.  
- **2. `PropagatorProcessingSettings` - Controlling Data Storage**  

The [tudat::propagators::PropagatorProcessingSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagationOutputSettings.h) class dictates how data is handled. Key settings include:  
    - **Save Frequency:** Controls how often results are saved to the `SimulationResults` object (e.g., every N steps or T seconds) to manage memory.  
    - **Clear Numerical Solutions:** An option to delete the raw integrated state data after processing to reduce memory footprint.  
    - **Update Environment:** An option to use the propagated trajectory to create a new, high-fidelity ephemeris for a body in the simulation environment. This is particularly useful for estimation or for generating observations when external ephemeris data is unavailable, but it is not the default behavior, as a common use case is to compare a propagated trajectory against an existing ephemeris.
- **3. `PropagationPrintSettings` - Managing Console Output**  

To avoid cluttering the console, the [tudat::propagators::PropagationPrintSettings](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/propagationPrintSettings.h) class provides fine-grained control over terminal output. You can specify what to print before, during, and after the propagation, including the properties of the propagated state, dependent variables, simulation progress, termination reason, and performance summaries.

**In summary**, you define your desired output by configuring `SingleArcPropagatorProcessingSettings` and `PropagationPrintSettings`, which are attached to your main `PropagatorSettings`. The `DynamicsSimulator` reads these settings, prints messages accordingly, saves data periodically, and returns the final populated `SimulationResults`object for your analysis.

### 2.5. The Dependent Variable System

The dependent variable system is a powerful feature that allows you to save, analyze, and use for termination conditions any quantity that can be derived from the propagated state, **without having to include it in the state vector itself** (`PropagationDependentVariables` in `propagationOutputSettings.h` lists all available dependent variables). This keeps the integration process lean while providing rich output. The system has three main parts:

- 1. **Configuration**: `SingleDependentVariableSaveSettings`
    
    **You tell the propagator which dependent variables to save** by providing a list of `std::shared_ptr<SingleDependentVariableSaveSettings>` to your main PropagatorSettings. The header `propagationOutputSettings.h` provides convenient factory functions to create these settings objects. Each function corresponds to a specific dependent variable and takes the names of the relevant bodies as arguments (e.g., altitudeDependentVariable( "Spacecraft", "Earth" )). These settings objects are essentially instructions that the propagator uses to set up the necessary calculations.
    
- 2. **Calculation**: The `get...DependentVariableFunction` Factory
    
    During the propagation, at each time step where data is saved, the system computes the value of each requested variable. This logic resides in propagationOutput.h. A factory function (like `getVectorDependentVariableFunction`) takes a SingleDependentVariableSaveSettings object and returns a std::function that can compute the requested value. Internally, this factory uses a switch statement that contains the specific logic to retrieve the necessary information from the `SystemOfBodies` and state derivative models to perform the calculation. This requires the environment to be correctly updated to the current time and state by the `EnvironmentUpdater` (configured via `createEnvironmentUpdater.h`).
    
- 3. **Storage and Retrieval**: `DependentVariablesInterface`
    
    The computed values are stored in the `SingleArcSimulationResults` object. After the propagation is complete, the system creates an interpolator over this time history and wraps it in a `DependentVariablesInterface` object, which is accessible from the final `SimulationResults`. This interface is the primary way to retrieve your results, providing methods like `getDependentVariables` and `getSingleDependentVariable` that allow interpolated access to any saved variable at any time within the propagation interval.

## 3. Executing a Propagation: The Simulation Workflow

Once the settings objects are fully configured, they are passed to a `DynamicsSimulator` object, which orchestrates the entire runtime process in two distinct phases: **setup and integration**. The following flowchart provide a visualization of the workflow detailed in the next sections.

<img width="1024" height="768" alt="Dynamics_Simulator_Flowchart" src="https://github.com/user-attachments/assets/7cafae1c-a133-41a4-8fcf-9b6096b9e885" />

### 3.1. The `DynamicsSimulator` - The Conductor

The propagation is managed by the [DynamicsSimulator](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/dynamicsSimulator.h) classes, which are the main entry points for running a simulation. `DynamicsSimulator` is a base class, evident from its use of `virtual` functions that are intended to be overridden by derived classes. The main types are:

- **[tudat::propagators::SingleArcDynamicsSimulator](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/singleArcDynamicsSimulator.h):** The fundamental propagator for a single, continuous time interval.
- **[tudat::propagators::MultiArcDynamicsSimulator](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/multiArcDynamicsSimulator.h):** Manages a sequence of `SingleArcDynamicsSimulator` objects, essential for multi-arc problems common in orbit determination. It is essentially a collection of multiple `SingleArc` propagations.
- **[tudat::propagators::HybridArcDynamicsSimulator](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/propagation_setup/hybridArcDynamicsSimulator.h):** Combines single-arc and multi-arc propagation for complex, multi-phase trajectories.

The core of the process resides within the `SingleArcDynamicsSimulator`.

### 3.2. Phase 1: Simulator Initialization and Setup

When a `SingleArcDynamicsSimulator` object is created, its constructor immediately triggers a comprehensive setup and validation phase **_before_** any integration occurs (performPropagationPreProcessingSteps). This ensures the simulation is correctly configured from the start. 

- **Input Validation:** The constructor first performs a consistency check on all provided settings using the `checkPropagatedStatesFeasibility` function. This validates that the environment and propagation settings are logically coherent and will throw an error if inconsistencies are found.
- **Creation of Core Propagation Objects:** The constructor then methodically creates and configures all necessary objects for the simulation. These objects are stored as `protected` internal attributes of the simulator object for the duration of its life. The key steps include creating:
    1. A `ReferenceFrameManager` to handle all conversions between the global, ephemeris, and propagation frame origins.
    2. `IntegratedStateProcessor` objects, which handle conversions between propagated and processed state elements.
    3. An `EnvironmentUpdater` to link the propagation to the environment and manage all model updates.
    4. The `DynamicsStateDerivativeModel`.
    5. The `PropagationTerminationCondition` objects.
    6. A `SimulationResults` object to store all outputs.

### 3.3. Phase 2: The Integration Loop

After setup, calling the main public method, `integrateEquationsOfMotion`, initiates the simulation. This function handles the initial state conversion, the core integration loop, and the final conversion of the results.

#### 3.3.1. Initial State Conversion

The system ensures consistency by actively **converting** the user-provided initial state into the specific format required by the chosen integrator. This happens at the very beginning of the `integrateEquationsOfMotion` call.

1. The user provides an initial state, which is assumed to be in the "processed" format (typically Cartesian coordinates).
2. The `integrateEquationsOfMotion` method immediately calls `convertFromOutputSolution` on the `DynamicsStateDerivativeModel`.
3. This function delegates the task to the specialized `SingleStateTypeDerivative` model (e.g., for translational or rotational dynamics) corresponding to the chosen propagator.
4. The actual conversion logic is executed:
    - **Cowell Propagator**: The internal state is also Cartesian, so the conversion in 2. is an identity operation.
    - **Gauss Propagators**: The input Cartesian state is mathematically converted (as per 2.) to the chosen set of orbital elements (e.g., Keplerian or Modified Equinoctial).
    - **Encke's Method**: As per 2., the function subtracts the reference orbit's state from the user-provided state, and the resulting deviation becomes the initial state for the integrator.

This automatic transformation allows you to provide a standard initial state, and the system ensures it is correctly formatted for the selected physical model.

#### 3.3.2. The Integration Cycle

Once the initial state is converted, the numerical integrator begins the core integration loop. At each time step, the integrator needs the time derivative of the state vector ($\frac{d \vec{y}}{dt}$) to advance the solution. The process is as follows:

1. The **Numerical Integrator** (e.g., RK4) calls the `computeStateDerivative` method of the [DynamicsStateDerivativeModel](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/dynamicsStateDerivativeModel.h) object.
2. The `DynamicsStateDerivativeModel` first executes its `environmentUpdateFunction`. This crucial step updates all celestial bodies and physical models in the environment ([SystemOfBodies](https://github.com/tudat-team/tudat/blob/develop/include/tudat/simulation/environment_setup/systemOfBodies.h)) to the current time and state.
3. It then iterates through its list of specialized [tudat::propagators::SingleStateTypeDerivative](https://github.com/tudat-team/tudat/blob/develop/include/tudat/astro/propagators/singleStateTypeDerivative.h) models (e.g., `TranslationalStateDerivative`, `RotationalStateDerivative`).
4. Each `SingleStateTypeDerivative` model calculates its portion of the derivative by querying all of its active physics models (e.g., gravity, drag, torques), which recompute their values based on the updated environment.
5. The `DynamicsStateDerivativeModel` collects these individual derivatives, assembles them into a single state derivative vector $\frac{d\vec{y}}{dt}$, and returns it.
6. The **Numerical Integrator** uses this vector to calculate the state $\vec{y}$ at the next time step, $t+\Delta t$.

This cycle repeats until the specified termination condition is met.

#### 3.3.3. Final State Conversion

After the integration is complete, the raw numerical solution (the "unprocessed" history) is converted to the "processed" output format before the final results are returned.

This conversion is orchestrated by the `DynamicsStateDerivativeModel::convertNumericalSolutionToOutput`method. It iterates through the time history of the unprocessed states and, for each time step, delegates the conversion to the relevant `SingleStateTypeDerivative` model.

- **Cowell Propagator**: The unprocessed state is already Cartesian, so the data is simply copied.
- **Gauss Propagators**: The method contains the mathematical formulas to convert the orbital elements back into Cartesian position and velocity.
- **Rotational/USM Propagators**: The unprocessed states are converted into standard output formats (e.g., quaternion and angular velocity).
    
The `DynamicsStateDerivativeModel` assembles these processed state blocks into the final state vector for that time step, which is then stored in the `processedStateHistory_` map of the `SingleArcSimulationResults` object, ready for the user to analyze.
