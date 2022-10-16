**`nmk`** can be used without being "installed" (meaning a system-level install).

There two cases:
* either you want to build an existing **`nmk`** project
* or you want to bootstrap a new one

# Building an existing project

Each **`nmk`** project provides a **`loadme.sh`** script, that can be "sourced" to bootstrap everything:
* check system requirements
* create a python venv
* install **`nmk`** (and potentially other project requirements
* setup **`nmk`** completion

In other words, you can build a freshly cloned nmk project with these two commands:
```shell
$ source loadme.sh
$ nmk
```