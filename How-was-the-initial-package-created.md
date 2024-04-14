Create git repository
---------------------
```
mkdir mce
cd mce
git init
```

or create a git repository on GitHub and clone it locally.

Create folder structure
-----------------------
[Max 8 Documentation - About Packages](https://docs.cycling74.com/max8/vignettes/packages)

```
mkdir help
mkdir patchers
mkdir source
```

Add Min-API as submodule
------------------------
[GitHub - Cycling 74/Min-API](https://github.com/Cycling74/min-api)

```
pushd source
git submodule add https://github.com/Cycling74/min-api.git
git submodule update --init --recursive
popd
```

Add Max CMake modules
---------------------
```
pushd source
mkdir cmake
pushd cmake
git submodule add https://github.com/ascii255/max-cmake-modules.git Max
popd
popd
```

Create package-info.json
------------------------
[Max 8 Documentation - The package-info.json file](https://docs.cycling74.com/max8/vignettes/package_info_json)

```json
{
    "name": "MCE",
    "displayname": "Music Creativity and the Environment",
    "version": "0.1.0",
    "author": "Thomas Lieb",
    "description": "This is a Max package example containing a onepole filter implementation.",
    "tags": [
        "audio",
        "DSP",
        "filter"
    ],
    "website": "https://github.com/ascii255/mce",
    "extensible": 1,
    "extends": "",
    "max_version_min": "8.0",
    "max_version_max": "none",
    "os": {
        "macintosh": {
            "min_version": "12.0",
            "platform": [
                "x64",
                "aarch64"
            ]
        },
        "windows": {
            "min_version": "10",
            "platform": [
                "x64"
            ]
        }
    },
    "homepatcher": "mce.maxpat",
    "package_extra": {
        "reverse_domain": "com.github.ascii255",
        "copyright": "Copyright (c) 2024 Department of Music Creativity and the Environment, Tokyo University of Arts"
    },
    "forcerestart": 0
}
```

Create onepole filter dsp source file
-------------------------------------
```
pushd source
mkdir dsp
touch dsp/onepole.dsp.hpp
popd
```

```cpp
namespace dsp {

struct onepole {
    double operator()(double sample) {
        // put implementation here
        return sample;
    }
};

} // namespace dsp
```

Create onepole external header file
-----------------------------------
```
pushd source
touch mce.onepole_tilde.hpp
popd
```

```cpp
#include <c74_min.h>

#include "dsp/onepole.dsp.hpp"

namespace mce {

using namespace c74::min;

struct onepole_tilde : object<onepole_tilde>, sample_operator<1, 1>
{
    MIN_DESCRIPTION       { "Onepole filter. "
                            "Implementation of a simple onepole lowpass filter." };
    MIN_AUTHOR            { "Thomas Lieb" };
    MIN_TAGS              { "filter" };
    MIN_RELATED           { "onepole~" };

    inlet<>  m_inlet_0    { this, "(signal) input", "signal" };
    outlet<> m_outlet_0   { this, "(signal) output", "signal" };

    message<> dspsetup { this, "dspsetup", MIN_FUNCTION { setup(); return {}; } };

    sample operator()(sample);

private:
    void setup();

    dsp::onepole onepole{};
};

} // namespace mce
```

Create onepole external source file
-----------------------------------
```
pushd source
touch mce.onepole_tilde.cpp
popd
```

```cpp
#include "mce.onepole_tilde.hpp"

namespace mce {

void onepole_tilde::setup() {
    // put implementation here
}

sample onepole_tilde::operator()(sample input) {
    return onepole(input);
}
    
} // namespace mce

MIN_EXTERNAL(mce::onepole_tilde);
```

Create mce.onepole~ help file
-----------------------------
```
mkdir help
touch help/mce.onepole~.maxhelp
```

```json
{
    "patcher": {
        "fileversion": 1,
        "appversion": {
            "major": 8,
            "minor": 6,
            "revision": 2,
            "architecture": "x64",
            "modernui": 1
        },
        "classnamespace": "box",
        "rect": [
            100.0,
            100.0,
            772.0,
            528.0
        ],
        "bglocked": 0,
        "openinpresentation": 0,
        "default_fontsize": 12.0,
        "default_fontface": 0,
        "default_fontname": "Arial",
        "gridonopen": 1,
        "gridsize": [
            15.0,
            15.0
        ],
        "gridsnaponopen": 1,
        "objectsnaponopen": 1,
        "statusbarvisible": 2,
        "toolbarvisible": 1,
        "lefttoolbarpinned": 0,
        "toptoolbarpinned": 0,
        "righttoolbarpinned": 0,
        "bottomtoolbarpinned": 0,
        "toolbars_unpinned_last_save": 0,
        "tallnewobj": 0,
        "boxanimatetime": 200,
        "enablehscroll": 1,
        "enablevscroll": 1,
        "devicewidth": 0.0,
        "description": "",
        "digest": "",
        "tags": "",
        "style": "",
        "subpatcher_template": "",
        "assistshowspatchername": 0,
        "boxes": [],
        "lines": [],
        "dependency_cache": [],
        "autosave": 0
    }
}
```

Create CMakeLists.txt
---------------------
```cmake
cmake_minimum_required(VERSION 3.28 FATAL_ERROR)

list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/source/cmake ${CMAKE_SOURCE_DIR}/source/cmake/Max/FindModules)

include(Max/ParsePackageInfo)
parse_package_info(${CMAKE_SOURCE_DIR}/package-info.json)

project(${PACKAGE_NAME}
    VERSION ${PACKAGE_VERSION}
    DESCRIPTION ${PACKAGE_DESCRIPTION}
    HOMEPAGE_URL ${PACKAGE_WEBSITE}
    LANGUAGES CXX
)

find_package(MinAPI REQUIRED)

include(Max/AddExternal)
add_external(onepole mce.onepole~)
target_compile_features(onepole PRIVATE cxx_std_20)
target_sources(onepole PRIVATE 
    ${CMAKE_SOURCE_DIR}/source/dsp/onepole.dsp.hpp
    ${CMAKE_SOURCE_DIR}/source/mce.onepole_tilde.hpp
    ${CMAKE_SOURCE_DIR}/source/mce.onepole_tilde.cpp
)
target_link_libraries(onepole PRIVATE MinAPI::MinAPI)
```

Tag the initial state
---------------------
```
git tag initial
git push origin initial
```
