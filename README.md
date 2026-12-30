# NetSim Lab Desktop 8.6.0

NetSim Lab is a network simulator. Drag routers, switches, firewalls, access points and computers onto the canvas, cable them together, and configure them with realistic command lines. Version 8.6.0 adds **Network Architect** mode: a design studio with budgets, VLANs and subnets, redundancy, link heat maps, failure tests, challenges and a free sandbox.

It runs in its own desktop window on your computer. It does not need a server or an account.

## Downloads

| System | Download |
| --- | --- |
| Linux (Kali, Debian, Ubuntu) | [NetSim-Desktop.zip](https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/NetSim-Desktop.zip) and [install.sh](https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/install.sh) |
| Windows 10 and 11 | [NetSim-Desktop.zip](https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/NetSim-Desktop.zip) and [install.ps1](https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/install.ps1) |
| Checksums | [SHA256SUMS](https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/SHA256SUMS) |

## Install on Linux

### The easy way

1. Open **Terminal**.
2. Copy and paste this command and press **Enter**:

       curl -fsSLo /tmp/netsim-install.sh https://github.com/lildonny901/NetSim-Desktop/releases/download/v8.6.0/install.sh && bash /tmp/netsim-install.sh

3. Wait until it says **NetSim Lab 8.6.0 is installed**.
4. Open your app menu, search for **NetSim Lab**, and click it.

The installer runs as your normal user. Do not start it with sudo. The first install may download the window engine (about 300 MB), so it needs the internet once.

### From the downloaded ZIP

1. Download **NetSim-Desktop.zip**.
2. Open Terminal and run:

       cd ~/Downloads
       unzip -o NetSim-Desktop.zip
       cd NetSim-Desktop
       ./install-kali.sh --run

## Install on Windows

1. Download **NetSim-Desktop.zip** and **install.ps1** into the same folder, such as Downloads.
2. Right-click **install.ps1** and choose **Run with PowerShell**. If Windows blocks it, open PowerShell in that folder and run:

       powershell -ExecutionPolicy Bypass -File .\install.ps1

3. When it finishes, open the **Start** menu, type **NetSim Lab**, and press **Enter**.

Windows needs Python 3.9 or newer. If the installer says Python is missing, install it from https://www.python.org/downloads/ and run the installer again.

Or unzip **NetSim-Desktop.zip**, open the **NetSim-Desktop** folder, and double-click **Install-NetSim.bat**.

## Update

If an older NetSim Lab is already installed, run the same installer again. It updates the program and keeps your saved networks.
