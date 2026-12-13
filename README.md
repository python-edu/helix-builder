# Helix for scientific and engineering work

This repository provides a ready-to-use configuration of the [Helix editor](https://helix-editor.com/) for students taking courses in Python, scientific computing, engineering and geoinformatics. The installation archives include Helix, the course configuration, 49 Tree-sitter grammars and support for ty and Ruff.

## Download

Choose the archive for your operating system:

| Operating system | Architecture | Download |
| --- | --- | --- |
| Linux | x86-64 | [helix-linux-x86_64.tar.gz](https://raw.githubusercontent.com/python-edu/helix-builder/main/downloads/helix-linux-x86_64.tar.gz) |
| Windows | x86-64 | [helix-windows-x86_64.zip](https://raw.githubusercontent.com/python-edu/helix-builder/main/downloads/helix-windows-x86_64.zip) |
| macOS | Intel and Apple Silicon | [helix-macos.tar.gz](https://raw.githubusercontent.com/python-edu/helix-builder/main/downloads/helix-macos.tar.gz) |

## Installation

Extract the complete archive.

### Linux and macOS

Open a terminal in the extracted `helix` directory and run:

```bash
sh INSTALL.sh
```

On macOS, the installer selects the appropriate architecture automatically. macOS may block Helix because this distribution has not been checked by Apple. If this happens, contact your instructor. See [Apple’s guidance on opening downloaded software](https://support.apple.com/en-us/102445).

### Windows

Right-click the ZIP archive in File Explorer and select **Extract All**. Open the extracted `helix` directory and double-click `INSTALL.cmd`.

Keep `INSTALL.ps1` in the same directory; it is used by `INSTALL.cmd`.

### Verify the installation

Open a new terminal (on Windows, close the previous terminal application completely) and run:

```text
hx --version
```

The installer installs for the current user by default unless an existing global installation of this distribution is detected. In that case, administrator authorization may be required. Existing user settings are preserved.

## Python support

With Python and pipx already installed, run:

```text
pipx install ty
pipx install ruff
```

If these commands are not available in a new terminal, check your pipx and PATH configuration (`pipx ensurepath`). Then verify the editor's Python support:

```text
hx --health python
```

ty provides code completion, function signatures, documentation, navigation and diagnostics. Ruff provides linting, safe fixes and formatting.

## Using the editor

Open a Python file:

```text
hx script.py
```

The standard Helix keymap is preserved. To start the interactive tutorial, run `hx --tutor`.

Additional Python shortcuts in Normal mode:

| Key | Action |
| --- | --- |
| F5 | Check the saved file using Ruff |
| F6 | Apply safe Ruff fixes to the current buffer |
| F7 | Format the current buffer |
| F8 | Preview formatting changes for the saved file |

F5 and F8 do not modify the file. F6 and F7 modify the open buffer without automatically saving it. Use `u` to undo changes. On some keyboards, the Fn key may be required.

## About this distribution

These installation archives are provided as course materials. Build information and license notices are included in each archive. The editor itself is developed by the [Helix project](https://github.com/helix-editor/helix).
