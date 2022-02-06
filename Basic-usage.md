This page describes basic **`nmk`** usage and the supported command line options.

Use **`nmk -h`** to get live help about these options in the terminal.

```
user@host:~$ nmk -h
usage: nmk [-h] [-V] [-q | --info | -v] [--log-file L] [--no-logs] [-r R] [--no-cache] [-p P] [--config JSON] [--print K] [task [task ...]]

Next-gen make-like build system

positional arguments:
  task               build task to execute

optional arguments:
  -h, --help         show this help message and exit
  -V, --version      show program's version number and exit

logging options:
  -q, --quiet        quiet mode (only warning/error messages)
  --info             default mode
  -v, --verbose      verbose mode (all messages, including debug ones)
  --log-file L       write logs to L (default: {ROOTDIR}/.nmk/nmk.log)
  --no-logs          disable logging

root folder options:
  -r R, --root R     root folder (default: virtual env parent)
  --no-cache         clear cache before resolving references

project options:
  -p P, --project P  project file (default: nmk.yml)

config options:
  --config JSON      contribute to config from json fragment
  --print K          print required config item(s) and exit
```

***

# Logging

## Levels
**`nmk`** prints logs on different levels, and stdout log display can be configured using one of the verbosity options:
- **`--info`** (default): only info (**[I]**) and higher level logs will be displayed
- **`-q, --quiet`**: only warning (**[W]**) and error (**[E]**) logs will be displayed
- **`-v, --verbose`**: all logs (including debug (**[D]**) ones) will be displayed

## File
In addition to the displayed ones, logs are persisted in a file, configured with **`--log-file`** option.
Default log file is **`{ROOTDIR}/.nmk/nmk.log`** (**`{ROOTDIR}`** being the root folder -- see below).

The log file is logging all levels (including debug one), whatever is the chosen level for stdout display (see above).
It uses a rotating mechanism, to start a new log file as soon as a given size (1MB) is reached. Up to 5 backup log files are
kept before being deleted. At the moment, log file size + backup count is hard coded and can't be configured.

## Disabling logs
Logs can be completely disabled (both displayed and persisted ones) if the **`--no-logs`** option is used.

## Format
In quiet/info mode, logs are displayed using this format:
> **`<day> <time> [<level>] <emoji> - <string>`**

Example:
```
2022-01-26 17:39:06 [I] ⏬ - Caching remote references...
2022-01-26 17:39:07 [I] 🏁 - Nothing to do
```

In verbose mode, logs are displayed with a bit mode details, using this format:
> **`<day> <time>.<ms> [<level>] <logger> <emoji> - <string> - <file>:<function>:<line>`**

Example:
```
2022-01-26 17:39:06.936 [D] nmk 🐛 - ----- nmk version 0.0.0.post10+g2b08b30 ----- - logs.py:log:44
2022-01-26 17:39:06.936 [D] nmk 🐛 - called with args: Namespace(cache=PosixPath('.nmk'), log_file='{cache}/nmk.log', log_level=20, no_cache=True, no_logs=False, project=PosixPath('src/tests/templates/remote_repo_ref_valid.yml'), start_time=datetime.datetime(2022, 1, 26, 17, 39, 6, 935057), tasks=[]) - logs.py:log:44
2022-01-26 17:39:06.936 [D] nmk 🐛 - Cache cleared! - logs.py:log:44
2022-01-26 17:39:06.936 [D] nmk 🐛 - Loading model from src/tests/templates/remote_repo_ref_valid.yml - logs.py:log:44
2022-01-26 17:39:06.937 [D] nmk 🐛 - Loading model schema from ~/dev/nmk/venv/lib/python3.8/site-packages/nmk/model.yml - logs.py:log:44
2022-01-26 17:39:06.945 [I] nmk ⏬ - Caching remote references... - logs.py:log:44
2022-01-26 17:39:06.946 [D] urllib3.connectionpool Starting new HTTPS connection (1): github.com:443 - connectionpool.py:_new_conn:1001
2022-01-26 17:39:07.133 [D] urllib3.connectionpool https://github.com:443 "GET /dynod/nmk/archive/refs/heads/main.zip HTTP/1.1" 302 123 - connectionpool.py:_make_request:456
2022-01-26 17:39:07.136 [D] urllib3.connectionpool Starting new HTTPS connection (1): codeload.github.com:443 - connectionpool.py:_new_conn:1001
2022-01-26 17:39:07.386 [D] urllib3.connectionpool https://codeload.github.com:443 "GET /dynod/nmk/zip/refs/heads/main HTTP/1.1" 200 None - connectionpool.py:_make_request:456
2022-01-26 17:39:07.408 [D] nmk 🐛 - Loading model from .nmk/cache/edf58043604736a533989f7425cb03b96c283386/nmk-main/src/tests/templates/simplest.yml - logs.py:log:44
2022-01-26 17:39:07.413 [I] nmk 🏁 - Nothing to do - logs.py:log:44
```

***

# Root folder

## Defining the root folder
The **`nmk`** root folder is by default located as the parent of the currently activated Python virtualenv (i.e. the one containing the currently running version of **`nmk`**). Relatively to this root folder, **`nmk`** will setup a cache folder (called **`.nmk`**) used to store logs, and temporary files to speed up following builds.

This default location for the root folder has been chosen to allow multiple sub-projects to share the same Python virtualenv and cache folders.

The root folder can also be configured to a custom location using the **`-r, --root`** option.

## Clear cache
When using **`--no-cache`** option, the cache folder (see above) is cleared before running the build.

***

# Project

The project file is the main entry point to declare tasks for **`nmk`** build.

It is configured using the **`-p, --project`** option, and can be either a local path, or a remote URL (see [supported URLs](Project-file-format#url-references))

Default project file is **`nmk.yml`** (relative to current working directory).

Project file is a [YAML](https://yaml.org/) file, and has to conform with [this format](Project-file-format).

***

# Config

Configuration is handled through the **`config`** node of project files.

## Extra configuration

In addition to project files content, extra configuration can be provided through the **`--config`** option. This option value must be a valid json object, allowing to either:
- define additional config items
- override config items from project files

Note that the **`--config`** option contributed configuration is applied __after__ the whole project file model has been loaded.

## Print configuration

The **`--print`** option can be used to dump any configuration item value, after the project file model has been loaded (and after the **`--config`** option has been applied, if any). This dump will be displayed as a json object (each **`--print`** option value being a key of the object).

> **Notes:**
> - once the dump is displayed, **`nmk`** will exit (the build phase is completely skipped).
> - if **`-q | --quiet`** option is used, only the json object will be displayed (without logging prefix), ready to be processed by any scripting logic (e.g. **`jq`** or others)

