# 🌐 Network Diagnostics & Configuration

A comprehensive suite of commands to inspect network state, configure hardware interfaces, and resolve connectivity issues on macOS.

---

## 🛜 Network Interface & IP Configuration

| Command | Action | Description |
| :--- | :--- | :--- |
| `ipconfig getifaddr en0` | Get local IP address | Outputs the current IPv4 address of the wireless network card (usually `en0`). |
| `ipconfig getoption en0 subnet_mask` | Get subnet mask | Shows the current subnet mask associated with the `en0` interface. |
| `ipconfig getoption en0 domain_name_server` | Get DNS server | Retrieves the DNS server addresses configured on `en0`. |
| `ifconfig en0` | Interface status | Detailed technical details of network interface card `en0` (MAC address, IP, MTU, etc.). |

---

## 🛠️ DNS & Connection Diagnostics

### Flush macOS DNS Cache
If websites are not loading or domain changes are not propagating, flush the local DNS cache:
```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

### Network Location Management
```bash
# List all configured network locations on your Mac
networksetup -listlocations

# Get the currently active network location
networksetup -getcurrentlocation
```

### Port Listening & Connections
```bash
# Check what is listening on a specific port (e.g. port 8080)
lsof -i :8080

# Show active network connections
netstat -an | grep ESTABLISHED
```
