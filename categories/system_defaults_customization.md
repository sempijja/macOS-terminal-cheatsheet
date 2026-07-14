# 🎨 macOS System Defaults & Customization

Control and customize hidden macOS features and behaviors directly via the `defaults` command line utility.

---

## 🖥️ Finder & Desktop Customization

### Toggle Hidden Files in Finder
Make Finder show or hide system-hidden files (files starting with a dot `.`, etc.):
```bash
# Show hidden files
defaults write com.apple.finder AppleShowAllFiles -bool true; killall Finder

# Hide hidden files (default)
defaults write com.apple.finder AppleShowAllFiles -bool false; killall Finder
```

### Show Path Bar in Finder
Show the full filepath breadcrumbs at the bottom of Finder windows:
```bash
defaults write com.apple.finder ShowPathbar -bool true; killall Finder
```

---

## 📥 Screenshots Customization

### Change Screenshot Format
Change the default format of screenshot image files (PNG, JPG, PDF):
```bash
defaults write com.apple.screencapture type jpg; killall SystemUIServer
```

### Change Screenshot Save Location
Direct your screenshots to save to a specific directory (e.g. a Screenshots folder on Desktop):
```bash
defaults write com.apple.screencapture location ~/Desktop/Screenshots; killall SystemUIServer
```

---

## 🚀 Dock & System UI Customization

### Speed up Dock Auto-hide Animation
Instantly hide or show the Dock without the default lag/delay:
```bash
defaults write com.apple.dock autohide-delay -float 0; defaults write com.apple.dock autohide-time-modifier -float 0.4; killall Dock
```

### Reset Dock to Default State
Restore the default factory arrangement of applications in your Dock:
```bash
defaults delete com.apple.dock; killall Dock
```

### Disable the Startup Sound Chime (Mac models with support)
```bash
sudo nvram StartupMute=%01
```
*(To enable again: `sudo nvram -d StartupMute`)*
