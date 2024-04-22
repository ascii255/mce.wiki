Mac
---
### Xcode
[Mac App Store](https://apps.apple.com/us/app/xcode/id497799835?mt=12)

### Xcode Command Line Tools
```
xcode-select --install
```

### CMake
Install CMake via the [homebrew](https://brew.sh) package manager
```
brew install --cask cmake
```
or download directly from [CMake Download](https://cmake.org/download)

If you downloaded CMake directly and want to link the binaries, use
```
sudo /Applications/CMake.app/Contents/bin/cmake-gui --install
```

Windows
-------
### Git
Install Git via the [Chocolatey](https://chocolatey.org) package manager
```
choco install git.install
```
or download directly from [Git Downloads](https://git-scm.com/downloads)

### CMake
Install CMake via the [Chocolatey](https://chocolatey.org) package manager
```
choco install cmake.install --installargs '"ADD_CMAKE_TO_PATH=User"'
```
or download directly from [CMake download](https://cmake.org/download/)

### Visual Studio
Install Visual Studio with mandatory features via the [Chocolatey](https://chocolatey.org) package manager
```
choco install visualstudio2022buildtools --package-parameters "--add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.22621 --locale en-US"
```
or download directly from [Visual Studio Downloads](https://visualstudio.microsoft.com/downloads).

Important! Select the mandatory features `VC.Tools.x86.x64` and `Windows11SDK` when installing manually.

### Visual Studio Code
Install Visual Studio Code with mandatory features via the [Chocolatey](https://chocolatey.org) package manager
```
choco install vscode.install
```
or download directly from [Visual Studio Downloads](https://visualstudio.microsoft.com/downloads).

### Visual Studio Code C/C++ Extension Pack
```
code --install-extension ms-vscode.cpptools-extension-pack
```
or install via the `Extensions` tab in Visual Studio Code.
