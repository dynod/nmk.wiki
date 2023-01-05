This page list the contributed items by the **`nmk-github`** plugin.

# Config

Here are the configuration items defined by the **`nmk-github`** plugin.

| **Name**             | **Type**  | **Default value** | **Usage** |
| --------             | --------  | ----------------- | --------- |
| githubAction         | str       | "${PROJECTDIR}/.github/workflows/build.yml" | Github actions file to be generated |
| githubActionTemplate | str       | "${BASEDIR}/templates/build.yml"            | Github actions template file |
| githubPythonVersions | List[str] | [] | List of python versions to be tested in Github actions |
| githubCommands       | Dict[str,str] | {"ubuntu-latest":"source loadme.sh nmk tests","windows-latest":".loadme.bat nmk tests",} | Dictionary of build commands, per OS name |
| githubLicense        | str       | "MPL"   | Name of the license to be displayed in the generated README badge, if any |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### gh.actions

This task is used to generate the **`githubAction`** file, to build the project with Github actions.

**Note:** these tasks are enabled only if python versions are defined (i.e. **`githubPythonVersions`** is not empty).