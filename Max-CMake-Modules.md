The Max CMake Modules provide a simplified and robust alternative to the
[Min-DevKit](https://github.com/Cycling74/min-devkit). The instruction how to use the modules can be found in the 
[Max CMake Modules](https://github.com/ascii255/max-cmake-modules) repository.

In this example only the Min-API is used. The `FindMinAPI` module will add the Max-API automatically and link the 
required libraries. The Min-API is added as a Git submodule in the folder `source/cmake/Max`. The submodule has to be 
initialized recursively. If you did not clone the repository recursively, update with
```
git submodule update --init --recursive
```
