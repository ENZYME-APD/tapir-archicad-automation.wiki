Here you can find some information about contributing to the Tapir Additional JSON Commands Archicad Add-On.

## How to contribute?

- It's recommended to validate your idea with the community. You can also check the [list of command requests](https://github.com/orgs/ENZYME-APD/projects/4/views/12).
- Create your own fork of the [tapir-archicad-automation](https://github.com/ENZYME-APD/tapir-archicad-automation) repository.
- Create a branch on your fork for the contribution. Ideally every feature or bug fix should have a separate branch to make it easier to review.
- When you are ready with the implementation, open a Pull Request targeting the main branch of the repository.

## How to build the Add-On?

### Install prerequisites

You should install some prerequisites to build the Add-On:
- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads).
- [Archicad API Development Kit](https://archicadapi.graphisoft.com) for the target Archicad version.
- [CMake](https://cmake.org) for generating the project file (3.16+).
- [Python](https://www.python.org) for resource compilation (2.7+ or 3.8+).

### Build the Add-On

- Generate the project with cmake.
  - During configuration you only have to set the path of the Archicad API Development Kit.
  - On Windows you can use the latest Visual Studio, but make sure that you set the platform toolset to v142.
- Open the generated project, and build the Add-On.

## How to add a new command?

Every command should have a separate class inherited from `CommandBase`. Command classes are organized by categories (like Project Commands, Element Commands, etc.) in files. If you don't find a matching category for your new command, feel free to create a new file.

### Create a command class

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

### Implement the functions of the class

Functions to implement:
- **GetName** (mandatory)
  - Returns the name of the command.
  - Try to be consistent with the names of the already existing ones.
- **GetSchemaDefinitions** (optional)
  - Returns the schema definitions.
  - In a JSON schema it's possible to define some parts of the schema, and reference it later from another schema.
  - Must be implemented only if either the input or response schema references schema definitions.
- **GetInputParametersSchema** (optional)
  - Defines the JSON schema of input parameters.
  - Must be implemented only if the command has input parameters.
- **GetResponseSchema** (optional)
  - Defines the JSON schema of response parameters.
  - Must be implemented only if the command has response parameters.
- **Execute** (mandatory)
  - This is the function that does the actual command.

TODO: Explain schema definitions.

### Register the new command

Open the `Sources/AddOn/AddOnMain.cpp` file, and add the new command in the `Initialize` function.

### Update the documentation

TODO: Add documentation instructions.
