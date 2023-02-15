Here you can find some information about contributing to the Tapir Additional JSON Commands Archicad Add-On.

# How to contribute?

- It's recommended to validate your idea with the community. You can also check the [list of command requests](https://github.com/orgs/ENZYME-APD/projects/4/views/12).
- Create your own fork of the [tapir-archicad-automation](https://github.com/ENZYME-APD/tapir-archicad-automation) repository.
- Create a branch on your fork for the contribution. Ideally every feature or bug fix should have a separate branch.
- When you are ready with the implementation, open a Pull Request targeting the main branch of the repository.

# How to build the Add-On?

## Install prerequisites

You should install some prerequisites to build the Add-On:
- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads).
- [Archicad API Development Kit](https://archicadapi.graphisoft.com) for the target Archicad version.
- [CMake](https://cmake.org) for generating the project file (3.16+).
- [Python](https://www.python.org) for resource compilation (2.7+ or 3.8+).

## Build the Add-On

You can find the source code of the Add-On in the `archicad-addon` folder.

- Generate the project with cmake.
  - During configuration you only have to set the path of the Archicad API Development Kit.
  - On Windows you can use the latest Visual Studio, but make sure to set the platform toolset to v142.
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

    virtual bool IsUsingCommonSchemaDefinitions () const override;
    virtual GS::Optional<GS::UniString> GetInputParametersSchema () const override;
    virtual GS::Optional<GS::UniString> GetResponseSchema () const override;

    virtual GS::ObjectState Execute (const GS::ObjectState&, GS::ProcessControl&) const override;
};
```

## Implement the functions of the class

Functions to implement:
- **GetName** (mandatory): Returns the name of the command.
- **IsUsingCommonSchemaDefinitions** (optional): Returns true if the input or response schema uses any common schema definitons, false otherwise.
- **GetInputParametersSchema** (optional): Returns the schema for the input parameters if there are any.
- **GetResponseSchema** (optional): Returns the schema for the result parameters if there are any.
- **Execute** (mandatory): This is the function that does the actual job.

### How schema definitions work?

The input and the response schema is a [standard JSON schema](http://json-schema.org/). Sometimes it's easier to break the schema down to smaller logical building blocks that can be reused later. These are the schema definitions.

For example, let's see the response schema for the `GetSelectedElements` command. It returns a list of elements that sounds something useful for other commands, too. This is how the schema definition looks like:
```json
{
    "type": "object",
    "properties": {
        "elements": {
            "$ref": "#/Elements"
        }
    },
    "additionalProperties": false,
    "required": [
        "elements"
    ]
}
```

Please not the `$ref` tag. It means that it references a common schema. If you take a look at the common schema in the `SchemaDefinitions.cpp` file, you will find this:
```json
"Elements": {
    "type": "array",
    "description": "A list of elements.",
    "items": {
        "$ref": "#/ElementIdArrayItem"
    }
}
```

As you can see it can reference another definitions from this file, and builds up the definition recursively. The common schema definition file can be a collection of every schema definition that can be used from commands.

## Register the new command

Open the `Sources/AddOn/AddOnMain.cpp` file, and add the new command in the `Initialize` function.

## Test the command

You can simply modify the `Examples/test.py` file to call your command, and check if it works correctly.

## Update the documentation

The documentation for the Add-On is in the `docs\archicad-addon` folder. When implementing or modifying a command, the documentation needs to be updated.

- If you modified common schema definitions, update the `common_schema_definitions.js` file with the content of the schema definitions from the `SchemaDefinitions.cpp` file.
- If you added a new command, add it to the `command_definitions.js` file.
  - By following the pattern in that file fill out the name, the description, the input and the output fields.
  - The version number means the current version of the Add-On. You can find this information in the [Sources/AddOn/AddOnVersion.hpp](https://github.com/ENZYME-APD/tapir-archicad-automation/blob/main/archicad-addon/Sources/AddOn/AddOnVersion.hpp) file.

The documentation is published automatically, you don't have to do anything else.