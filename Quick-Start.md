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

## Create a Custom Animation

```python
from epitech_console import Animation, System

anim = Animation.Animation(["Frame 1", "Frame 2", "Frame 3"])

for _ in range(5):
    System.Console.print(anim.render(delete=True), sleep=0.5)
    anim.update()
```

## Use a Progress Bar
```python
from epitech_console.Animation import ProgressBar, Spinner
from epitech_console import System

spinner = Spinner.stick()
bar = ProgressBar(length=20, percent_style="mix", spinner=spinner)

for i in range(101):
    bar.update(i, update_spinner=(i % 5 == 0))
    System.Console.print(bar.render(delete=True), sleep=0.05)
```

## Measure Time with StopWatch
```python
from epitech_console import System

sw = System.StopWatch(start=True)
System.Time.sleep(2)
sw.stop()
System.Console.print(f"Elapsed time: {sw.elapsed()}")
```

## Create or Load a Config File
```python
from epitech_console.System import Config

path = "."

if not Config.exist(path):
    Config.create(
        path,
        {
            "GENERALE": {"theme": "dark", "language": "en"},
            "USER": {"username": "guest", "email": "email@example.com"}
        }
    )
```
