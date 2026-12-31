## Setup Steps Needed to begin the Simulation
> [!NOTE]
> These steps install GNS3 **natively on Arch/CachyOS** using KVM/QEMU and Docker, eliminating the need for a separate GNS3 VM. If you are on a Windows or MacOS (x86) system, you can download the official GNS3 virtual machine which is just a Ubuntu vm with all the prerequisites downloaded and ready to use, however confirm your system can run virtualization and nested virtualization 

### 1. Verify Hardware Virtualization (AMD-V)
Confirm KVM is active in the kernel:
```bash
lsmod | grep kvm
```
*Expected output:* Both `kvm` and `kvm_amd` should be listed.

### 2. Install Core Virtualization & Networking Packages
```bash
sudo pacman -S --needed qemu-full libvirt dnsmasq docker wireshark-qt virt-viewer inetutils
```

### 3. Install GNS3 & Helper Tools (AUR)
```bash
paru -S gns3-gui gns3-server ubridge vpcs
```

### 4. Configure User Permissions
Add your user to the required virtualization and networking groups:
```bash
sudo usermod -aG kvm,libvirt,docker,wireshark $USER
```

> [!IMPORTANT]
> Log out and log back in (or reboot) before continuing so the new group permissions take effect.

### 5. Enable Services & Default NAT Network
```bash
sudo systemctl enable --now libvirtd docker
sudo virsh net-autostart default
sudo virsh net-start default
```
## Host OS Specs
* **OS:** CachyOS (Arch-based Linux, x86_64)
* **Kernel:** Linux 7.4.0-6-cachyos
* **CPU:** AMD Ryzen 5 7600X3D (6C/12T)
* **RAM:** 32 GB
* **Storage:** 1.18 TB Btrfs
