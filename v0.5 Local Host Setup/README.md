# v0.5 – Local Host Setup

This lab runs **GNS3 3.0.6 natively on Linux** using KVM/QEMU and Docker (no separate GNS3 VM required). Everything is installed without the AUR to keep the host system stable across Arch/CachyOS updates.

## Host OS Specs
* **OS:** CachyOS (Arch-based Linux, x86_64)
* **Kernel:** Linux 7.4.0-6-cachyos
* **CPU:** AMD Ryzen 5 7600X3D (6C/12T)
* **RAM:** 32 GB
* **Storage:** 1.18 TiB Btrfs
* **GNS3 Version:** 3.0.6 (Python 3.14 / PyQt6)

---

## Setup Steps

> [!NOTE]
> Instead of pulling GNS3 from the AUR, core virtualization and Qt6 packages come from official Arch repositories, GNS3 runs in isolated `pipx` virtual environments, and `ubridge` is compiled directly from upstream source.

### 1. Verify Hardware Virtualization (AMD-V)
Confirm KVM is active in the kernel:
```bash
lsmod | grep kvm
```
*Expected output:* Both `kvm` and `kvm_amd` should be listed.

### 2. Install Core Virtualization, Build Tools, and PyQt6
Install QEMU, libvirt, Docker, Wireshark, `pipx`, build dependencies, and Qt6 bindings from the official repositories:
```bash
sudo pacman -S --needed qemu-full libvirt dnsmasq docker wireshark-qt virt-viewer inetutils python-pipx base-devel libpcap git python-pyqt6 qt6-svg qt6-websockets
```

### 3. Install GNS3 via `pipx`
Add `~/.local/bin` to your shell PATH, then open a **new terminal window** so the updated PATH loads:
```bash
pipx ensurepath
```
*(In Fish shell, you can also run `fish_add_path ~/.local/bin`.)*

Install `gns3-server` and `gns3-gui` (using `--system-site-packages` so the GUI can access Arch's native `python-pyqt6` packages), then inject the server into the GUI environment:
```bash
pipx install gns3-server
pipx install --system-site-packages gns3-gui
pipx inject gns3-gui gns3-server
```

### 4. Build `ubridge` from Source & Set Permissions
`ubridge` is required for GNS3 Cloud and NAT nodes:
```bash
git clone [https://github.com/GNS3/ubridge.git](https://github.com/GNS3/ubridge.git) /tmp/ubridge
cd /tmp/ubridge
make
sudo make install
sudo setcap cap_net_admin,cap_net_raw=ep /usr/local/bin/ubridge
```
*Verification:* Run `getcap /usr/local/bin/ubridge` and confirm it shows `cap_net_admin,cap_net_raw=ep`.

### 5. Configure User Permissions & Enable Services
Add your user to the required virtualization and networking groups, then enable `libvirtd`, `docker`, and the default NAT network:
```bash
sudo usermod -aG kvm,libvirt,docker,wireshark $USER
sudo systemctl enable --now libvirtd docker
sudo virsh net-autostart default
sudo virsh net-start default
```

> [!IMPORTANT]
> Log out and log back in (or reboot) before launching GNS3 so the new group permissions take effect.

### 6. Launch & Verify GNS3
Launch GNS3 from the terminal:
```bash
gns3
```
*(In Fish shell, run `gns3 &; disown` to detach it from the terminal.)*

In the Setup Wizard, select **Run appliances on my local computer** (`localhost`, port `3080`).

> [!TIP]
> Confirm your local controller displays a **green dot** in the **Servers Summary** panel, and run **Help → GNS3 Doctor** to verify KVM, `ubridge`, and Docker permissions.

---

## Troubleshooting Log

* **Issue:** Launching `gns3` failed with `Fail update installation: No module named 'sip' / Can't import Qt modules`.
  * **Root Cause:** GNS3 3.0.6 requires PyQt6 bindings, which were unavailable inside the isolated `pipx` virtual environment.
  * **Fix:** Installed `python-pyqt6`, `qt6-svg`, and `qt6-websockets` from the official Arch repositories and installed `gns3-gui` with `pipx install --system-site-packages gns3-gui`.
* **Note on `EventletDeprecationWarning`:** Terminal output on Python 3.14 displays a deprecation warning from `eventlet`. This is a harmless upstream warning and does not affect GNS3 controller or lab operation.
