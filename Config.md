# Configuration File (`config.ini`)

The `epitech_console` package uses a configuration file to control global behaviors such as banner display, automatic coloring, debugging, and more.  
This file is automatically created when the package is imported for the first time (if it does not already exist).

Below is the default configuration:

```ini
[PACKAGE]
name = epitech_console
version = 0.1.6
description = Console tools (animation / colored printing / formating / etc...)
repository = https://github.com/Jarjarbin06/epitech_console

[SETTING]
show-banner = True
auto-color = True
safe-mode = False
minimal-mode = False
debug = True
debug-full = True
log = True
opened-log = null
```

## Sections Overview
### [PACKAGE]
Contains metadata about the installed package.
| Key | Type | Description |
|:--:|:--:|:-- |
| name | str | The name of the package. |
| version | str | Current version of the package. |
| description | str | Short description of what the package provides. |
| repository | str | URL to the project’s GitHub repository. |

### [SETTING]
Controls the behavior of the console utilities.
| Key | Type | Default | Description |
|:--:|:--:|:--:|:-- |
| show-banner | bool | True | Displays the welcome banner when importing the package. |
| auto-color | bool | True | Automatically applies colors when using text formatting utilities. |
| safe-mode | bool | False | Disables animations and advanced features for compatibility with non-ANSI terminals. |
| minimal-mode | bool | False | Uses a simplified output style (e.g., no heavy formatting). |
| debug | bool | True | Enables debug messages. |
| debug-full | bool | True | Enables full debug messages. |
| log | bool | True | Enables internal operation logging. |
| opened-log | str | null | currently opened log file. |

## Editing the Configuration
You may edit the configuration manually:
```bash
nano config.ini
```

Or update it programmatically:
```python
from epitech_console.System import Config

config = Config.read(".")
config.set("SETTING", "show-banner", "False")

with open("./config.ini", "w") as f:
    config.write(f)
```

## Location of the Config File
When importing epitech_console, the module automatically checks and creates the config file inside the package directory:
```
epitech_console/
└── config.ini
```

If you want to generate a custom configuration:
```python
from epitech_console.System import Config

Config.create(".", {
    "GENERAL": {"theme": "dark"},
    "USER": {"username": "guest"}
})
```
