This page list the contributed items by the **`nmk-python`** plugin.

# Config

Here are the configuration items defined by the **`nmk-python`** plugin.

| **Name**           | **Type**  | **Default value** | **Usage** |
| --------           | --------  | ----------------- | --------- |
| pythonVersion         | str       |    | Version converted for python packaging (see https://www.python.org/dev/peps/pep-0440/) for the current project, from **`gitVersion`** value |
| pythonVersionStamp    | str       |    | Python version stamp file, updated each time **`pythonVersion`** value changes |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### py.version

This task is used to update the **`pythonVersionStamp`** file, each time the **`gitVersion`** and **`pythonVersion`** values are updated.