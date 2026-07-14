# 🛠️ App Removal & Deep Clean

A collection of commands used to completely wipe applications, lingering configurations, and hidden caches on macOS.

---

## 🗑️ Core Commands

| Command | Action | Description |
| :--- | :--- | :--- |
| `rm -f <file>` | Force delete a file | Deletes a file forcefully without prompting for user confirmation. |
| `rm -rf <folder>` | Force delete a folder | Recursively and forcefully deletes a directory and all of its contents. Use with extreme caution. |
| `rm -rf ~/.cache/` | Wipe user caches | Clears local application user caches which may free up space or resolve application issues. |
| `ls -la ~ \| grep <name>` | Search hidden home | Searches your home directory (including hidden files and folders starting with `.`) for application footprints. |

---

## 💡 Practical Examples

### Complete Chrome Reset
To wipe Google Chrome's local data and cache:
```bash
rm -rf ~/Library/Application\ Support/Google/Chrome
rm -rf ~/Library/Caches/Google/Chrome
```

### Complete VS Code Wipe
To completely uninstall Visual Studio Code settings, extensions, and caches:
```bash
rm -rf ~/.vscode
rm -rf ~/Library/Application\ Support/Code
rm -rf ~/Library/Caches/com.microsoft.VSCode
```
