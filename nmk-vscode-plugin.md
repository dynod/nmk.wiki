This page list the contributed items by the **`nmk-vscode`** plugin.

# Config

Here are the configuration items defined by the **`nmk-vscode`** plugin.

| **Name**             | **Type**  | **Default value** | **Usage** |
| --------             | --------  | ----------------- | --------- |
| vscodeFolder         | str       | "${PROJECTDIR}/.vscode" | Folder for VSCode files |
| vscodeSettings | str       | "${vscodeFolder}/settings.json"            | VSCode settings file |
| vscodeSettingsFiles | List[str] | [] | List of VSCode settings files to be merged |
| vscodeSettingsItems       | Dict[str,str] | {} | Dict of VSCode settings items to be merged |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### vs.settings

This task is used to generate the **`${vscodeSettings}`** file, by merging settings coming from **`${vscodeSettingsFiles}`** and **`${vscodeSettingsItems}`** variables.
