
## Animation Module

### **Animation**
A frame-based renderer for console animations.

**Features:**
- Handles lists of frames or pre-defined animations.
- Supports auto-reset cycling.
- Works seamlessly with `System.Console.print()` for smooth playback.

**Key methods:**
- `Animation(animation: list[str] | str = "")`
- `update(auto_reset: True)`
- `render(delete: False)` — Render current frame, optionally deleting the previous one.

**Length support:**  
`len(Animation)` returns the visible length of the current frame.

---

### **BasePack**
Pre-built animation frames (fill, slider, loading, etc.).

**Key function:**
- `update(style)` — Rebuild all frames to match a chosen Style.

---

### **ProgressBar**
Configurable progress bar with animation and styling support.

**Features:**
- Adjustable length
- Percent styles (`num`, `bar`, `mix`)
- Optional spinner (animated or static)
- Customizable borders and arrows

**Main methods:**
- `update(percent, update_spinner=True, auto_reset=True)`
- `render(color, hide_spinner_at_end=True, delete=False)`

---

### **Spinner**
Pre-made spinner animations.

**Available spinners:**
- `stick()`
- `plus()`
- `cross()`

All can be styled using `Style`.

---

### **Style**
Defines the visual representation of progress bars and spinners.

**Components include:**
- On/off symbols
- Arrow characters
- Border characters
