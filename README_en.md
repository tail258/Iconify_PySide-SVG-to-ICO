<p align="center">
  <img src="logo.ico" width="96" alt="Iconify logo">
</p>

<h1 align="center">Iconify</h1>

<p align="center">
  A lightweight desktop tool for batch converting SVG files into ICO icons.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white&style=for-the-badge">
  <img alt="PySide6" src="https://img.shields.io/badge/PySide6-6.5+-41CD52?logo=qt&logoColor=white&style=for-the-badge">
  <img alt="PyInstaller" src="https://img.shields.io/badge/PyInstaller-6.0+-FFDD54?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge">
</p>

## Overview

Iconify is a local, offline SVG-to-ICO converter built with Python and PySide6. It provides a simple graphical interface for selecting multiple SVG files, choosing an output icon size, and exporting `.ico` files without uploading your assets to any server.

It is especially useful when you need Windows application icons, favicon-style assets, or quick icon exports from vector artwork.

## Features

- **Batch SVG conversion**: import multiple `.svg` files and convert them in one run.
- **Custom icon size**: choose an output size from `16 px` to `1024 px`; the default is `256 px`.
- **Optional output folder**: save generated icons next to the source SVG files or choose a custom directory.
- **Responsive interface**: conversion runs in a background worker thread so the main window stays usable.
- **Transparent rendering**: SVG files are rendered onto a transparent ARGB canvas before being saved as ICO files.
- **Easy packaging**: build a standalone executable with PyInstaller.

## Preview

![Iconify preview](https://github.com/user-attachments/assets/3ac0841f-994e-4743-ba07-444e49f42f5a)

## Requirements

- Python `3.11+`
- PySide6 `6.5+`
- PyInstaller `6.0+` if you want to build a standalone executable

## Quick Start

### Option 1: Run from source

```bash
git clone https://github.com/tail258/Iconify_PySide-SVG-to-ICO.git
cd Iconify_PySide-SVG-to-ICO

python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start the app:

```bash
pip install -r requirements.txt
python main.py
```

### Option 2: Use a packaged executable

If a prebuilt `.exe` is available on the repository's Releases page, download it and run it directly. If no release build is available yet, use the source installation steps above or build the executable yourself.

## How to Use

1. Click **Add SVG Files** and select one or more `.svg` files.
2. Set the desired output size in pixels.
3. Optional: click **Change Directory** to choose a custom output folder.
4. Click **Start Conversion**.
5. When the task finishes, Iconify shows the number of successful and failed conversions.

If no custom output folder is selected, each `.ico` file is saved in the same folder as its source SVG file, using the same base filename.

## Build a Standalone Executable

Install PyInstaller if needed:

```bash
pip install pyinstaller
```

Build the executable from the project root:

```bash
pyinstaller -F -w -i logo.ico main.py
```

After the build completes, the generated executable will be available in the `dist/` folder.

## Project Structure

```text
.
├── main.py            # PySide6 GUI and SVG-to-ICO conversion logic
├── requirements.txt   # Python dependencies
├── logo.ico           # Application icon
├── LICENSE            # MIT license
└── README.md          # Project documentation
```

## Notes

- Invalid or unsupported SVG files are counted as failed conversions.
- Existing `.ico` files with the same output name may be overwritten.
- The app works locally and does not collect or upload files.
- Back up important source files before running batch operations.

## Tech Stack

- **Language**: Python
- **GUI framework**: PySide6
- **Packaging**: PyInstaller

## License

This project is licensed under the [MIT License](LICENSE).

---

Made with ❤️ for the open-source community.
