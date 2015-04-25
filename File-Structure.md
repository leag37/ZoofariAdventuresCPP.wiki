# Root
Root directory of repo. This contains the make file that invokes CMake, Doxygen, etc.
## 3rd
Contains 3rd party executables for tools to make sure things can be properly set up on dev machine. 3rd party currently includes the following:
* Dia: http://dia-installer.de/
* Graphviz: http://www.graphviz.org/
* Doxygen: http://www.stack.nl/~dimitri/doxygen/index.html
* MinGW: http://www.mingw.org/

## Build
Directory where all build files are placed, including Visual Studio solution, etc.
## Code
All source code is in this directory. The CMakeLists file is found at the root of this directory.
* Common
* Platform
* System
* Game
* Editor
* Render
* Physics

## Docs
All documentation generated from Doxygen is put into this directory.
## Game
Game binaries and libraries are placed here.
## Resources
3D assets, 2D assets, sound, shaders, etc.
## Toolchain
Toolchain files that help configure IDE projects.
