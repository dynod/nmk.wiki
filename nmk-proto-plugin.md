This page list the contributed items by the **`nmk-proto`** plugin.

# Config

Here are the configuration items defined by the **`nmk-proto`** plugin.

| **Name**             | **Type**  | **Default value**      | **Usage** |
| --------             | --------  | -----------------      | --------- |
| protoFolder         | str        | "${PROJECTDIR}/protos" | Folder for proto sources |
| protoDeps           | List[str]  | []                     | Extra proto paths for code generation |
| protoDisableCheck   | bool       | False                  | Is set to true, disable all generated code check tasks (see below) |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### proto.gen.py

This task is used to generate python source code from protos files found in **`${protoFolder}`** folder.
Files will be generated in first found python source folder (first element of **`${pythonSrcFolders}`**).
Generated python module(s) folder(s) will be automatically declared to be ignored by flake8 tool and source code coverage when running pytest.
This task is executed only if current project also references the **`nmk-python`** plugin.

## Test tasks

All the following tasks are declared as **`tests`** task dependencies.

### proto.check.py

This task verifies if generated code can correctly be imported in a python script. This task typically fails if 2 different enums are defining the same constant.
