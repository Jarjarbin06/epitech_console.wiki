# Quick Start

This page provides simple examples to help you start using **epitech_console** immediately.

---

## Print Styled Text

```python
from epitech_console import Text, ANSI, System

epitech_color = ANSI.Color.epitech_fg() + ANSI.Color.rgb_bg(0, 0, 0)

message = epitech_color + Text.Text("Hello").bold()
System.Console.print(message)
```

## Display an Animation

```python
from epitech_console import Animation, System

anim = Animation.Animation(Animation.BasePack.P_FILL_R)

for _ in range(5):
    System.Console.print(anim.render(delete=True), sleep=0.5)
    anim.update()
```
