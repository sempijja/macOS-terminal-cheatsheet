# 💻 System Control & Power Management

Take direct control over your Mac's hardware states, display, and power options.

---

## ⚡ Power & Sleep Commands

| Command | Action |
| :--- | :--- |
| `caffeinate -u -t 3600` | Prevent your Mac from sleeping for 1 hour (3600 seconds). |
| `caffeinate -d` | Prevent display from sleeping as long as the command is running (press `Ctrl + C` to stop). |
| `pmset displaysleepnow` | Force the display to go to sleep and lock instantly. |
| `sudo shutdown -h now` | Shut down your Mac immediately (requires sudo privileges). |
| `sudo shutdown -r now` | Restart your Mac immediately (requires sudo privileges). |
| `sudo pmset repeat cancel` | Cancel all scheduled wake/sleep/restart schedules. |

---

## 🎛️ Graphical Interface & Clipboard Control

### Restart Finder
Restart the macOS graphical file manager/interface:
```bash
killall Finder
```

### Restart Dock
Restart the macOS dock (useful after making plist updates):
```bash
killall Dock
```

### Clipboard Utilities
```bash
# Clear the system clipboard data instantly
pbcopy < /dev/null

# Copy standard output of any command to clipboard
echo "Hello World" | pbcopy
```
