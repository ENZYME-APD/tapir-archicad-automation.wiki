Here you can find some information about contributing to the Tapir Additional JSON Commands Archicad Add-On.

## How to build the Add-On?

### Install prerequisites

You should install some prerequisites to build the Add-On:
- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads).
- [Archicad API Development Kit](https://archicadapi.graphisoft.com) for the target Archicad version.
- [CMake](https://cmake.org) for generating the project file (3.16+).
- [Python](https://www.python.org) for resource compilation (2.7+ or 3.8+).

### Build the Add-On

- Generate the project with cmake. During configuration you only have to set the path of the Archicad API Development Kit. On Windows you can use the latest Visual Studio, but make sure that you set the platform toolset to v142.
- Open the generated project, and build the Add-On.
