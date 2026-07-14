# ⚡ Profile & Shell Environment (`.zshrc`)

Manage environment paths, terminal aliases, and configurations.

---

## ⚙️ Core Configuration

| Command | Action |
| :--- | :--- |
| `nano ~/.zshrc` | Open your Zsh profile setup file inside the nano terminal editor. |
| `source ~/.zshrc` | Force reload your profile changes without closing/reopening the terminal. |
| `echo $PATH` | Print your entire environment path variable to check for configuration. |

---

## 💡 Quick Tips for Nano Editor
When editing your configuration profiles using `nano ~/.zshrc`:
* **Move Cursor**: Use your keyboard arrow keys.
* **Delete Entire Line**: Press `Ctrl + K`.
* **Save Changes**: Press `Ctrl + O` then hit `Enter`.
* **Exit Editor**: Press `Ctrl + X`.

---

## 🏷️ Custom Aliases
Add useful custom shortcuts to your `~/.zshrc` to boost productivity:
```bash
# Add these lines to ~/.zshrc
alias ll="ls -lahF"
alias reload="source ~/.zshrc"
alias myip="curl ipinfo.io/ip"
```
