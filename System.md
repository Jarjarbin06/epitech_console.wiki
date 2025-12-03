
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
