
## System Module

### **Console**
Enhanced print system for controlled output and other terminal utils.

**Features:**
- Custom prefix (`start`) and suffix (`end`)
- Sleep delay support
- Optional truncation to terminal width
- Stream selection (`stdout`, file objects, etc.)
- User input
- Stream flush

**Method:**
- `print(value, start="", end="\n", file=stdout, sleep=None)`
- `input(msg="Input", separator=" >>> ", wanted_type=str)`
- `flush(stream=stdout)`

---

### **Config**
Handles creation, validation, and reading of `.ini` configuration files.

**Main methods:**
- `exist(path, file_name="config.ini")`
- `create(path, data=None, file_name="config.ini")`
- `read(path, file_name="config.ini")`

---

### **Action** & **Actions**
Utility classes for saving functions with arguments and running grouped actions.

**Use cases:**
- Logging user actions
- Automating batch operations
- Delayed or repeated execution

---
### **Log**
Class dedicated to log file management with structured entries, persistence, and formatted display.

**Purpose:**
- Centralize application events and messages
- Provide clear and persistent execution traces
- Improve debugging and auditing capabilities

**API:**
- `Log(path: str, file_name: str | None = None)`: Create or open a log file.
- `log(status: str, title: str, description: str)`: Create a formatted log entry and save it to the log file.
- `comment(comment: str)`: Add a raw (non-formatted) comment to the log file.
- `save(log_str: str)`: Write a custom string directly to the log file.
- `close(delete: bool = False)`: Finalize and close the log file.  
  Delete the file if `delete=True`.
- `delete()`: Delete the log file.
- `read()`: Return the full content of the log file.
- `show()`: Display the log file content as a formatted table in the console.

---

### **Setting**
Static class responsible for global module configuration.

**Purpose:**
- Centralize package metadata
- Control console, logging, and runtime behavior
- Enable dynamic configuration updates

**API:**
- `update()`  
  Update settings from their source (internal values, config files, or environment).

**Class variables:**
- `S_PACKAGE_NAME`: Package name.
- `S_PACKAGE_VERSION`: Package version.
- `S_PACKAGE_DESCRIPTION`: Package description.
- `S_PACKAGE_REPOSITORY`: Package repository URL.
- `S_SETTING_SHOW_BANNER`: Enable or disable the startup banner.
- `S_SETTING_AUTO_COLOR`: Enable automatic ANSI color handling.
- `S_SETTING_SAFE_MODE`: Enable safe mode behavior.
- `S_SETTING_MINIMAL_MODE`: Enable minimal output mode.
- `S_SETTING_DEBUG`: Enable debug mode.
- `S_SETTING_LOG`: Enable or disable logging.
- `S_LOG_FILE`: Active log file reference or path.

### **StopWatch**
Measures elapsed time precisely.

**Methods:**
- `start()`
- `stop()`
- `update()`
- `elapsed(auto_update=False)`
- `reset()`

---

### **Time**
Convenience functions for pausing execution.

**Methods:**
- `wait(seconds)`
- `pause(message="Press enter to continue...")`
