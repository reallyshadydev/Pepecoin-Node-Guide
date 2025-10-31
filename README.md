# Pepecoin Full Node Setup Guide for Windows & macOS  
**GitHub README.md**  
*Run a full node to support Pepecoin (PEP) decentralization — no mining required.*

[![Pepecoin Core v1.1.0](https://img.shields.io/badge/Pepecoin%20Core-v1.1.0-green)](https://github.com/pepecoinppc/pepecoin/releases/tag/v1.1.0)  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)  
![Platform: Windows | macOS](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)

---

## 🚀 Why Run a Pepecoin Node?

- **Strengthen the network**: Validate blocks and relay transactions.
- **Full control**: No third-party trust for balance/transaction verification.
- **Contribute to decentralization**: Every node counts.
- **No rewards**, but you help keep Pepecoin alive and censorship-resistant.

> **Current Version**: `v1.1.0` (Dec 2024) — [Download Here](https://github.com/pepecoinppc/pepecoin/releases/tag/v1.1.0)

---

## 📋 System Requirements

| Requirement        | Minimum                  | Recommended             |
|--------------------|--------------------------|-------------------------|
| **OS**             | Windows 10/11 (64-bit) <br> macOS 10.15+ | Latest versions         |
| **Disk Space**     | 5 GB (growing)           | 10+ GB SSD              |
| **RAM**            | 2 GB                     | 4+ GB                   |
| **Internet**       | Stable, unmetered        | 100 Mbps+, 1 TB+/month  |
| **Port**           | 33874 (TCP)              | Open & forwarded        |

> **Blockchain Size**: ~1–5 GB (as of Oct 2025). Sync time: **2–24 hours** on first run.

---

## ⚠️ Security First

- **Do NOT store large amounts of PEP** in the node wallet.
- Use **hardware wallets** (Ledger, Trezor) for long-term storage.
- **Backup `wallet.dat`** regularly.
- Verify **SHA256 checksums** of downloads.
- Your **IP is public** on the P2P network — consider a VPN.

---

## 📥 Download & Verify

Go to: [https://github.com/pepecoinppc/pepecoin/releases/tag/v1.1.0](https://github.com/pepecoinppc/pepecoin/releases/tag/v1.1.0)

### Windows
- `pepecoin-1.1.0-win64-setup.exe` (installer)  
- `pepecoin-1.1.0-win64.zip` (portable)

### macOS
- `pepecoin-1.1.0-osx.dmg`  
- `pepecoin-1.1.0-osx-unsigned.tar.gz` (advanced)

### Verify Integrity (Recommended)

```bash
# macOS Terminal
shasum -a 256 --check SHA256SUMS.asc

# Windows (PowerShell)
certUtil -hashfile pepecoin-1.1.0-win64-setup.exe SHA256
```

> Match the hash in the release notes.

---

## 🛠️ Installation

### Windows

1. **Run the installer** (`pepecoin-1.1.0-win64-setup.exe`)
2. Allow through **Windows Defender / UAC**
3. Launch **Pepecoin Core** from Start Menu
4. **First sync begins automatically**

> Data directory:  
> `%APPDATA%\Pepecoin` → `C:\Users\YourName\AppData\Roaming\Pepecoin`

---

### macOS

1. Open `.dmg` → Drag **Pepecoin Core.app** to **Applications**
2. Right-click → **Open** (bypass Gatekeeper warning)
3. Launch from **Applications** or Spotlight

> Data directory:  
> `~/Library/Application Support/Pepecoin`

> Show in Finder:  
> `Cmd + Shift + G` → enter path

---

## 🌐 Enable Incoming Connections (Critical!)

To be a **full node**, accept peers on **port 33874**.

### 1. In Pepecoin Core GUI
- **Windows**: `Settings > Options > Network`  
- **macOS**: `Pepecoin Core > Preferences > Network`  
- Check: **"Allow incoming connections"**  
- Check: **"Map port using UPnP"** (if supported)

### 2. Router Port Forwarding
1. Log into router (`192.168.1.1` or similar)
2. Set **static IP** for your computer
3. Forward **TCP port 33874** to your PC’s local IP

> Test port: [https://canyouseeme.org](https://canyouseeme.org) (enter 33874)

---

## 🛠️ Firewall Setup

### Windows
1. Search: **Windows Defender Firewall**
2. Click **Allow an app through firewall**
3. Add:
   - `pepecoin-qt.exe`
   - `pepecoind.exe`

### macOS
1. `System Settings > Network > Firewall`
2. Click **Options...**
3. Allow **Pepecoin Core**

---

## ⚙️ Configuration (`pepecoin.conf`)

Create/edit in data directory:

```ini
# pepecoin.conf
server=1
listen=1
maxconnections=50
port=33874
rpcport=33873
rpcuser=yourusername
rpcpassword=generate_a_strong_password_here
addnode=seeds.pepeblocks.com
addnode=ppcnode1.example.com

# Optional: Reduce disk usage (pruned mode)
# prune=550
```

> **Restart** Pepecoin Core after editing.

---

## 🖥️ CLI Usage (Advanced)

### Windows (Command Prompt)
```cmd
cd "C:\Program Files\Pepecoin\daemon"
pepecoind.exe -daemon
pepecoin-cli.exe getblockchaininfo
pepecoin-cli.exe getconnectioncount
```

### macOS (Terminal)
```bash
cd /Applications/Pepecoin\ Core.app/Contents/MacOS
./Pepecoin\ Core -daemon
./pepecoin-cli getblockchaininfo
```

### Common Commands
```bash
pepecoin-cli getblockchaininfo      # Sync status
pepecoin-cli getpeerinfo            # Connected nodes
pepecoin-cli getnewaddress          # New receive address
pepecoin-cli backupwallet ~/backup.dat
pepecoin-cli stop                   # Shutdown
```

---

## 🔍 Verify Your Node is Working

1. **GUI**: Check bottom-right network icon → **8+ connections**
2. **CLI**:
   ```bash
   pepecoin-cli getconnectioncount
   ```
   → Should return `8` or more after sync.

3. **Node Maps** (optional visibility):  
   [https://pepecoinnews.com/nodes](https://pepecoinnews.com/nodes)  
   → Your node appears if port 33874 is open and `listen=1`

---

## 🛑 Troubleshooting

| Issue | Fix |
|------|-----|
| **Stuck syncing** | Check internet, restart, or use `-reindex` |
| **0 connections** | Verify port 33874 open, check `pepecoin.conf` |
| **Antivirus blocks** | Add exception for Pepecoin folder |
| **GUI won’t start** | Delete `settings.json` in data dir |
| **High CPU** | Normal during sync; use SSD |

> **Logs**: `debug.log` in data directory  
> View: `tail -f debug.log` (macOS) or Notepad (Windows)

---

## 🔄 Upgrading

1. **Backup `wallet.dat`**
2. Close Pepecoin Core (`pepecoin-cli stop`)
3. Install new version (overwrites old)
4. Restart — blockchain stays intact

---

## 🎯 Auto-Start on Boot

### Windows
- `Settings > Options > Main` → **"Start on system login"**  
- Or add shortcut to:  
  `shell:startup`

### macOS
- `System Settings > General > Login Items` → Add **Pepecoin Core**

---

## 📸 Screenshots

![Pepecoin Core GUI](https://raw.githubusercontent.com/pepecoinppc/pepecoin/main/doc/images/screenshot.png)  
*Pepecoin Core wallet interface (v1.1.0)*

---

## 🤝 Community & Support

- **GitHub Issues**: [https://github.com/pepecoinppc/pepecoin/issues](https://github.com/pepecoinppc/pepecoin/issues)
- **Reddit**: [r/pepecoin](https://reddit.com/r/pepecoin)
- **Discord**: Join via [pepecoin.org](https://pepecoin.org)
- **Explorer**: [https://explorer.pepecoin.org](https://explorer.pepecoin.org)

---

## 🐸 Share Your Node on X (Twitter)

```text
Just fired up my #Pepecoin full node on [Windows/macOS]! 
Supporting $PPC decentralization one block at a time. 
Sync complete — 12 peers connected! 🟢

Guide: [link to this repo]
#Crypto #MemeCoin #Web3 #Pepe

[Attach screenshot of GUI with connections]
```

---

## 📄 License

This guide is licensed under [MIT](LICENSE).  
Pepecoin Core is open-source under the MIT license.

---

**You’re now a Pepecoin node operator. Welcome to the network!** 🟢🐸

---

*Last Updated: October 31, 2025*  
If you would like to add more please PR. Thanks! - Shady
