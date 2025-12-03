## ANSI Module

### **ANSI**
Base class for constructing ANSI escape sequences.

**Main roles:**
- Defines raw escape sequences.
- Allows combining/customizing terminal control instructions.
- All color, cursor, and line utilities rely on this base.

**Key attributes:**
- `ESC` — Base escape character.
- `len(ANSI(...))` returns the number of visible characters (usually 0).

---

### **BasePack**
Pre-built coloring ANSI sequences (error, warning, ok, info).

**Key function:**
- `update()` — Rebuild all colors. (no real use yet except when initializing)

---

### **Color**
Provides all color-related ANSI sequences.

**Capabilities:**
- Standard colors:  
  `color_fg(code)`, `color_bg(code)`
- True RGB support:  
  `rgb_fg(r,g,b)`, `rgb_bg(r,g,b)`
- Epitech-themed palettes:  
  `epitech_fg()`, `epitech_bg()`  
  `epitech_dark_fg()`, `epitech_dark_bg()`

---

### **Cursor**
Controls terminal cursor movement and visibility.

**Main methods:**
- Movement: `up()`, `down()`, `left()`, `right()`, `move(x,y)`
- Positioning: `set()`, `reset()`, `move_column()`
- Line navigation: `previous()`, `next()`, `top()`
- Visibility: `hide()`, `show()`

---

### **Line**
Provides tools for clearing lines and sections of the terminal.

**Commands:**
- `clear_line()` — Clear entire line.
- `clear_start_line()` — Clear from start to cursor.
- `clear_end_line()` — Clear from cursor to end.
- `clear_screen()` — Clear the screen.
- `clear()` — Clear screen and reset cursor.
- `clear_previous_line()` — Clear previous line and move cursor.
