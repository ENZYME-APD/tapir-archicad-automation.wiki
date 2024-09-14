Here you can find some information about contributing to the Tapir Additional JSON Commands Archicad Add-On.

# How to build the Add-On?

## Install prerequisites

You should install some prerequisites to build the Add-On:
- Windows:
  - [Visual Studio](https://visualstudio.microsoft.com/downloads) (latest version is fine, but make sure that the v142 platform toolset is installed).
- macOS:
  - [Xcode](https://developer.apple.com/xcode) (latest version is fine).
- [Archicad API Development Kit](https://archicadapi.graphisoft.com) for the target Archicad version.
- [CMake](https://cmake.org) for generating the project file (3.16+).
- [Python](https://www.python.org) for resource compilation (2.7+ or 3.8+).

## Build the Add-On

On Windows, simply run the `Tools/build_all_win.bat` script. This will download all the requires API Development Kits, and will build the Add-On for all relevant Archicad versions. On Mac, you need to download the API Development Kit, and generate the project with CMake.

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

You can simply add a new file to the `Examples` folder that calls your command, and check if it works correctly.

## Regression tests

Before creating pull request, please **always execute the regression tests**. To do that simply start Archicad and run the `Test/test_examples.py` script.
That script runs all example scripts from `Examples` folder and compares the output to the presaved expected outputs.

Note, in case you updated or fixed a command or an example script the output may differ the expected output. In that case simply commit the changes of the expected output files.

## Update the documentation

Start Archicad, and run the `Examples/generate_documentation.py` script that updates the documentation with the new command. The documentation will be published automatically, you don't have to do anything else.

As executing `Examples/generate_documentation.py` is also part of regression testing the examples, you don't have to care about updating the documentation anymore.