This page list the contributed items by the **`nmk-python`** plugin.

# Config

Here are the configuration items defined by the **`nmk-python`** plugin.

| **Name**           | **Type**  | **Default value** | **Usage** |
| --------           | --------  | ----------------- | --------- |
| pythonVersion      | str       |    | Version converted for python packaging (see https://www.python.org/dev/peps/pep-0440/) for the current project, from **`gitVersion`** value |
| pythonVersionStamp | str       |    | Python version stamp file, updated each time **`pythonVersion`** value changes |
| pythonSrcFolders   | List[str] | ["${sourceDir}"] | List of folders containing python source files |
| pythonFoundSrcFiles | List[Path] |  | Dynamically resolved list of python source files (by browsing **`pythonSrcFolders`** content), excluding generated + test ones |
| pythonGeneratedSrcFiles | List[Path] | [] | Extensible list of python generated source files (too be used by source code generation plug-ins |
| pythonTestSources  | str       | "${sourceDir}/tests" | Root folder for python test files |
| pythonTestSrcFiles    | List[Path] |  | Dynamically resolved list of python test source files (by browsing **`pythonTestSources`** content) |
| pythonSrcFiles | List[Path] |  | Merge of **`pythonFoundSrcFiles`**, **`pythonGeneratedSrcFiles`** and **`pythonTestSrcFiles`** lists |
| pythonSetupCfg     | str       | "${PROJECTDIR}/setup.cfg" | Python setup config file to be generated |
| pythonSetupPy      | str       | "${PROJECTDIR}/setup.py" | Python setup executable file to be generated |
| pythonSetupCfgFiles | List[str] |  | List of python setup file fragments, to be merged in generated setup file |
| pythonSetupItems   | Dict[str, Dict[str,str]] | | Dict of sections/key/values setup items, to be updated after files merged in generated setup file |
| pythonSetupPyTemplate | str  | "${BASEDIR}/templates/setup.py" | Template for python setup executable file to be generated |
| pythonLineLength   | int     | 160  | Line length for python source files (used by different source processing tools) |
| pythonFormatStamp  | str     | "${outputDir}/.format" | Stamp file for last vode format tools execution |
| pythonFlakeStamp   | str     | "${outputDir}/.flake" | Stamp file for last flake8 tool execution |
| pythonIgnoredRules | List[str] | | List of flake8 ignored rules |
| pythonPackage      | str     | "UNKNOWN" | Name of the python package to be built |
| pythonMinVersion   | str     | "3.8"     | Minimum python version supported by this package |
| pythonMaxVersion   | str     | "3.11"    | Maximum python version supported by this package |
| pythonArtifacts    | str     | "${outputDir}/artifacts" | Output folder for built python artifacts |
| pythonDist         | str     | "${pythonArtifacts}/${pythonPackage}-${pythonVersion}.tar.gz" | Python source distribution artifact |
| pythonWheel        | str     | "${pythonArtifacts}/${pythonPackage}-${pythonVersion}-py3-none-any.whl" | Python wheel artifact |
| pythonPackageRequirements | List[str] | | List of python dependencies for the built python package (will also be installed in current venv) |
| pythonCoverageHtmlReport | str | "${outputDir}/coverage-report" | Output folder for coverage report (HTML format) |
| pythonCoverageXmlReport | str | "${outputDir}/coverage.xml" | Output file for coverage report (XML format) |
| pythonCoverageFile | str | "${outputDir}/.coverage" | Output data file for coverage |
| pythonTestOutput | str | "${outputDir}/tests" | Output folder for python tests |
| pytestExtraArgs | str | "--cov-fail-under=100" | Command line arguments for pytest |



***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

**Note:** these tasks are enabled only if python source files are found (i.e. **`pythonSrcFiles`** is not empty).

### py.version

This task is used to update the **`pythonVersionStamp`** file, each time the **`gitVersion`** and **`pythonVersion`** values are updated.

### py.setup

This task generates both **`pythonSetupCfg`** file (from fragments listed in **`pythonSetupCfgFiles`** and items declared in **`pythonSetupItems`**) and **`pythonSetupPy`** file (from **`pythonSetupPyTemplate`** template).

Setup file fragments are processed as [Jinja templates](https://jinja.palletsprojects.com/), and can reference config items keywords that will be inserted in the generated setup file.

### py.format

This task will format the python source code using following tools:
* [black](https://github.com/psf/black)
* [isort](https://github.com/PyCQA/isort)

### py.analyze

This task will analyze the python source code using the [flake8](https://github.com/PyCQA/flake8) tool. The task will fail if there is at least one issue.

## Build tasks

All the following tasks are declared as **`build`** task dependencies.

**Note:** these tasks are enabled only if python source files are found (i.e. **`pythonSrcFiles`** is not empty).

### py.build

This task will build both the python source distribution (**`pythonDist`**) and wheel (**`pythonWheel`**).

### py.install

This task will install the built python wheel in the current venv.

## Test tasks

All the following tasks are declared as **`tests`** task dependencies.

**Note:** these tasks are enabled only if python test source files are found (i.e. **`pythonTestFiles`** is not empty).

### py.tests

This task will trigger pytest tool to execute automated tests. This task is not incremental and will be executed each time it is called.