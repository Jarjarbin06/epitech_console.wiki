# PyPI Publishing

This page describes how **epitech_console** is published to **PyPI**, including versioning rules, packaging configuration, build steps, and release policies.

The goal is to keep the publishing process **reliable, reproducible, and simple**, while ensuring that only stable and tested versions are distributed.

---

## 1. Package Information

### 1.1 Package Name
- **epitech_console**

### 1.2 Target Index
- **PyPI (production)**  
  TestPyPI is not used.

---

## 2. Packaging Configuration

### 2.1 Build System
The project uses **PEP 517 / PEP 518** compliant packaging.

### 2.2 Configuration File
- `pyproject.toml`

This file contains:
- Project metadata
- Dependencies
- Python version constraints
- Build backend configuration

### 2.3 Build Backend
- Standard Python build backend (`setuptools` / `wheel` via `pyproject.toml`)

---

## 3. Python Compatibility

### 3.1 Minimum Python Version
- **Python >= 3.11**

Lower versions are not supported.

### 3.2 Language
- **Pure Python**
- No compiled extensions

---

## 4. Versioning & Release Policy

### 4.1 Versioning Scheme
The project follows a **semantic-like versioning** pattern:

`SYSTEM.MAJOR.MINOR.PATCH`

SYSTEM:
New project's base (updated once the package is re-coded from the beginning)

MAJOR:
New big feature/type of feature

MINOR:
New features and previous feature update

PATCH:
Feature fix and upgrade

Example:

`v0.1.8.2`

### 4.2 Stable Releases Only
Only **fully working and tested versions** are published:
- Published to PyPI
- Tagged as GitHub Releases

### 4.3 Development Versions
- **Alpha and beta versions are not published to PyPI**
- They are stored as **Git branches** in the repository

---

## 5. Build & Upload Process

### 5.1 Build Type
- Source distribution (`sdist`)
- Wheel distribution (`bdist_wheel`)

### 5.2 Upload Method
- **Manual local upload**

The maintainer builds and uploads the package from a local environment.

### 5.3 Typical Publishing Commands

```bash
# Clean previous builds
rm -rf dist build *.egg-info

# Build the package
python -m build

# Upload to PyPI
twine upload dist/*
```

## 6. License & Metadata

### 6.1 License
- GPL-3.0

### 6.2 Project Links
- Repository:\
[https://github.com/Jarjarbin06/epitech_console](https://github.com/Jarjarbin06/epitech_console)
- Wiki:\
[https://github.com/Jarjarbin06/epitech_console/wiki/](https://github.com/Jarjarbin06/epitech_console/wiki/)
- Documentation / Pages:\
[https://jarjarbin06.github.io/epitech_console/](https://jarjarbin06.github.io/epitech_console/)
- Issue Tracker:\
[https://github.com/Jarjarbin06/epitech_console/issues](https://github.com/Jarjarbin06/epitech_console/issues)

## 7. Quality & Validation

### 7.1 Continuous Integration
On every Git push:
- Pytest is executed
- Multiple Python versions are tested
- Coding style and consistency are checked

### 7.2 Publishing Criteria
A version is published only if:
- All tests pass
- No critical regression is detected
- The release is considered stable

## 8. Summary
- epitech_console is published manually to PyPI
- Only stable, tested versions are released
- Development versions remain in Git branches
- Packaging follows modern Python standards
- The process prioritizes reliability over automation
