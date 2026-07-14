# 🚀 Ultimate macOS Terminal Cheatsheet

A curated collection of essential, powerful, and fun CLI commands for macOS. Built for developers, power users, and anyone looking to control their Mac directly from the Terminal.

---

## 🛠️ 1. App Removal & Deep Clean
Commands used to completely wipe applications, lingering configs, and hidden caches.

| Command | Action |
| :--- | :--- |
| `rm -f <file>` | Force delete a specific file without asking for confirmation. |
| `rm -rf <folder>` | Recursively and forcefully delete a directory and all its contents. |
| `rm -rf ~/.cache/` | Wipe local application user caches. |
| `ls -la ~ \| grep <name>` | Search your hidden home directories for specific leftover app folders. |

---

## 💻 2. System Control & Power Management
Take direct control over your Mac's hardware states, display, and power options.

```bash
# Prevent your Mac from sleeping for 1 hour (3600 seconds)
caffeinate -u -t 3600

# Force the display to go to sleep and lock instantly
pmset displaysleepnow

# Restart the macOS graphical interface (Finder)
killall Finder

# Clear the system clipboard data instantly
pbcopy < /dev/null
```

---

## 📂 3. Navigation & File Magic
Quick tricks to jump around your filesystem and bridge the terminal with the macOS GUI.

```bash
# Open your current terminal directory directly in a Finder window
open .

# Open any website in your default web browser
open https://github.com

# Open a specific app by its desktop name
open -a Safari

# Copy the contents of a text file directly to your Mac clipboard
pbcopy < file.txt

# Paste whatever is on your Mac clipboard directly into a new text file
pbpaste > newfile.txt
```

---

## 📊 4. System Stats & Disk Auditing
Find what is eating your storage and monitor your system performance in real-time.

```bash
# View a live-updating monitor of CPU and RAM usage (Press 'q' to exit)
top -o cpu

# Show the 10 largest folders in your home directory (including hidden ones)
du -sh ~/* ~/.* 2>/dev/null | sort -rh | head -n 10

# Show available disk space across all connected drives
df -h

# Check total disk space consumed by your global Homebrew files
du -sh \$(brew --prefix)
```

---

## 📦 5. Package Manager Diagnostics (Homebrew & NPM)
Audit and check sizes of tools installed via the command line.

```bash
# List all installed Homebrew packages alongside their exact disk size
brew list --formula | xargs -n1 -I {} sh -c 'echo -n "{}: "; du -sh \$(brew --prefix)/Cellar/{} 2>/dev/null'

# List all globally installed Node (NPM) packages
npm list -g --depth=0

# Check total disk size of your global node_modules directory
du -sh \$(npm config get prefix)/lib/node_modules
```

---

## 🎨 6. Text Formatting & Fun Tricks
Make your terminal speak, format outputs, or create stylized visual banners.

```bash
# Make your Mac speak text out loud using the default system voice
say "System override complete."

# Make your Mac speak using a specific high-quality system voice
say -v Novelty "Hello Charz"

# Print text inside a bold, bright blue background block banner
printf "\e[1;44;37m  TRITON  \e[0m\n"

# Download a file or image directly from the web into your current folder
curl -O https://google.com
```

---

## ⚡ 7. Profile & Shell Environment (`.zshrc`)
Manage paths and reload your terminal configurations.

```bash
# Open your Zsh profile setup file inside the terminal text editor
nano ~/.zshrc

# Force reload your profile changes without closing the terminal window
source ~/.zshrc

# Print your entire environment path variable to check for broken entries
echo \$PATH
```

---

## 💡 Quick Tips for Nano Editor
When editing your configuration profiles using `nano ~/.zshrc`:
* **Move Cursor**: Use your keyboard arrow keys.
* **Delete Entire Line**: Press `Ctrl + K`.
* **Save Changes**: Press `Ctrl + O` then hit `Enter`.
* **Exit Editor**: Press `Ctrl + X`.

---
