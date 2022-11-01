Here you can find some information about contributing to the Tapir Additional JSON Commands Archicad Add-On.

# How to contribute?

- It's recommended to validate your idea with the community. You can also check the [list of command requests](https://github.com/orgs/ENZYME-APD/projects/4/views/12).
- Create your own fork of the [tapir-archicad-automation](https://github.com/ENZYME-APD/tapir-archicad-automation) repository.
- Create a branch on your fork for the contribution. Ideally every feature or bug fix should have a separate branch..
- When you are ready with the implementation, open a Pull Request targeting the main branch of the repository.

# How to build the Add-On?

## Install prerequisites

You should install some prerequisites to build the Add-On:
- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads).
- [Archicad API Development Kit](https://archicadapi.graphisoft.com) for the target Archicad version.
- [CMake](https://cmake.org) for generating the project file (3.16+).
- [Python](https://www.python.org) for resource compilation (2.7+ or 3.8+).

## Build the Add-On

- Generate the project with cmake.
  - During configuration you only have to set the path of the Archicad API Development Kit.
  - On Windows you can use the latest Visual Studio, but make sure that you set the platform toolset to v142.
- Open the generated project, and build the Add-On.

# How to add a new command?

Every command should have a separate class inherited from `CommandBase`. Command classes are organized by categories (like Project Commands, Element Commands, etc.) in files. If you don't find a matching category for your new command, feel free to create a new file.

## Create a command class

A typical command looks like this:
```cpp
class MyBrandNewCommand : public CommandBase
{
public:
    virtual GS::String GetName () const override;

    virtual GS::Optional<GS::UniString> GetSchemaDefinitions () const override;

    virtual GS::Optional<GS::UniString> GetInputParametersSchema () const override;
    virtual GS::Optional<GS::UniString> GetResponseSchema () const override;

    virtual GS::ObjectState Execute (const GS::ObjectState&, GS::ProcessControl&) const override;
};
```

## Implement the functions of the class

Functions to implement:
- **GetName** (mandatory): Returns the name of the command.
- **GetSchemaDefinitions** (optional): Returns the schema definitions if needed.
- **GetInputParametersSchema** (optional): Returns the schema for the input parameters if there are any.
- **GetResponseSchema** (optional): Returns the schema for the result parameters if there are any.
- **Execute** (mandatory): This is the function that does the actual job.

### How schema definitions work?

The input and the response schema is a [standard JSON schema](http://json-schema.org/). Sometimes it's effective to break the schema down to smaller logical units that can be reused later, these are the schema definitions.

TODO: example. 

## Register the new command

Open the `Sources/AddOn/AddOnMain.cpp` file, and add the new command in the `Initialize` function.

## Update the documentation

TODO: Add documentation instructions.
