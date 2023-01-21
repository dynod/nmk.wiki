This page list the contributed items by the **`nmk-github`** plugin.

# Config

Here are the configuration items defined by the **`nmk-github`** plugin.

| **Name**             | **Type**  | **Default value** | **Usage** |
| --------             | --------  | ----------------- | --------- |
| githubAction         | str       | "${PROJECTDIR}/.github/workflows/build.yml" | Github actions file to be generated |
| githubActionTemplate | str       | "${BASEDIR}/templates/build.yml"            | Github actions template file |
| githubPythonVersions | List[str] | [] | List of python versions to be tested in Github actions (manual configuration). |
| githubDetectedPythonVersions | List[str] | Generated | List of python versions to be tested in Github actions. Returns **`githubPythonVersions`** if set. Otherwise if **`nmk-python`** plugin is used, the supported python versions range will be returned instead. Otherwise returns []. |
| githubOSImages       | List[str] | ["ubuntu-latest", "windows-latest"] | List of OS images to be tested in Github actions |
| githubCommand        | str | "source loadme.sh nmk tests" | Build command for Github action |
| githubLicense        | str       | "MPL"   | Name of the license to be displayed in the generated README badge, if any |
| githubUser           | str       | Detected from git remote URL | Github account user name |
| githubRepo           | str       | Detected from git remote URL | Github repository name |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### gh.actions

This task is used to generate the **`githubAction`** file, to build the project with Github actions.

**Note:** these tasks are enabled only if python versions are defined (i.e. **`githubDetectedPythonVersions`** is not empty).