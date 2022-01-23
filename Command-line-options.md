This page lists the supported **`nmk`** command line options.

Use **`nmk -h`** to get live help about these options in the terminal.

```
user@host:~$ nmk -h
$ nmk -h
usage: nmk [-h] [-V] [-q | --info | -v] [--log-file L] [--no-logs] [--no-cache] [-o O] [-p P] [task [task ...]]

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
  --log-file L       write logs to LOG_FILE (default: {out}/{time}-nmk.log)
  --no-logs          disable logging

cache options:
  --no-cache         clear cache before resolving references

output options:
  -o O, --output O   build output directory (default: out)

project options:
  -p P, --project P  project file (default: nmk.yml)
```
