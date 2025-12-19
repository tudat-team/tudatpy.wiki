# Guide: Alternative Build Procedures (CLion and VScode)

## Purpose
To provide setup instructions for popular IDEs.

## Prerequisites
- CMake installed.
- Conda environment configured.

## Scope
Covers CLion and VSCode configuration. For standard command-line builds, see the repository README.

---

## Objective
While instructions to build Tudatpy in a standard way (**recommended**) are found in the README file of the Tudatpy repository, some users might need (or prefer to have) alternative ways to build it. Within this wiki, we show how to do that with two IDEs: CLion and VScode.

### Alternative Build Procedure: CLion

> [!NOTE]
> - [**Windows Users ∩ CLion Users**] In CLion, be sure to set WSL as your Toolchain
> in `File>Settings>Build, Execution, Deployment>Toolchains`.
> - [**CLion Users**] In CLion, the convention to set CMake arguments
> is to add them to `File>Settings>Build, Execution, Deployment>CMake Options`.

5. Open CLion, create a new project from `File > New Project` and select the directory where your project is located (e.g. `/Users/<your_username>/CLionProjects/tudatpy`).

> [!NOTE]
> To avoid issues with CLion, the directory of the project should correspond exactly to the cloned directory named  `tudatpy`!

6. Create a build profile in `File > Settings > Build, Execution, Deployment > CMake`. A build profile is a set of configuration settings you can use to build your application on a particular platform.

> [!NOTE]
> The CMake configuration option `CMAKE_BUILD_TYPE` will be determined by the the build profile's `Build type` entry.
> A `Release` configuration will suppress a significant amount of harmless warnings during compilation. Currently,
> with the move to a later version of boost, some warnings have cropped up that have either not been fixed in the
> source code, or have not been suppressed via **compiler.cmake**.

7. Add the CMake configuration to the `CLion > Settings > Build, Execution, Deployment > CMake > CMake options` text box:

```other
-DCMAKE_PREFIX_PATH=<CONDA_PREFIX>
-DCMAKE_CXX_STANDARD=14  
-DBoost_NO_BOOST_CMAKE=ON  
```

> [!NOTE]
>
> - The `CONDA_PREFIX` may be determined by activating the environment installed in step 4 and printing its value:
>```other
>conda activate tudat-bundle && echo $CONDA_PREFIX  
>```
> - The following line can also be edited if you wish to build tudatpy with its **debug** info (switching from `Release` to `RelWithDebInfo`; >note that `Debug` is also available):
>
>```other
>-DCMAKE_BUILD_TYPE=RelWithDebInfo  
>```
>[**Optional**] Add `-j<n>` to `File > Settings > Build, Execution, Deployment > CMake > Build options` to use multiple processors. It is >likely that if you use all of your processors, your build will freeze your PC indefinitely. It is recommended to start at `-j2` and work your >way up with further builds, ensuring **no unsaved work** in the background.

8. In the source tree on the left, right click the top level `CMakeLists.txt` then `Load/Reload CMake Project`.
9. `Build > Build Project`
----------------------------
### Alternative Build Procedure: VScode
#### Requirements
1. **VSCode** with the following extensions:
	- [[CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
	- [[C++ Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
2. **CMake** installed on your system (minimum version 3.19).
3. **Conda** environment for managing dependencies.
4. **Make/Ninja** installed based on your operating system for build generation.

#### Steps to Configure VSCode
1. **Use or modify the existing `CMakePresets.json` file** in the root directory of your project. The tudatpy repository already includes this file with pre-configured presets. You can customize it based on your needs. The key settings to adjust are (indicated by a "<---- CHANGE THIS" comment):

```other
{
    "version": 3,
    "cmakeMinimumRequired": {
        "major": 3,
        "minor": 19,
        "patch": 0
    },
    "configurePresets": [
        {
            "name": "default",
            "hidden": false,
            "generator": "Unix Makefiles", // Set this based on the OS: "Unix Makefiles" for Linux/macOS, "Ninja" or "Visual Studio" for Windows 
            "binaryDir": "${sourceDir}/build", // Build directory 
            "cacheVariables": {
                "CMAKE_PREFIX_PATH": "/path/to/your/conda/environment", // <--- CHANGE THIS: Set this to your conda environment or other toolchain path
                "CMAKE_INSTALL_PREFIX": "/path/to/your/conda/environment", // <--- CHANGE THIS 
                "CMAKE_CXX_STANDARD": "14", // The C++ standard to use 
                "Boost_NO_BOOST_CMAKE": "ON", // Ensures that the system-installed Boost CMake files are not used 
                "CMAKE_BUILD_TYPE": "Release", // Default to Release build 
                "TUDAT_BUILD_TESTS": "ON" // Set to ON to build tests by default 
            }
        },
        {
            "name": "debug",
            "inherits": "default",
            "description": "Debug build configuration",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug" // Use Debug mode for this preset 
            }
        },
        {
            "name": "no-tests",
            "inherits": "default",
            "description": "Build without tests",
            "cacheVariables": {
                "TUDAT_BUILD_TESTS": "OFF" // Disable test building in this preset 
            }
        }
    ],
    "buildPresets": [
        {
            "name": "default",
            "hidden": false,
            "configurePreset": "default", // Use the default configuration preset 
            "jobs": 8, //<--- CHANGE THIS: Parallel build with N cores 
            "targets": [
                "all" // Build the default target (usually all) 
            ]
        },
        {
            "name": "debug-build",
            "configurePreset": "debug", // Use the debug configuration preset 
            "jobs": 8, //<--- CHANGE THIS: Parallel build with N cores 
            "targets": [
                "all"
            ]
        },
        {
            "name": "build-no-tests",
            "configurePreset": "no-tests", // Use the no-tests configuration preset 
            "jobs": 8, //<--- CHANGE THIS: Parallel build with N cores 
            "targets": [
                "all"
            ]
        },
        {
            "name": "clean",
            "configurePreset": "default",
            "jobs": 8, //<--- CHANGE THIS: Parallel build with N cores 
            "targets": [
                "clean" // Run the clean target 
            ]
        }
    ]
}
```

> [!NOTE] 
> **CMAKE_PREFIX_PATH vs CMAKE_INSTALL_PREFIX**
>
> - **CMAKE_PREFIX_PATH**: a list of prefixes CMake searches to find packages (e.g., your conda env).  
> - **CMAKE_INSTALL_PREFIX**: where `cmake --install` will install artifacts (often the conda env for local dev, but not required to match).
>
> To get your conda prefix:
> ```bash
> conda activate tudat-bundle && echo $CONDA_PREFIX
> ```
> - **Generator**: Depending on your OS, the generator should be:
>	- `"Unix Makefiles"` for **macOS** and **Linux**.
>	- `"Ninja"` for **Windows** (if Ninja is installed).
>	- `"Visual Studio"` for **Windows** if using Visual Studio.
> - **Parallel Jobs**: The `jobs` key is used to specify the number of jobs for parallel builds. Set the number of cores to be used for the >build.
> - **Presets**:
>	- `default`: Builds the project in Release mode with tests.
>	- `debug`: Builds the project in Debug mode.
>	- `no-tests`: Builds the project without tests.
>	- `clean`: Cleans the build directory.

> [!WARNING]  
> Quitting and reopening VSCode is necessary if you create the `CMakePresets.json` file within VSCode. Otherwise, your presets won't load in the CMake extension.

2. **Open VSCode** in your project directory.
3. Open the Command Palette (`F1` or `Ctrl+Shift+P`) and run the command `CMake: Select Configure Preset`.
4. Choose one of the configure presets:
	- `default`: for Release builds.
	- `debug`: for Debug builds.
	- `no-tests`: to skip building tests.
5. Once configured, run the command `CMake: Select Build Preset` from the Command Palette, and choose one of the build presets:
	- `default`: to build the project.
	- `debug-build`: to build in Debug mode.
	- `build-no-tests`: to build without tests.
	- `clean`: to clean the build directory.
6. To start the build, run `CMake: Build` from the Command Palette or use the build button in the status bar.

#### Troubleshooting

- **CMake Errors**: If CMake cannot find dependencies, check that the `CMAKE_PREFIX_PATH` and `CMAKE_INSTALL_PREFIX` are set correctly in the `CMakePresets.json` file.
- **Wrong Generator**: If the build fails due to an unsupported generator, change the `"generator"` field in the preset to match your OS and toolchain.
