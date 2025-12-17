## Text Module

### **Text**
The `Text` class represents stylable and composable text designed for terminal output.  
It supports chaining, ANSI formatting, and embedded links.

**Main features:**
- Wraps plain text in a formatting-capable object.
- Compatible with ANSI sequences and `Format` utilities.
- Supports link generation for terminals/editors that recognize them.

**Key methods:**
- `Text(text: list[Any | str] | Any | str = "")` — Create a text object.
- `url_link(url: str, text: str | None = None)` — Create a clickable URL.
- `file_link(path: str, line: int | None = None)` — Create a file reference link.

**support:**  
`len(Text(...))` returns the character count.
`str(Text(...))` returns string of the object.
`repr(Text(...))` returns the representation of the object.

---

### **Format**
Tools to apply visual styles to `Text`, ANSI blocks, animations, and strings.

**Available styling methods:**
- `reset`, `bold()`, `italic()`, `underline()`, `hide()`, `strikthrough()`
- Semantic styles: `error()`, `warning()`, `valid()`, `info()`
- `apply(obj: Any, sequence: Any | None = None)` — Apply any ANSI sequence to any supported object.

**Utilities:**
- `tree(d: dict | str | list, title: str | None = None, indent: int= 0)` — Generate a tree-like structure (similar to `bash tree`).
- `module_tree()` — Display the internal module structure.
