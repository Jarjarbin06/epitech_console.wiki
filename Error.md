## Error (not in use yet)

### **Error**
Custom error class that improves debugging clarity.

**Features:**
- Custom title and message
- Optional file/line number reference
- Styled output using ANSI colors

**Constructor:**
- `Error(message="an error occurred", error="Error", link=None)`


### **ErrorLaunch**
Custom error class using the Error custom Exception.

**Constructor:**
- `Error(message="an error occurred during the launch", link=None)`
