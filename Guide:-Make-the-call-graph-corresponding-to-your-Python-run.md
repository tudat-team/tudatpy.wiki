# Guide: Make the call graph corresponding to your Python run

To create a call graph, corresponding to your Python script, that deploys TudatPy, you can use any tudatpy branch, but building TudatPy has to be done slightly differently.

First, one needs to [add tudatpy as a dependency the environment.yaml](https://github.com/tudat-team/tudatpy/blob/5d8267db50f2314f72bb40b79d2cb98ec25f22f5/environment.yaml#L7). This setting is required in order to run the Python script underlying the call graph, see below.

Secondly, one needs to build the TudatPy kernel, after one has created and activated the Conda environment.
The simplest way is by issuing this command:
```
python build.py --build-type Debug
```

Alternatively, a slightly more involved approach is to add `-g` at [the right place in CMakeLists.txt](https://github.com/tudat-team/tudatpy/blob/909de22702cecd6261238b5fc266097a3175fadd/CMakeLists.txt#L325), i.e.
```
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -I\"${Boost_INCLUDE_DIRS}\"")
```
will become
```
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -g -I\"${Boost_INCLUDE_DIRS}\"")
```
`-g`produces debugging information in the operating system's native format, which the perf sampling profiler uses. 
Apparently, `-pg`, which [generates extra code for profiling](https://www.thegeekstuff.com/2012/08/gprof-tutorial/) works equally well to produce a call graph using perf.

The final steps are relatively straightforward but require, besides the presence of the `perf`, `dot` and `gprof2dot` executables in your PATH:
* `perf` is best installed through the package manager of your operating system.
* `dot` can be installed though conda or pip as part of the `graphviz` package, e.g. `pip install graphviz`.
* `gprof2dot` can also be installed through conda or pip, e.g. `conda install gprof2dot`.

```
conda env create -f environment.yaml
conda activate tudatpy-with-debug-symbols-or-whatever-name-you-have-chosen-for-this-conda-env
perf record -F 1000 -g --call-graph dwarf,16384 python Python-script-that-deploys-tudatpy-libraries.py
perf script > out.perf
gprof2dot -f perf out.perf > graph.dot
dot -Tsvg graph.dot > callgraph.svg
firefox callgraph.svg
```

You should now see the call graph in a browser tab. 
Note that this call graph may be quite wide, which requires extensive scrolling.
[Here](https://github.com/user-attachments/assets/2db3a2df-0d06-49a4-8888-9c86672d1e47) is an example of a call graph from running
[this script](https://github.com/user-attachments/files/25934425/Covariance_Propagation.py).
