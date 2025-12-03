## Text Module

### **Text**
The `Text` class represents stylable and composable text designed for terminal output.  
It supports chaining, ANSI formatting, and embedded links.

**Main features:**
- Wraps plain text in a formatting-capable object.
- Compatible with ANSI sequences and `Format` utilities.
- Supports link generation for terminals/editors that recognize them.

**Key methods:**
- `Text(text: object | str = "")` — Create a text object.
- `url_link(url: str, text: str | None = None)` — Create a clickable URL.
- `file_link(path: str, line: int | None = None)` — Create a file reference link.

**Length support:**  
`len(Text(...))` returns the visible character count.

---

### **Format**
Tools to apply visual styles to `Text`, ANSI blocks, animations, and strings.

**Available styling methods:**
- `bold()`, `italic()`, `underline()`, `strikthrough()`, `hide()`
- Semantic styles: `error()`, `warning()`, `ok()`, `info()`
- `reset()` — Clear formatting.
- `apply(obj, sequence)` — Apply any ANSI sequence to any supported object.

**Utilities:**
- `tree(d, title=None, indent=0)` — Generate a tree-like structure (similar to `bash tree`).
- `module_tree()` — Display the internal module structure.
