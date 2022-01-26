Project files for **`nmk`** are [YAML](https://yaml.org/) files, and have to conform with the format described on this page.

# References

Project files can reference any other project file. This allows to break down the build definition into a very modular layout, by mixing local project tasks with remote "plug-ins" providing reusable tasks.

Example:
```
refs:
    - someOtherProject.yml
    - <sampleRepo>/src/tests/templates/simplest.yml
    - sampleRepo: https://github.com/dynod/nmk/archive/refs/heads/main.zip!nmk-main
    - <workspaceRepo>/common.yml
    - workspaceRepo:
        remote: https://github.com/dynod/nmk/archive/refs/heads/main.zip!nmk-main
        local: ../..
```

References are defined as an array value for **`refs`** top-level project property.

## Local references
Any project file can reference any other local project file, by simply specifying its path. Relative paths are reckoned relatively to referencing project file parent directory. Absolute paths are accepted, but will raise a warning during the build (using absolute paths is typically non-portable, and should be avoided).

> Example:
> ```
> refs:
>     - someOtherProject.yml
> ```

