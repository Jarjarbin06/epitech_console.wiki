## Error (not in use yet)

### **Error**
Custom error Exception that improves debugging clarity.

**Features:**
- Custom title and message
- Optional file/line number reference
- Styled output using ANSI colors

**Constructor:**
- `Error(message="an error occurred", error="Error", link=None)`


### **ErrorLaunch**
Custom launch error class using the Error custom Exception.

**Constructor:**
- `ErrorLaunch(message="an error occurred during the launch", link=None)`


### **ErrorImport**
Custom import error class using the Error custom Exception.

**Constructor:**
- `ErrorImport(message="an error occurred during an import", link=None)`


### **ErrorType**
Custom type error class using the Error custom Exception.

**Constructor:**
- `ErrorType(message="an error occurred on a type", link=None)`


### **ErrorValue**
Custom value error class using the Error custom Exception.

**Constructor:**
- `ErrorValue(message="an error occurred on a value", link=None)`
