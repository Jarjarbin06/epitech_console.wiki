# Installation

This page explains how to install, update and uninstall **epitech_console** on your system.

> **Requirement:**  
> Python **3.11 or newer** must be installed.

To check your Python version:

```bash
python --version
```

## Install
PyPI (Release Version)(Recommended)
```bash
pip install epitech_console
```

GitHub (Release Version)
```bash
git clone -b latest https://github.com/Jarjarbin06/epitech_console.git
cd epitech_console
make install
```

GitHub (Development Version)
```bash
git clone https://github.com/Jarjarbin06/epitech_console.git
cd epitech_console
make install
```

## Update
PyPI:
```bash
pip install --upgrade epitech_console
```

GitHub:
```bash
git pull
make reinstall
```

## Uninstall
PyPI:
```bash
pip uninstall epitech_console
```

GitHub:
```bash
make uninstall
```
