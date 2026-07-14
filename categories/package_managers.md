# 📦 Package Manager Diagnostics (Homebrew & NPM)

Audit and check sizes of tools installed via the command line.

---

## 🍺 Homebrew

### List Packages with Their Size
List all installed Homebrew packages alongside their exact disk size:
```bash
brew list --formula | xargs -n1 -I {} sh -c 'echo -n "{}: "; du -sh $(brew --prefix)/Cellar/{} 2>/dev/null'
```

### Clean Up Homebrew Cache
Remove cached downloads, old versions, and old bottle files to free up disk space:
```bash
brew cleanup
```

---

## 🟢 NPM (Node Package Manager)

### List Globally Installed Packages
```bash
npm list -g --depth=0
```

### Check Global node_modules Disk Footprint
Check total disk size of your global node_modules directory:
```bash
du -sh $(npm config get prefix)/lib/node_modules
```

### Clean NPM Cache
```bash
npm cache clean --force
```
