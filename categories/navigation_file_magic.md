# 📂 Navigation & File Magic

Quick tricks to jump around your filesystem and bridge the terminal with the macOS GUI.

---

## 🧭 File Navigation & Inspection

| Command | Action |
| :--- | :--- |
| `open .` | Open your current terminal directory directly in a Finder window. |
| `open https://github.com` | Open any website in your default web browser. |
| `open -a Safari` | Open a specific application by its name. |
| `pbcopy < file.txt` | Copy the contents of a text file directly to your Mac clipboard. |
| `pbpaste > newfile.txt` | Paste whatever is on your Mac clipboard directly into a new text file. |

---

## 🔍 Hidden & Advanced Tricks

### Quick Look from Terminal
Preview any file (image, PDF, markdown, text) with macOS's Quick Look without opening its corresponding application:
```bash
qlmanage -p file.txt >/dev/null 2>&1
```

### Create an empty file
```bash
touch new_empty_file.md
```

### Search Files with `find`
```bash
# Find all files with extension .png in the current directory tree
find . -name "*.png"
```
