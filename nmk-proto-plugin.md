This page list the contributed items by the **`nmk-proto`** plugin.

# Config

Here are the configuration items defined by the **`nmk-proto`** plugin.

| **Name**             | **Type**  | **Default value**      | **Usage** |
| --------             | --------  | -----------------      | --------- |
| protoFolder         | str        | "${PROJECTDIR}/protos" | Folder for proto sources |
| protoDeps           | List[str]  | []                     | Extra proto paths for code generation |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### proto.python

This task is used to generate python source code from protos files found in **`${protoFolder}`** folder.
Files will be generated in first found python source folder (first element of **`${pythonSrcFolders}`**).
Generated python module(s) folder(s) will be automatically declared to be ignored by flake8 tool and source code coverage when running pytest.
This task is executed only if current project also references the **`nmk-python`** plugin.
