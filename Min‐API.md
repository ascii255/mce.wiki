The [Min-API](https://github.com/Cycling74/min-api) is an interface provided by *Cycling '74* containing all of the 
support files you will need to compile an external object written in modern C++.

To use the Min-API you will have to include the folder via CMake. You can either use the 
[Min-DevKit](https://github.com/Cycling74/min-devkit) or the 
[Max CMake Modules](https://github.com/ascii255/mce/wiki/Max-CMake-Modules).

The Min-API has to be added as a submodule and the `CMakeLists.txt` has to be created accordingly (see 
[How was the initial package created](https://github.com/ascii255/mce/wiki/How-was-the-initial-package-created)).

There are several relevant guides provided via the Min-DevKit that show how to write objects with the Min-API:
* [Writing Min Objects](http://cycling74.github.io/min-devkit/guide/writingobjects)
* [Writing Audio Objects with Min](http://cycling74.github.io/min-devkit/guide/audio)
* [Initialization](http://cycling74.github.io/min-devkit/guide/initialization)

A Max external should always be bundled with a helpfile and a reference page. The helpfile is simply a Maxpatch that 
demonstrates how to use the external. The reference page can be created automatically via the Min-API or it can be 
written manually.
* [Writing Reference Pages](https://cycling74.com/tutorials/writing-reference-pages)
* [About Object Reference Pages](https://docs.cycling74.com/max8/vignettes/docrefpages_about)
