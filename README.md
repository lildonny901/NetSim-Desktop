# NetSim Lab Desktop

NetSim Lab 8.5.0 is a network simulator: drag router, switch, firewall, AP and host models onto the canvas, cable them, configure them through real-style CLIs (Cisco IOS, NX-OS, Juniper, MikroTik, pfSense, FortiOS, Windows, Linux, macOS), and watch every frame hop by hop. This package runs it in its own desktop window with no server and no internet.

## Download

Get the program from the [Releases](https://github.com/lildonny901/NetSim-Desktop/releases) page:

- [NetSim-Desktop.zip](https://github.com/lildonny901/NetSim-Desktop/releases/latest/download/NetSim-Desktop.zip)

## Install and run

**Kali / Debian / Ubuntu (no sudo)**
```bash
cd ~/Downloads && unzip -o NetSim-Desktop.zip && cd NetSim-Desktop && ./install-kali.sh --run
```
Installs to ~/.local/share/netsim-lab/ and adds "NetSim Lab" to the app menu and the `netsim-lab` command. The first install downloads PySide6 + Qt WebEngine (about 300 MB). Uninstall: `./install-kali.sh --uninstall`.

**Windows** - unzip, then double-click `Install-NetSim.bat` (needs Python 3.9+).

Run without installing: Kali `./run-linux.sh`, Windows `run-windows.bat`. Update with `./update-kali.sh` (Windows: `Update-NetSim.bat`).

The full instructions are also inside the download (README file).
