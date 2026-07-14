# 💻 Developer Tools & SSH Configuration

Essential macOS command-line configurations and diagnostic commands tailored for developers.

---

## 🛠️ Xcode Command Line Tools
If developer tools like `git`, `make`, or compiler utilities are missing or need updating, reinstall them using:
```bash
xcode-select --install
```

---

## 🔑 SSH Keys & Management

### Generate a secure SSH Key
Create a highly secure, modern Ed25519 SSH Key:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

### Copy SSH Public Key to Clipboard
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

### SSH Config File Shortcut
Configure quick host aliases by editing your user SSH configuration:
```bash
nano ~/.ssh/config
```
Example configuration block:
```text
Host myserver
    HostName 192.168.1.100
    User root
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```
*Now you can connect simply by running: `ssh myserver`*

---

## 🩺 System Diagnostics & Process Port Inspection

### Check port usage
Find which application or process is currently holding and listening on a specific port (e.g. port 3000):
```bash
lsof -i :3000
```

### Kill process holding a port
Terminate the process occupying a port (replaces `<PID>` with the ID found using `lsof`):
```bash
kill -9 <PID>
```

### Check loaded Launch Daemons / Agents
List all active background daemons loaded into your user session:
```bash
launchctl list
```
