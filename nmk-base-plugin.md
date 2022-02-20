This page list the contributed items by the **`nmk-base`** plugin.

# Config

Here are the configuration items defined by the **`nmk-base`** plugin.

| **Name**           | **Type** | **Default value** | **Usage** |
| --------           | -------- | ----------------- | --------- |
| outputDir          | str      | ${PROJECTDIR}/out | Output folder used to generate build artifacts, temporary files, tools reports, etc... |
| nmkPluginsVersions | object   |                   | Plugins versions, indexed by names, to be displayed by **`version`** task |
| nmkPluginsDocs     | object   |                   | Plugins helps pages URLs indexed by names, to be displayed by **`help`** task |
| linuxLoadMe        | str      | ${PROJECTDIR}/loadme.sh | Load script to be generated for Linux by **`loadme`** task |
| windowsLoadMe      | str      | ${PROJECTDIR}/loadme.bat | Load script to be generated for Windows by **`loadme`** task |
| pythonForLinuxVenv | str      | python3           | Python command to be called when creating venv by **`loadme`** task, on Linux |
| pythonForWindowsVenv | str    | python            | Python command to be called when creating venv by **`loadme`** task, on Windows |