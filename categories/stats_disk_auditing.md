# 📊 System Stats & Disk Auditing

Find what is eating your storage and monitor your system performance in real-time.

---

## 📈 System Performance

| Command | Action |
| :--- | :--- |
| `top -o cpu` | View a live-updating monitor of CPU usage (Press `q` to exit). |
| `top -o rsize` | View a live-updating monitor sorted by RAM memory usage (Press `q` to exit). |
| `htop` | An interactive process viewer (highly recommended, install via `brew install htop`). |

---

## 💾 Disk Space & File Sizes

### Show Top 10 Largest Files/Folders
Show the 10 largest folders and files in your home directory (including hidden ones):
```bash
du -sh ~/* ~/.* 2>/dev/null | sort -rh | head -n 10
```

### Check Available Disk Space
Show available disk space across all connected drives in human-readable format:
```bash
df -h
```

### Check Homebrew Global Disk Footprint
Check total disk space consumed by your global Homebrew installation and files:
```bash
du -sh $(brew --prefix)
```
